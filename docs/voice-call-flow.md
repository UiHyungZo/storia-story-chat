# 음성 통화 흐름 (마이크 입력 → 응답 재생)

음성 통화에는 두 경로가 있다. 어느 경로를 탈지는 서버가 정하지 않고, **클라이언트가 LiveKit room에 agent 참가자가 있는지 보고 정한다.**

| 구분 | turn 모드 ("축소판 A안") | agent 모드 ("완전한 A안") |
| --- | --- | --- |
| 오디오 수신 | 백엔드가 Track Egress를 시작하고, egress가 WebSocket으로 PCM을 보낸다 | `apps/python-sidecar` 워커가 room에서 유저 트랙을 직접 구독한다 |
| STT | 턴이 끝난 뒤 배치로 한 번 (Google STT REST) | 워커가 실시간으로 (`google.STT`) |
| 응답 생성 | 백엔드가 직접 Gemini 호출 | 워커가 백엔드 REST를 호출하고, 백엔드가 Gemini를 호출 |
| TTS | 클라이언트가 `GET /api/messages/{id}/audio`로 받아 재생 | 워커가 합성해서 room에 publish하고, 클라이언트는 WebRTC로 듣는다 |
| 턴 진행 | 버튼으로 시작/종료하는 턴제 | 워커의 VAD가 턴을 나눈다 |

근거 코드 경로는 저장소 루트 기준 `path:line`이다. 줄 번호는 이 브랜치(`docs/voice-call-flow`) 기준이고, 코드가 바뀌면 어긋난다.

## 0. 공통: 입장과 모드 판별

| # | 단계 | 내용 | 근거 |
| --- | --- | --- | --- |
| 0-1 | 통화 시작 | `startCall`이 `mode="turn"`으로 초기화하고 토큰을 요청한다 | `apps/client/src/store/useVoiceCallStore.ts:192-202` |
| 0-2 | 토큰 API | `POST /api/calls/{characterId}/token`. LiveKit 설정이 비어 있으면 503 | `apps/backend/src/main/java/com/storia/backend/controller/VoiceCallController.java:34-42` |
| 0-3 | 설정 판정 | `host`, `apiKey`, `apiSecret`, `egressAudioWsUrl`이 모두 있어야 configured | `apps/backend/src/main/java/com/storia/backend/config/LiveKitProperties.java:16-18` |
| 0-4 | 토큰 발급 | room 이름은 `call-{deviceId}-{characterId}`. publish/subscribe 권한을 모두 준다 | `apps/backend/src/main/java/com/storia/backend/voice/VoiceCallService.java:59-67`, `:147-149` |
| 0-5 | room 접속 | `room.connect(url, token)` 뒤 이미 있는 원격 참가자를 훑는다 | `apps/client/src/store/useVoiceCallStore.ts:225-226` |
| 0-6 | 모드 전환 | `ParticipantConnected`에서 `participant.isAgent`면 `mode="agent"`로 바꾸고 오디오 세션을 시작한다 | `apps/client/src/store/useVoiceCallStore.ts:86-94`, `:208` |
| 0-7 | agent 이탈 | agent 참가자가 나가면 `mode="turn"`으로 되돌린다 | `apps/client/src/store/useVoiceCallStore.ts:209-213` |
| 0-8 | UI | 오버레이 버튼이 `startListening`/`stopListening`을 호출한다 | `apps/client/src/components/VoiceCallOverlay.tsx:65` |

## 1. turn 모드 (Track Egress + 배치 STT/Gemini/TTS)

```
[앱] 마이크 publish ──▶ LiveKit ──Track Egress(WS, PCM)──▶ [백엔드 /egress/audio]
 │ POST /turns(trackSid)                                          │ 버퍼에 누적
 │                                                                │
 │ 마이크 unpublish ─▶ egress WS 종료 ─▶ completeTurn (비동기)
 │                                          STT → 메시지 저장 → (세계관 RAG) → Gemini → 응답 저장
 └─ GET /turns/{id} 폴링(600ms) ◀── done + assistantMessageId
    └─ HEAD → GET /messages/{id}/audio (TTS) ─▶ 재생
```

