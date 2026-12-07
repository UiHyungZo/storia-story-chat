# 텍스트 채팅 요청·응답 흐름

앱(`apps/client`)에서 서버(`apps/backend`)로 텍스트 메시지가 가는 경로와, 응답이 앱으로 돌아오는 경로를 정리한다. 경로는 두 가지다.

- **경로 A — WebSocket(STOMP) 스트리밍**: 기본 경로. Gemini 응답을 조각(CHUNK) 단위로 받아 타이핑 효과를 낸다.
- **경로 B — REST 폴백**: WebSocket 연결에 실패했거나 전송 시점에 소켓이 끊겨 있을 때 쓴다. 응답 전체를 기다렸다가 한 번에 받는다.

모든 근거는 `path:line` 형식이다. 직접 열어 확인하지 못한 내용은 맨 아래 [미확인](#미확인) 섹션에만 적었다. 이 문서는 코드를 읽고 쓴 정적 분석이며, 실제로 실행해 본 결과가 아니다.

## 0. 공통 전제

| 항목 | 내용 | 근거 |
|---|---|---|
| 서버 주소 | `EXPO_PUBLIC_API_BASE_URL`, 없으면 `http://localhost:8080` (Android는 `10.0.2.2`) | `apps/client/src/api/config.ts:9-12` |
| 사용자 식별 | 로그인 없이 기기 UUID(`X-Device-Id`) 하나로 식별한다. AsyncStorage에 저장하고 없으면 UUID v4를 생성한다 | `apps/client/src/api/deviceId.ts:15-30` |
| 화면 진입 | `loadMessages`가 먼저 REST `GET /api/conversations/{characterId}/messages`로 이력을 불러온다. 캐시가 있으면 먼저 보여 준다. 어느 경로를 쓰든 동일하다 | `apps/client/src/screens/ChatRoomScreen.tsx:56-62`, `apps/client/src/store/useConversationStore.ts:71-93`, `apps/client/src/api/conversations.ts:25-28`, `apps/backend/src/main/java/com/storia/backend/controller/ConversationController.java:35-42` |
| 화면 이탈 | cleanup에서 `disconnect(characterId)`를 호출해 소켓을 닫고 transport 결정을 초기화한다. 다음 진입 때 ws/rest를 다시 고른다 | `ChatRoomScreen.tsx:58-61`, `useConversationStore.ts:94-102`, `apps/client/src/api/websocket.ts:157-164` |
| 전송 버튼 | `handleSend`가 빈 문자열과 전송 중(`isSending`) 입력을 막고 `sendMessage(characterId, trimmed)`를 호출한다. 예외는 `sendError`로 잡아 재시도 UI에 쓴다 | `ChatRoomScreen.tsx:75-88` |

백엔드 두 경로가 공유하는 단계(서비스 계층)는 아래와 같다.

| 공통 단계 | 근거 |
|---|---|
| 사용자 메시지 저장: `ConversationService.postMessage`. 기기 ID로 User를 찾거나 만들고, Conversation도 찾거나 만든 뒤 USER 메시지를 저장한다 | `apps/backend/src/main/java/com/storia/backend/service/ConversationService.java:34-39`, `:55-65` |
| 이력 조회: `getMessages`(생성순 정렬) | `ConversationService.java:28-32` |
| 시스템 프롬프트 조립: 캐릭터 기본 프롬프트(`getSystemPrompt`)에 세계관 검색 결과(lore RAG)를 덧붙인다. 기능이 꺼져 있거나 실패하면 기본 프롬프트를 그대로 쓰고 예외는 던지지 않는다 | `ConversationService.java:51-53`, `apps/backend/src/main/java/com/storia/backend/service/ChatContextAssembler.java:48-70` |
| Gemini 호출: `GeminiService.streamReply`가 `streamGenerateContent?alt=sse`를 호출해 `Flux<String>`(텍스트 조각)을 돌려준다. 조각 간 타임아웃은 60초다. `GEMINI_API_KEY`가 없으면 `IllegalStateException`을 낸다 | `apps/backend/src/main/java/com/storia/backend/service/GeminiService.java:24`, `:30-56` |
| 어시스턴트 메시지 저장: `postAssistantMessage`가 저장한 뒤 FCM 푸시를 보낸다(토큰이 없거나 Firebase가 꺼져 있으면 아무것도 하지 않는다) | `ConversationService.java:41-49`, `apps/backend/src/main/java/com/storia/backend/service/PushNotificationService.java:28-31` |

---

## 1. 경로 A — WebSocket(STOMP) 스트리밍

### 1-1. 요약

```
ChatRoomScreen.handleSend
  → useConversationStore.sendMessage
    → (첫 전송 시) connectConversationSocket  ── STOMP CONNECT ws://…/ws  (X-Device-Id)
       → SUBSCRIBE /topic/conversation/{deviceId}/{characterId}
    → 낙관적 사용자 메시지 추가(음수 localId)
    → PUBLISH /app/conversation/{characterId}/send   {"content": "..."}
                              │
         ConversationStompController.handleMessage
           → 사용자 메시지 저장 → 이력 조회 → 프롬프트 조립
           → GeminiService.streamReply (Flux)
           → CHUNK* → /topic/conversation/{deviceId}/{characterId}
           → DONE(어시스턴트 메시지 저장 후) 또는 ERROR
                              │
    onChunk / onDone / onError  ← 스토어가 상태 갱신 → 화면 렌더
```

### 1-2. 단계별 상세

**앱 → 서버**

| # | 단계 | 근거 |
|---|---|---|
| A1 | `sendMessage` 진입. 이 캐릭터의 transport가 아직 정해지지 않았으면 소켓 연결을 시도한다. 연결은 화면 진입 때가 아니라 **첫 전송 시점**에 일어난다 | `useConversationStore.ts:103-147` |
| A2 | 연결: `ws(s)://…/ws`로 STOMP 클라이언트를 만들고 CONNECT 헤더에 `X-Device-Id`를 넣는다. 재연결은 2초에서 시작해 최대 30초까지 지수 백오프다 | `websocket.ts:33-35`, `:59-82`, `:5-7` |
| A3 | 첫 연결 시도에는 4초 타임아웃이 있다. 초과하거나 STOMP/WebSocket 오류가 나면 reject되고, 그러면 transport를 `"rest"`로 확정한다(경로 B) | `websocket.ts:86-93`, `:113-133`, `useConversationStore.ts:141-146` |
| A4 | 연결 성공 시 `/topic/conversation/{deviceId}/{characterId}`를 구독하고 `connected` 상태를 알린다. STOMP 구독은 끊기면 사라지므로 **재연결 때마다 다시 구독**한다 | `websocket.ts:37-48`, `:95-103`, 주석 `:50-58` |
| A5 | 전송 시점에 실제 소켓 상태를 다시 확인한다(`transport === "ws" && isSocketConnected`). 캐시된 transport 값만 믿지 않는다 | `useConversationStore.ts:149-153`, `websocket.ts:140-142` |
| A6 | 낙관적 UI: 음수 `localId`의 USER 메시지를 목록에 먼저 추가한다 | `useConversationStore.ts:155-168` |
| A7 | 발행: `/app/conversation/{characterId}/send`로 `{content}`를 JSON 본문에 담아 PUBLISH한다. 헤더에 `X-Device-Id`를 넣는다. 발행 직후 `true`를 반환하고 `sendMessage`는 응답을 기다리지 않고 끝난다 | `websocket.ts:144-155`, `useConversationStore.ts:170-171` |

**서버 처리**

| # | 단계 | 근거 |
|---|---|---|
| A8 | 브로커 설정: 엔드포인트 `/ws`(SockJS 없음, origin 전체 허용), 앱 목적지 접두사 `/app`, 단순 브로커 `/topic` | `apps/backend/src/main/java/com/storia/backend/config/WebSocketConfig.java:17-26` |
| A9 | `@MessageMapping("/conversation/{characterId}/send")`가 요청을 받는다. `X-Device-Id` 헤더와 `@Valid` 검증된 `MessageRequest`(`content`는 `@NotBlank`)를 받는다 | `apps/backend/src/main/java/com/storia/backend/controller/ConversationStompController.java:41-45`, `apps/backend/src/main/java/com/storia/backend/dto/MessageRequest.java:5` |
| A10 | 사용자 메시지 저장 → 이력 조회 → 프롬프트 조립 (공통 단계) | `ConversationStompController.java:47-54` |
| A11 | `streamReply(...)`를 `boundedElastic` 스케줄러에서 구독한다. 조각마다 `full`에 이어 붙이고 `StreamEvent.chunk`를 `/topic/conversation/{deviceId}/{characterId}`로 보낸다 | `ConversationStompController.java:56-61`, `:92-94` |
| A12 | 완료(`doOnComplete`): 누적 텍스트가 비어 있으면 `ERROR("응답을 생성하지 못했습니다.")`를 보낸다. 아니면 어시스턴트 메시지를 저장하고 `StreamEvent.done(MessageResponse)`를 보낸다 | `ConversationStompController.java:62-72` |
| A13 | 오류(`doOnError`): 경고 로그를 남기고 `ERROR("죄송해요, 지금은 답변을 생성할 수 없어요.")`를 보낸다. `onErrorComplete()`로 오류를 삼킨다 | `ConversationStompController.java:73-79` |
| A14 | 검증 실패(`content`가 비어 있음 등): `@MessageExceptionHandler`가 `ERROR("메시지를 보낼 수 없습니다.")`를 같은 토픽으로 보낸다 | `ConversationStompController.java:82-90` |
| A15 | 이벤트 형식: `StreamEvent(type, messageId, content, createdAt)`. `type`은 `CHUNK`, `DONE`, `ERROR` 중 하나다 | `apps/backend/src/main/java/com/storia/backend/dto/StreamEvent.java:8-20` |

**서버 → 앱 (응답 경로)**

| # | 단계 | 근거 |
|---|---|---|
| A16 | 구독 콜백이 JSON을 `StreamEventDto`로 파싱해 `type`별로 핸들러를 호출한다 | `websocket.ts:9-14`, `:37-48` |
| A17 | `CHUNK` → `onChunk`: `streamingByCharacterId[characterId]`에 조각을 이어 붙인다 | `useConversationStore.ts:108-114` |
| A18 | `DONE` → `onDone`: 서버가 저장한 어시스턴트 메시지(서버 ID)를 목록에 추가하고 스트리밍 버퍼를 비운다. 캐시에 쓴 뒤 `notifyAssistantReply`를 호출한다. 이 래퍼가 캐릭터 이름을 찾아(없으면 `"Storia"`) 네이티브 `notifyNewMessage(name, content)`를 부른다 | `useConversationStore.ts:115-129`(호출 `:128`), 래퍼 `:14-17`, import `:2` |
| A19 | `ERROR` → `onError`: 스토어 `error`에 메시지를 넣고 스트리밍 버퍼를 비운다 | `useConversationStore.ts:130-134` |
| A20 | 렌더: `streamingContent`가 있으면 임시 말풍선(placeholder id)을 목록 끝에 붙여 타이핑 효과를 낸다. 스트리밍 전에 `isSending && !streamingContent`이면 "답변을 생각하는 중" 배너를 보인다 | `ChatRoomScreen.tsx:64-74`, `:114` |

### 1-3. 경로 A의 실패 처리

| 상황 | 동작 | 근거 |
|---|---|---|
| 처음 연결 실패/타임아웃 | transport를 `rest`로 확정하고 이후 경로 B로 보낸다 | `useConversationStore.ts:141-146` |
| 연결 후 끊김 | STOMP 클라이언트가 지수 백오프로 자동 재연결하고, 화면에는 "재연결 중" 배너를 띄운다. 그동안 보내는 메시지는 REST로 간다 | `websocket.ts:105-111`, `ChatRoomScreen.tsx:108`, `useConversationStore.ts:149-153` |
| `isSocketConnected` 확인과 publish 사이에 끊김 | `sendConversationMessage`가 `false`를 반환한다. 낙관적 사용자 메시지를 제거하고 REST로 다시 보낸다 | `useConversationStore.ts:170-184`, `websocket.ts:144-147` |
| 서버가 `ERROR` 이벤트 전송 | `error` 상태를 세팅한다. 화면은 이 값을 배너로 보여 주고, 탭하면 `loadMessages`를 다시 호출한다 | `useConversationStore.ts:130-134`, `ChatRoomScreen.tsx:98-107` |

---

## 2. 경로 B — REST 폴백

### 2-1. 요약

```
ChatRoomScreen.handleSend
  → useConversationStore.sendMessage
    → (ws 불가) sendViaRest
      → postMessage → apiPost  POST /api/conversations/{characterId}/messages
                              │       헤더 X-Device-Id, 본문 {"content": "..."}
         ConversationController.postMessage
           → 사용자 메시지 저장 → 이력 조회 → 프롬프트 조립
           → GeminiService.streamReply 를 joining 으로 모아 block()
           → 어시스턴트 메시지 저장
           → 201 {userMessage, assistantMessage}
                              │
    스토어가 [userMessage, assistantMessage] 를 한 번에 추가 → 렌더
```

### 2-2. 단계별 상세

**앱 → 서버**

| # | 단계 | 근거 |
|---|---|---|
| B1 | REST로 가는 조건: (a) 첫 연결 시도 실패로 transport가 `rest`, (b) transport가 `ws`여도 전송 시점에 소켓이 연결 상태가 아님, (c) 발행 직전에 끊겨 `sendConversationMessage`가 `false` | `useConversationStore.ts:141-153`, `:170-184` |
| B2 | `sendViaRest`는 `postMessage(characterId, content)`를 호출한다. 이 함수는 `sendMessage`의 마지막 줄(`:184`)과, 음성 통화용 `sendMessageViaRest`(`:186`)가 함께 쓴다 | `useConversationStore.ts:50-59`, `:184`, `:186` |
| B3 | `apiPost`가 `POST {API_BASE_URL}/api/conversations/{characterId}/messages`를 보낸다. 헤더는 `Content-Type: application/json`과 `X-Device-Id`다. 응답이 `ok`가 아니면 `ApiError`를 던진다 | `apps/client/src/api/conversations.ts:34-42`, `apps/client/src/api/client.ts:13-34`, `:40-42` |

**서버 처리**

| # | 단계 | 근거 |
|---|---|---|
| B4 | `@PostMapping("/{characterId}/messages")`가 `201 CREATED`로 응답한다. `@Valid @RequestBody MessageRequest`(`content`는 `@NotBlank`)를 검증한다 | `apps/backend/src/main/java/com/storia/backend/controller/ConversationController.java:44-53` |
| B5 | 사용자 메시지 저장 → 이력 조회 → 프롬프트 조립 (공통 단계) | `ConversationController.java:54-58` |
| B6 | `streamReply(...)` 조각을 `Collectors.joining()`으로 합쳐 `block()`으로 기다린다. 결과가 비면 "죄송해요, 지금은 답변을 생성할 수 없어요."로 대체한다. 오류가 나도 같은 문장으로 대체한다 | `ConversationController.java:60-66` |
| B7 | 어시스턴트 메시지를 저장한다. 오류 때 쓴 대체 문장도 어시스턴트 메시지로 저장된다 | `ConversationController.java:68`, `ConversationService.java:41-49` |
| B8 | `MessageExchangeResponse(userMessage, assistantMessage)`를 반환한다 | `ConversationController.java:70-71`, `apps/backend/src/main/java/com/storia/backend/dto/MessageExchangeResponse.java:3` |
| B9 | 검증 실패는 400 `VALIDATION_ERROR`, 기기 헤더 누락은 400 `MISSING_HEADER`, 캐릭터가 없으면 404 `NOT_FOUND`다 | `apps/backend/src/main/java/com/storia/backend/exception/GlobalExceptionHandler.java:23-26`, `:41-54` |

**서버 → 앱 (응답 경로)**

| # | 단계 | 근거 |
|---|---|---|
| B10 | DTO를 파싱한다. `role`은 `USER`/`ASSISTANT`에서 소문자로 변환한다 | `apps/client/src/api/conversations.ts:11-18`, `:38-41` |
| B11 | 기존 목록 뒤에 `[userMessage, assistantMessage]`를 한 번에 추가하고 캐시에 쓴다. 이어서 `notifyAssistantReply`를 호출하고, 이 래퍼가 네이티브 `notifyNewMessage(name, content)`를 부른다(경로 A의 A18과 같은 래퍼). 스트리밍 버퍼는 쓰지 않아 타이핑 효과가 없다 | `useConversationStore.ts:51-58`(호출 `:57`), 래퍼 `:14-17` |
| B12 | 대기 중에는 "답변을 생각하는 중이에요… (20~40초)" 배너가 보인다 | `ChatRoomScreen.tsx:114` 부근(`isSending && !streamingContent`) |
| B13 | 요청이 실패(`ApiError`)하면 `sendMessage`가 reject되고, `handleSend`가 `sendError`로 잡아 재시도 UI에 쓴다 | `useConversationStore.ts:184`, `ChatRoomScreen.tsx:83-85` |

---

## 3. 두 경로 비교

| 항목 | A. STOMP 스트리밍 | B. REST 폴백 |
|---|---|---|
| 사용자 메시지 | 낙관적으로 먼저 추가한다(음수 localId). 서버 ID로 교체하지 않는다 | 응답에서 서버 ID가 있는 사본을 받는다 |
| 어시스턴트 응답 | CHUNK 여러 번 + DONE 한 번 | 응답 한 번에 전체 |
| `sendMessage` 완료 시점 | 발행 직후 (응답 전) | 응답을 모두 받은 뒤 |
| Gemini 실패 시 | `ERROR` 이벤트가 오고 어시스턴트 메시지는 저장되지 않는다 | 대체 문장을 어시스턴트 메시지로 **저장**하고 정상 응답으로 돌려준다 |
| 빈 응답 | `ERROR("응답을 생성하지 못했습니다.")`, 저장 안 함 | 대체 문장으로 저장 |
| 서버 쪽 코드 | `ConversationStompController` | `ConversationController` |

양쪽 모두 시스템 프롬프트 조립(`ChatContextAssembler`)은 같은 클래스를 쓴다(`ChatContextAssembler.java:13-17`의 설명, `ConversationStompController.java:53`, `ConversationController.java:57`).

---

## 미확인

아래는 이 문서를 쓰는 동안 **직접 열어 확인하지 않았거나**, 코드로는 확정할 수 없는 내용이다. 문서 본문에 쓴 내용과 구분해서 읽어야 한다.

**열어 보지 않은 파일**
- `apps/backend/.../config/WebConfig.java`의 CORS 설정. 이 파일은 열지 않았고, grep으로 인터셉터 설정만 훑었다. `AdminWebConfig`가 `/api/admin/**`에만 걸린다는 것까지만 봤다. 따라서 `/api/conversations/**`와 `/ws`에 다른 인터셉터나 필터가 걸려 있는지는 확인하지 못했다.
- `ConversationRepository`, `MessageRepository`, `UserRepository`, 엔티티(`Message`, `Conversation`, `User`)의 구현. `getCreatedAt` 값이 언제 채워지는지(JPA auditing 등)는 보지 않았다.
- `CharacterLoreService.searchCharacterLore`와 RAG 내부 동작. `ChatContextAssembler`가 호출하는 부분까지만 읽었다.
- `GeminiProperties`, `GeminiWebClientConfig`. 모델 이름, 기본 URL, `isConfigured()` 조건은 확인하지 않았다.
- `apps/client/src/api/calls.ts`, `tts.ts`, `useVoiceCallStore.ts`. 음성 통화 쪽에서 `sendMessageViaRest`를 어떻게 쓰는지는 보지 않았다(스토어의 주석과 정의만 읽었다).
- `MessageBubble`과 `ChatRoomScreen.tsx`의 나머지 렌더링 코드, `sendError` 재시도 UI의 구체 동작(`:125-135` 부근).
- `notifyNewMessage`(`apps/client/modules/storia-native`)의 네이티브 구현.
- `docs/api.md`, `docs/architecture/` 등 기존 문서. 이 문서는 코드만 근거로 했고 기존 문서와 일치하는지는 대조하지 않았다.

**코드만으로는 확정할 수 없거나 실행해 보지 않은 내용**
- STOMP CONNECT 때 보낸 `X-Device-Id`는 서버에서 검사하지 않는다. `@Header("X-Device-Id")`는 SEND 프레임의 헤더에서 읽는다(`ConversationStompController.java:44`). CONNECT 시점 인증 인터셉터가 있는지는 확인하지 못했다. 인증이 기기 ID 하나뿐이라는 점은 `MessageController.java:12-17`의 주석에서만 확인했다.
- 구독 목적지에 `deviceId`가 들어가므로 다른 기기가 그 목적지를 구독해 이벤트를 엿볼 수 있는지는 확인하지 못했다. 단순 브로커에 구독 권한 검사가 있는지 열어 보지 않았다.
- WebSocket 경로에서 캐릭터가 없는 경우(`ResourceNotFoundException`)나 `X-Device-Id` 헤더가 없는 경우의 동작. `@MessageExceptionHandler`는 `MethodArgumentNotValidException`만 처리한다(`ConversationStompController.java:82`). 그 외 예외는 STOMP ERROR 프레임이 되어 연결이 끊길 수 있다고 추정하지만, 실제로 확인하지 않았다.
- 스트리밍 도중 소켓이 끊기면 서버가 계속 생성해 DB에 저장하는지, 앱 쪽에서 남은 스트리밍 버퍼가 어떻게 되는지. 코드상 서버는 구독자와 무관하게 `Flux`를 끝까지 소비해 저장할 것으로 보이고, 앱은 `DONE`을 못 받으면 버퍼가 남을 수 있다. 그 뒤 `loadMessages`로 복구되는지도 시도해 보지 않았다.
- WS 경로의 낙관적 사용자 메시지(음수 ID)는 `DONE` 뒤에도 서버 ID로 바뀌지 않는다. 다음 `loadMessages` 때 서버 이력으로 덮이는 것으로 읽었지만, 실행해서 확인하지 않았다.
- 연결 타임아웃(4초), 재연결(2~30초), Gemini 조각 타임아웃(60초) 값이 실제 환경(네트워크, 배포)에서 적절한지.
- `ws://`/`wss://` 변환은 `API_BASE_URL`의 `http` 접두사를 `ws`로 바꾸는 것만 확인했다(`websocket.ts:34`). 배포 환경의 프록시나 로드밸런서가 `/ws` 업그레이드를 통과시키는지는 확인하지 못했다.
- 이 문서의 `path:line`은 작성 시점(브랜치 `docs/text-chat-flow`)에 읽은 파일 기준이다. 이후 코드가 바뀌면 줄 번호가 어긋난다. `ChatRoomScreen.tsx:114`(B12)는 `grep`으로 찾은 줄 번호이고, 나머지 줄은 `cat -n` 출력에서 직접 읽었다.
- 자동 테스트(`useConversationStore.test.ts`, `ConversationLoreChatTest.java` 등)는 열지 않았다. 테스트가 이 흐름을 실제로 검증하는지는 모른다.