| # | 단계 | 내용 | 근거 |
| --- | --- | --- | --- |
| 1-1 | 마이크 켜기 | `setMicrophoneEnabled(true)`로 마이크 트랙을 publish한다. `trackSid`가 없으면 에러 | `apps/client/src/store/useVoiceCallStore.ts:259-264` |
| 1-2 | 턴 시작 요청 | `POST /api/calls/{characterId}/turns`에 `{roomName, trackSid}`를 보낸다 | `apps/client/src/api/calls.ts:19-25`, `apps/client/src/store/useVoiceCallStore.ts:266-267` |
| 1-3 | 서버 턴 세션 생성 | 컨트롤러가 `startTurn`을 호출하고, 레지스트리가 UUID `turnId`로 `RECORDING` 상태 세션을 만든다 | `apps/backend/src/main/java/com/storia/backend/controller/VoiceCallController.java:44-54`, `apps/backend/src/main/java/com/storia/backend/voice/VoiceTurnRegistry.java:27-31`, `apps/backend/src/main/java/com/storia/backend/voice/VoiceTurnSession.java:10-12`, `:25` |
| 1-4 | Egress 시작 | `startTrackEgress(roomName, egressWsUrl?turnId=..., trackSid)`. 실패하면 세션을 지우고 예외를 던진다 | `apps/backend/src/main/java/com/storia/backend/voice/VoiceCallService.java:70-84` |
| 1-5 | egress WS 엔드포인트 | 원시 WebSocket 핸들러를 `/egress/audio`에 등록한다 (STOMP와 별개) | `apps/backend/src/main/java/com/storia/backend/config/VoiceEgressWebSocketConfig.java:22-25` |
| 1-6 | 연결 | 쿼리의 `turnId`를 세션 속성에 저장한다. 별도 인증은 없고 UUID가 사실상 bearer 역할을 한다 | `apps/backend/src/main/java/com/storia/backend/voice/VoiceEgressWebSocketHandler.java:37-42`, 주석 `:21-24` |
| 1-7 | 오디오 수신 | 바이너리 프레임을 `appendAudio`로 `ByteArrayOutputStream`에 계속 쌓는다. 텍스트 프레임은 debug 로그만 남기고 버린다 | `apps/backend/src/main/java/com/storia/backend/voice/VoiceEgressWebSocketHandler.java:44-59`, `apps/backend/src/main/java/com/storia/backend/voice/VoiceTurnSession.java:37-39` |
| 1-8 | 말 끝 신호 | 앱이 마이크 트랙을 mute가 아니라 **unpublish**하면 egress WS가 닫힌다. 이 종료가 곧 턴 종료 신호다. 앱은 `thinking`으로 바꾸고 폴링을 시작한다 | `apps/client/src/store/useVoiceCallStore.ts:273-294`, 주석 `:279-283` |
| 1-9 | 턴 완료 트리거 | `afterConnectionClosed`에서 `completeTurn(turnId)`를 부른다 | `apps/backend/src/main/java/com/storia/backend/voice/VoiceEgressWebSocketHandler.java:61-68` |
| 1-10 | 처리 시작 | `@Async`로 실행하고 상태를 `PROCESSING`으로 바꾼 뒤 누적 오디오를 꺼낸다 | `apps/backend/src/main/java/com/storia/backend/voice/VoiceCallService.java:93-102`, `apps/backend/src/main/java/com/storia/backend/voice/VoiceTurnSession.java:45-47` |
| 1-11 | 배치 STT | LINEAR16 PCM을 base64로 Google `speech:recognize`에 한 번에 보낸다. 샘플레이트 48000, 채널 2, `ko-KR` | `apps/backend/src/main/java/com/storia/backend/service/SttService.java:30-55`, `apps/backend/src/main/resources/application.yml:34-41` |
| 1-12 | STT 실패/무음 | 키가 없거나 오디오가 비었거나 인식 실패면 `null`을 반환한다. 그러면 "음성을 인식하지 못했어요." 에러로 턴을 끝낸다 | `apps/backend/src/main/java/com/storia/backend/service/SttService.java:31-33`, `:60-63`, `apps/backend/src/main/java/com/storia/backend/voice/VoiceCallService.java:103-107` |
| 1-13 | 유저 발화 저장 | 전사 텍스트를 USER 메시지로 저장한다 | `apps/backend/src/main/java/com/storia/backend/voice/VoiceCallService.java:109`, `apps/backend/src/main/java/com/storia/backend/service/ConversationService.java:35-40` |
| 1-14 | 프롬프트 조립 | 히스토리를 읽고, 캐릭터 시스템 프롬프트에 세계관(lore) RAG 결과를 덧붙인다. RAG가 꺼져 있거나 실패하면 기본 프롬프트로 진행한다 | `apps/backend/src/main/java/com/storia/backend/voice/VoiceCallService.java:110-113`, `apps/backend/src/main/java/com/storia/backend/service/ChatContextAssembler.java:48-70` |
| 1-15 | Gemini 호출 | `streamReply(...)`를 `joining()`으로 모아 `block()`한다. 비어 있거나 오류면 "죄송해요, 지금은 답변을 생성할 수 없어요."로 대체한다. 청크 타임아웃은 60초 | `apps/backend/src/main/java/com/storia/backend/voice/VoiceCallService.java:114-120`, `apps/backend/src/main/java/com/storia/backend/service/GeminiService.java:24`, `:30`, `:52` |
| 1-16 | 응답 저장 | ASSISTANT 메시지를 저장하고 FCM 푸시를 보낸다. 세션은 `DONE`이 되고 `assistantMessageId`를 갖는다 | `apps/backend/src/main/java/com/storia/backend/voice/VoiceCallService.java:122-124`, `apps/backend/src/main/java/com/storia/backend/service/ConversationService.java:42-49`, `apps/backend/src/main/java/com/storia/backend/voice/VoiceTurnSession.java:49-52` |
| 1-17 | 예외 처리 | 처리 중 예외가 나면 `ERROR`("응답 생성에 실패했습니다.")로 끝낸다 | `apps/backend/src/main/java/com/storia/backend/voice/VoiceCallService.java:125-128` |
| 1-18 | 폴링 | 앱이 600ms마다 `GET /api/calls/turns/{turnId}`를 부른다. 최대 75초이며, 넘으면 "응답이 너무 오래 걸려요." | `apps/client/src/store/useVoiceCallStore.ts:8-12`, `:163-182`, `apps/client/src/api/calls.ts:33-35`, `apps/backend/src/main/java/com/storia/backend/controller/VoiceCallController.java:56-59`, `apps/backend/src/main/java/com/storia/backend/voice/VoiceCallService.java:131-138` |
| 1-19 | 오디오 가용성 확인 | `done`이면 `HEAD /api/messages/{id}/audio`를 먼저 보낸다. 실패하면 텍스트만 남기고 `idle`로 돌아간다 | `apps/client/src/store/useVoiceCallStore.ts:122-129`, `apps/client/src/api/tts.ts:19-33` |
| 1-20 | TTS 합성 | `GET /api/messages/{id}/audio`가 `MessageService.synthesizeAudio`를 호출한다. 캐릭터의 `ttsVoiceId`로 Google TTS(MP3)를 호출한다. `voiceId`가 비면 기본 `ko-KR-Standard-A`를 쓴다. 합성 불가면 404 | `apps/backend/src/main/java/com/storia/backend/controller/MessageController.java:25-34`, `apps/backend/src/main/java/com/storia/backend/service/MessageService.java:36-71`, `apps/backend/src/main/java/com/storia/backend/service/TtsService.java:30-63`, `apps/backend/src/main/resources/application.yml:28-32` |
| 1-21 | 합성 캐시 | LRU 메모리 캐시이고 키는 `messageId\|voiceId`다. 같은 메시지에 HEAD와 GET이 동시에 오면 합성 한 번을 공유한다 | `apps/backend/src/main/java/com/storia/backend/service/MessageService.java:28-31`, `:44-65`, `:73-91` |
| 1-22 | 재생 | 오디오 세션을 playback 모드로 되돌린 뒤 `createAudioPlayer(url)`로 재생한다. `didJustFinish`가 오면 `idle`로 돌아가고, 최대 90초 안전 타이머가 있다 | `apps/client/src/store/useVoiceCallStore.ts:131-160` |
| 1-23 | 고아 턴 정리 | egress가 붙지 못해 `RECORDING`에서 멈춘 세션은 5분 뒤 스케줄러가 `ERROR`로 처리하고 제거한다 | `apps/backend/src/main/java/com/storia/backend/voice/VoiceTurnRegistry.java:19-23`, `:46-59` |

앱 위상은 `idle → listening → thinking → speaking → idle`이다. 에러가 나면 `error`로 간다 (`apps/client/src/store/useVoiceCallStore.ts:18`).

## 2. agent 모드 (python-sidecar)

```
[앱] 마이크 publish(한 번, 통화 내내 유지) ──WebRTC──▶ LiveKit ──▶ [python-sidecar 워커]
                                                                      VAD → google.STT(스트리밍)
                                                                      → StoriaLLM → POST /api/conversations/{id}/messages ─▶ [Spring: 저장→RAG→Gemini→저장]
                                                                      ← 응답 텍스트
                                                                      → google.TTS(Chirp3 HD) ─ room에 오디오 publish
[앱] ◀── WebRTC 원격 오디오 트랙 구독 · 재생
```

| # | 단계 | 내용 | 근거 |
| --- | --- | --- | --- |
| 2-1 | 워커 진입 | `cli.run_app(WorkerOptions(entrypoint_fnc=entrypoint, port=8083))`. 워커 이름을 지정한 코드는 보이지 않는다. 주석상 `call-*` room에 automatic dispatch로 들어온다 | `apps/python-sidecar/agent.py:171-174`, 주석 `:15-17` |
| 2-2 | room 이름 파싱 | `ctx.room.name`에서 `call-` 접두사를 떼고 오른쪽에서 한 번만 잘라 `deviceId`와 `characterId`를 얻는다 | `apps/python-sidecar/agent.py:45-53`, `:138` |
| 2-3 | 세션 구성 | `AgentSession`에 `llm=StoriaLLM`, `vad=silero`, `stt=google.STT("ko-KR")`, `tts=google.TTS(ko-KR-Chirp3-HD-Charon, LINEAR16, 48kHz, 비스트리밍)`을 넣는다 | `apps/python-sidecar/agent.py:143-161` |
| 2-4 | 클라이언트 쪽 준비 | agent를 감지하면 즉시 `audioSession.start()`를 부른다. agent 트랙이 구독되면 재차 보장한다 | `apps/client/src/store/useVoiceCallStore.ts:86-102`, `apps/client/src/native/livekitAudioSession.ts:13-15` |
| 2-5 | 마이크 입력 | 버튼을 누르면 마이크를 한 번 publish하고 통화가 끝날 때까지 유지한다. `stopListening`은 agent 모드에서 아무것도 하지 않는다. egress와 폴링은 쓰지 않는다 | `apps/client/src/store/useVoiceCallStore.ts:249-256`, `:273-277` |
| 2-6 | 턴 감지와 STT | 워커의 Silero VAD가 턴을 나누고 Google STT가 실시간으로 전사한다 | `apps/python-sidecar/agent.py:145-146` |
| 2-7 | 발화 추출 | `StoriaLLMStream._run`이 `chat_ctx.items`를 뒤에서부터 훑어 `role="user"`인 마지막 `ChatMessage`의 텍스트를 가져온다. 없으면 "죄송해요, 잘 못 들었어요." | `apps/python-sidecar/agent.py:75-88` |
| 2-8 | 백엔드 위임 | `POST /api/conversations/{characterId}/messages`를 `X-Device-Id` 헤더와 `{content}` 본문으로 호출하고 `assistantMessage.content`를 꺼낸다. HTTP 타임아웃은 90초 | `apps/python-sidecar/storia_client.py:21-36`, `apps/python-sidecar/agent.py:88` |
| 2-9 | 백엔드 처리 | 유저 메시지 저장 → 히스토리/프롬프트(세계관 RAG 포함) → Gemini → 어시스턴트 메시지 저장(+FCM) 순서다. turn 모드와 같은 서비스 코드를 쓴다 | `apps/backend/src/main/java/com/storia/backend/controller/ConversationController.java:49-69`, `apps/backend/src/main/java/com/storia/backend/service/ConversationService.java:35-49` |
| 2-10 | LLM 단계 출력 | 응답 텍스트 전체를 `ChatChunk` 하나로 흘린다. 그러면 LiveKit이 이를 LLM 출력으로 보고 TTS로 넘긴다 | `apps/python-sidecar/agent.py:90-95`, `:98-125` |
| 2-11 | TTS와 재생 | 워커가 합성한 음성을 같은 room에 publish한다. 클라이언트는 원격 오디오 트랙을 WebRTC로 재생하고, `ActiveSpeakersChanged`로 `agentSpeaking`만 갱신한다 | `apps/python-sidecar/agent.py:154-168`, `apps/client/src/store/useVoiceCallStore.ts:214-218` |
| 2-12 | 종료 | `endCall`이 room을 끊는다. 워커는 shutdown 콜백으로 httpx 클라이언트를 닫는다 | `apps/client/src/store/useVoiceCallStore.ts:232-244`, `apps/python-sidecar/agent.py:167` |

## 3. 두 경로의 차이 (코드에서 확인된 것)

- **TTS 보이스가 다르다.** turn 모드는 캐릭터의 `ttsVoiceId`나 기본값 `ko-KR-Standard-A`를 쓴다 (`MessageService.java:43`, `application.yml:32`). agent 모드는 `ko-KR-Chirp3-HD-Charon`으로 고정돼 있어 캐릭터별 보이스가 반영되지 않는다 (`apps/python-sidecar/agent.py:155`).
- **Google 인증 방식이 다르다.** 백엔드는 단순 API 키(`STT_API_KEY`, `TTS_API_KEY`)를 쓴다 (`application.yml:29`, `:35`). 워커는 서비스 계정 JSON을 요구한다 (`apps/python-sidecar/agent.py:141-142`).
- **응답 오디오를 서버에 남기는지가 다르다.** turn 모드는 메시지 오디오를 요청 시 합성하고 메모리 LRU에만 캐시한다. 디스크에는 저장하지 않는다 (`apps/client/src/api/tts.ts:3-5`, `MessageService.java:28`). agent 모드의 합성 음성은 백엔드를 거치지 않는다.
- **지연 허용치가 다르다.** turn 모드는 앱이 75초까지 폴링한다. agent 모드는 워커 → 백엔드 HTTP가 90초다. 둘 다 Gemini 응답이 30~46초까지 걸릴 수 있다는 주석에서 나온 값이다 (`useVoiceCallStore.ts:9-12`, `storia_client.py:16-21`).
- **저장과 푸시 로직은 하나다.** 두 경로 모두 `ConversationService.postMessage`/`postAssistantMessage`로 모인다. 그래서 어시스턴트 응답마다 FCM 푸시가 나간다 (`ConversationService.java:44-45`).

## 4. 미확인

아래는 이번 작업에서 해당 코드를 직접 열어 확인하지 못했거나, 코드만으로는 증명되지 않는 내용이다.

1. **agent 워커의 실제 자동 투입 조건.** 워커가 `call-*` room에 automatic dispatch로 들어오는 것은 `agent.py` docstring(`:15-17`)에 적힌 검증 기록이다. LiveKit 프로젝트나 dispatch 규칙 설정, 워커 이름 지정 여부는 코드에 없어 확인하지 못했다.
2. **`participant.isAgent`가 참이 되는 조건.** `livekit-client` 라이브러리 내부 동작이고 `node_modules`를 열지 않았다. agent가 hidden participant라는 설명은 주석(`useVoiceCallStore.ts:206-207`)에 근거한다.
3. **LiveKit Agents SDK 내부 동작.** VAD 종료 판정 기준, STT 스트리밍 방식, `ChatChunk`가 TTS로 넘어가는 과정, 합성 음성이 room에 publish되는 방식은 `livekit-agents` 라이브러리 내부이며 열어보지 않았다. 문서의 해당 서술은 `agent.py`의 주석과 호출 구성에서 읽은 것이다.
4. **Track Egress 원격 동작.** LiveKit Cloud가 egress WS에 보내는 PCM 포맷(`pcm_s16le`, 스테레오, 48kHz)은 `VoiceEgressWebSocketHandler.java:15-16` 주석과 `application.yml:39-41`에 적힌 설명이다. 실제 프레임 구조는 확인하지 못했다.
5. **`GeminiService.streamReply`의 요청 구성.** 모델명, 히스토리 변환, 스트리밍 파싱은 읽지 않았다. 확인한 것은 시그니처(`:30`)와 타임아웃(`:24`, `:52`)뿐이다.
6. **세계관 RAG 내부.** `CharacterLoreService.searchCharacterLore`와 질의 생성 `buildQuery`는 열지 않았다. 확인한 것은 `ChatContextAssembler.assemble`의 분기뿐이다.
7. **iOS/Android 네이티브 오디오 세션.** `audioSession.start/stop`은 래퍼(`livekitAudioSession.ts:13-15`)만 확인했다. 실제 `AudioSession` 동작과 `.web.ts` 구현은 확인하지 못했다.
8. **`useVoiceCallStore.ts`의 에러 UI 표시.** `VoiceCallOverlay.tsx`는 구독 선언과 버튼 핸들러(`:19-26`, `:65`)만 보았고 나머지 렌더링은 읽지 않았다.
9. **`MessageService.synthesizeOnce` 이후 정리 로직과 상수.** `MAX_CACHED_AUDIO_BYTES` 값(파일 앞부분)은 읽지 않았다.
10. **사이드카 운영 문서와 설정.** `apps/python-sidecar/README.md`, `.env.example`, `requirements.txt`는 열지 않았다. 환경변수나 SDK 버전의 정확한 값은 이 문서에서 단정하지 않는다.
11. **실기기 동작과 지연.** 이 문서는 코드 읽기에 기반한다. 실행해서 확인한 내용은 없다. `docs/`의 기기 테스트 기록(최근 커밋 메시지에 언급된 문서)도 열지 않았다.
12. **프로덕션 배포 구성.** `egressAudioWsUrl`에 공개 주소가 필요한 점은 `LiveKitProperties.java:5-12`와 `application.yml:47-49` 주석에서 읽었다. 실제 배포 환경의 값과 터널 구성은 확인하지 못했다.
