[Notion](https://www.notion.so/PvP-FE-2e61734cf3f180648acec4d4b042befc?source=copy_link)

# **배경 (Background)**

## **프로젝트 목표 (Objective)**

- **실시간 PvP 플로우 제공**
    - 사용자가 PvP 모드에서 `매칭(또는 초대) → 룸 입장 → 주제/조건 확정 → 동시 녹음 → 제출 → 결과 확인` 흐름을 끊김 없이 완료할 수 있도록 한다.
    - 각 단계(대기/준비/진행/완료/종료)의 상태를 UI에 명확히 표현한다.
- **소켓 기반 동기화 및 공정성 확보**
    - 두 사용자의 진행 상태를 소켓 이벤트로 동기화하여 **동시 시작/동시 종료**가 보장되도록 한다.
    - 동일한 카테고리/키워드(또는 동일 조건)에서 대결이 진행되도록 룸 단위로 조건을 고정한다.
    - 사용자 이탈/지연(네트워크) 상황에서도 룸 상태가 불일치하지 않도록 최소한의 동기화 규칙을 정의한다.
- **음성 녹음 경험 안정화**
    - PvP 시작 전 마이크 권한을 확인하고, 거부/차단 시 안내 및 대체 경로(재시도/설정 이동/대결 종료)를 제공한다.
    - 녹음 시작/중지/재녹음/제출 동작을 안정적으로 제공하고, 녹음 진행 상태(타이머, 제출 여부)를 명확히 표시한다.
- **제출 및 결과 산출 UX 일관성**
    - 제출 이후 결과 산출(평가/AI 판단)을 기다리는 동안 로딩 상태를 일관되게 제공한다.
    - 결과 화면에서 승패/점수/판정 근거(간단 요약)를 명확히 보여주고, 사용자가 다음 행동(재대결/나가기/학습 이어하기)을 선택할 수 있게 한다.
- **장애/예외 상황 처리 표준화**
    - 매칭 실패, 소켓 연결 끊김, 상대 이탈, 업로드 실패, 결과 산출 지연/실패 등 주요 예외 케이스에 대해 표준 동작을 정의한다.
        - 예: 재연결 시도, 제한 시간 이후 무승부/기권 처리, 재시도 버튼 제공, 안전한 룸 종료
    - 사용자에게 이해 가능한 메시지를 제공하고, 화면이 멈추거나 상태가 꼬이지 않도록 한다.
- **기록/상태 반영**
    - 대결 종료 후 결과(승/패, 점수, 대결 정보)가 관련 화면(마이페이지/대시보드/기록 목록)에 즉시 반영되도록 캐시/상태 갱신 규칙을 제공한다.

# **목표가 아닌 것 (Non-goals) (Optional)**

- **실시간 음성 통화/대화 기능**
    - PvP는 음성 “통화”가 아니라 각자의 음성을 “녹음 제출”하는 방식에 집중한다.
    - 상대 음성을 실시간으로 듣거나 대화하는 기능은 포함하지 않는다.
- **대규모 랭킹/리그/토너먼트 시스템**
    - 시즌제 랭킹, 티어, 리그, 토너먼트, 클랜전 등 확장 경쟁 시스템은 이번 범위에 포함하지 않는다.
- **고급 매칭 시스템**
    - 실력 기반(MMR) 정교한 매칭, 다중 조건(언어/난이도/선호 키워드) 매칭 최적화는 제외한다.
    - 기본 매칭(랜덤/단순 조건) 수준으로 시작한다.
- **관전/리플레이/공유 기능**
    - 대결 결과를 다른 사용자가 관전하거나, 리플레이를 저장/공유하는 기능은 포함하지 않는다.
- **고급 음성 처리/편집**
    - 잡음 제거, 발화 분석(발음/속도/억양), 구간 편집 등은 지원하지 않는다.
    - 재녹음(다시 녹음) 수준의 단순 UX만 제공한다.
- **오프라인 PvP 및 장기 큐 기반 동기화**
    - 연결이 끊긴 상태에서 로컬에 저장 후 나중에 자동 동기화하는 비동기 PvP는 범위에서 제외한다.
    - 실시간 소켓 연결 기반의 동시 진행에 집중한다.
- **부정행위(치팅) 완전 방지**
    - 대본 읽기 감지, 음성 합성/녹음 파일 재생 감지 등 고도화된 치팅 탐지/차단은 이번 범위에 포함하지 않는다.
    - 최소한의 운영 정책/신고 체계는 추후 논의로 남긴다.
- **계정 제재/신고 등 운영 툴**
    - 신고 처리 백오피스, 제재/정지/차단 등 운영 어드민 기능은 이번 범위에 포함하지 않는다.

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

### 주요 페이지/컴포넌트 구조

**페이지(Pages):**

- **`/main` : 메인 페이지**
    - **주요 기능:**
        - 프로필 대시보드 제공
        - 각 모드로 라우팅
        - 레벨업 모드 최근 학습 기록 리스트 제공
        - PvP 모드 최근 대결 기록 리스트 제공
        - 챌린지 모드 어제의 랭킹 리스트 제공
    - **라우팅:**
        - 프로필 대시보드 클릭  → `/mypage`로 라우팅
        - 레벨업 모드 클릭 → `/levelup/start` 로 라우팅
        - PvP 모드 클릭 → `/pvp` 로 라우팅
        - 챌린지 모드 클릭 → `/challenge` 로 라우팅
        - 어제의 랭킹 클릭 → `/challenge/ranking` 으로 라우팅
        - 최근 학습 기록 더보기 클릭 → `/mypage`로 라우팅
        - 최근 대결 기록 더보기 클릭 → `/mypage`로 라우팅
    - **사용 컴포넌트:**
        - `Header`
        - `ProfileDashboard`
        - `LevelUpModeButton`
        - `PvPModeButton`
        - `ChallengeModeButton`
        - `RankingPreview`
        - `RecentLevelUpCardList`
        - `RecentPvPCardList`
        - `ShowMoreButton`
    - **데이터 로딩 시점:**
        - 페이지 진입 시, 프로필 대시보드 가져오기 위해 GET `/users/me` API 사용
        - 페이지 진입 시 최근 학습 기록 가져오기 위해 GET `/cards` API 사용
            - sort → `updated_at` 으로 보내기(기본값)
            - cursor → `nextCursor`
            - size 3으로 보내기
        - 페이지 진입 시 최근 대결 기록 가져오기 위해 GET `/pvp/my-rooms` API 사용
            - cursor → `nextCursor`
            - size 3으로 보내기
        - 페이지 진입 시, 어제의 랭킹 결과를 가져오기 위해 GET `/challenges` API 사용
            - offset 1로 보내기
- **`/pvp` : pvp 페이지**
    - **주요 기능:**
        - 최근 대결 기록 제공
        - 매칭 만들기 및 매칭 입장하기 선택 가능
    - **라우팅:**
        - `JoinMatchButton` 클릭 시 → `/pvp/rooms` 페이지로 라우팅
        - `CreateMatchButton` 클릭 시 → `/pvp/create` 페이지로 라우팅
        - `BackButton` 클릭 시 → `/main` 으로 라우팅
    - **사용 컴포넌트:**
        - `Header`
        - `BackButton`
        - `PvPConsentModal`
        - `JoinMatchButton`
        - `CreateMatchButton`
        - `RecentPvPCardList`
        - `ShowMoreButton`
    - **데이터 로딩 시점:**
        - 페이지 진입 시 PvP 약관 동의 상태 확인을 위해 GET `/pvp/consent` API 사용
        - PvP 미동의 상태일 시 `PvPConsentModal` 을 오픈 → 동의 처리를 위해 POST `/pvp/consent` API 사용
        - 페이지 진입 시, 최근 대결 기록 가져오기 위해 GET `/pvp/my-rooms` API 사용
            - cursor → `nextCursor`
            - size → 4
- **`/pvp/create`: 매칭 방 만들기 페이지**
    - **주요 기능:**
        - 방 카테고리 설정
        - 방 이름 설정
        - 매칭 방 만들기
    - **라우팅:**
        - `CreateRoomButton` 클릭 시 → `/pvp/rooms/{roomId}/waiting` 으로 라우팅
    - **사용 컴포넌트:**
        - `Header`
        - `BackButton`
        - `CategoryList`
        - `RoomNameForm`
        - `RoomCreateFailToastMessage`
        - `CreateRoomButton`
    - **데이터 로딩 시점:**
        - 페이지 진입 시 카테고리 목록 조회를 위해 GET `/categories` API 사용
        - 방 이름 설정 후 CreateRoomButton 클릭 시 POST `/pvp/rooms` API 사용
        - 방 생성과 동시에 Socket 연결
            - status: `OPEN`
- **`/pvp/rooms` : 매칭 입장하기 페이지(방 목록)**
    - **주요 기능:**
        - 입장 가능한 방 목록 제공
        - 방 목록 필터링 기능 제공
    - **라우팅:**
        - 특정 `Room` 클릭 시 → `/pvp/rooms/{roomId}/matching` 으로 라우팅
    - **사용 컴포넌트:**
        - `Header`r
        - `BackButton`
        - `RoomList`
        - `Room`
        - `FilteringBottomSheet`
    - **데이터 로딩 시점:**
        - 페이지 진입 시 GET `/pvp/rooms?categoryId={categoryId}&cursor={cursor}&size={size}` API 사용
        - 카테고리 및 키워드 필터링 조건 적용 시 GET `/pvp/rooms?categoryId={categoryId}&cursor={cursor}&size={size}` API 사용
        - 방 클릭 시 POST `/pvp/rooms/{roomId}/join` API 사용
        - 방 입장과 동시에 Socket 연결
            - status: `MATCHED`
- **`/pvp/rooms/{roomId}/waiting` : 매칭 대기 페이지**
    - **주요 기능:**
        - 호스트가 참가자를 기다리는 화면 제공
    - **라우팅:**
        - 참가자가 들어와 매칭이 연결되면 → `/pvp/rooms/{roomId}/matching` 으로 라우팅
            - status: `OPEN` → `MATCHED`
    - **사용 컴포넌트:**
        - `Header`
        - `BackButton`
        - `ParticipantBox`
        - `RoomDeleteModal`
        - `CategoryBox`
        - `RoomNameForm`
        - `MatchWaitingBox`
        - `MatchConnectedBox`
    - **데이터 로딩 시점:**
        - 방 생성(REST 201) 직후 소켓 연결 및 `PVP_JOIN(roomId)`
        - `PVP_STATUS_CHANGE(MATCHED)` 수신 시 `/matching`으로 라우팅
        - 뒤로가기/나가기 시 `PVP_LEAVE(roomId)` 후 방 삭제 REST 호출(호스트)
            - DELETE `/pvp/rooms/{roomId}` API 사용
    - 서버 상태
        - `OPEN` → `MATCHED`
        - 전이
            - `PVP_STATUS_CHANGE(MATCHED)` 수신 → `/matching`
            - 뒤로가기(호스트): `CANCELED` + `DELETE /rooms/{roomId}`
- **`/pvp/rooms/{roomId}/matching` : 매칭 진행 페이지**
    - **주요 기능:**
        - 매칭 입장 후 키워드 생성 대기
        - 키워드 생성 후 유저 생각 시간 제공
        - 대결 시작 전 카운트다운 제공
        - 음성 녹음 진행
    - **라우팅:**
        - 호스트: 매칭 연결 오류 발생 시 → `/pvp/rooms/{roomId}/waiting` 으로 라우팅
        - 게스트: 매칭 연결 오류 발생 시 → `/pvp/rooms` 로 라우팅
        - 분석 요청 후 → `/pvp/rooms/{roomId}/feedback` 으로 라우팅
    - **사용 컴포넌트:**
        - `Header`
        - `CategoryBox`
        - `ParticipantBox`
        - `RandomKeyword`
        - `RoomNameForm`
        - `MatchDisconnectedModal`
        - `KeywordLoadErrorModal`
        - `MicrophoneConsent`
        - `MicrophoneBox`
        - `CountdownBox`
        - `ConfirmButton`
    - **데이터 로딩 시점:**
        - 게스트 → 페이지 진입 시 status: `MATCHED`
        - 페이지 진입 시 `PVP_STATUS_CHANGE(THINKING/RECORDING/PROCESSING/FINISHED)`에 따라 UI 상태 전환
            - `MATCHED` → 키워드 생성
            - `THINKING` 상태(서버 시간을 기준으로 동기로 진행)
                - `THINKING` 시간 끝난 후 음성 녹음 시작
                    - status: `THINKING` → `RECORDING`
        - (게스트, 호스트 각각) 녹음 완료 후 음성 업로드 URL 발급을 위해 POST `/pvp/rooms/{room_id}/submissions` API 호출
            - `submissioin_id` 클라이언트 상태로 보관
        - 파일 업로드:
            - PUT `upload-url` ⇒ S3 (필수: `Content-Type` 헤더 설정)
        - 업로드 완료 후 분석 요청을 위해 POST `/pvp/rooms/{room_id}/submissions/{submission_id}/submit` API 사용
            - 호스트와 게스트 모두 제출 완료 시 status: `RECORDING` → `PROCESSING`
            - (호스트, 게스트 각각) 개인 음성 제출 완료 시 `/pvp/rooms/{roomId}/feedback` 페이지로 라우팅
        - 오류로 인한 매칭 연결 끊김 → 페이지 이탈 시 status: `CANCELD`, DELETE `/pvp/rooms/{roomId}` API 사용
    - 서버 상태
        - `MATCHED`: 키워드 준비/표시
        - `THINKING`: 타이머 표시(서버 endsAt 기반)
        - `RECORDING`: 녹음 UI + “상대 제출” 표시
        - `PROCESSING`: 제출 완료 → 피드백 페이지로 이동(개인 submit 완료 후)
        - 전이
            - `PVP_STATUS_CHANGE(THINKING)` → thinking… UI 표시
            - `PVP_STATUS_CHANGE(RECORDING)` → 녹음 진행 가능
            - 개인 submit 성공 → `/feedback`
                - 양쪽 다 submit 성공 시status `PVP_STATUS_CHANGE(PROCESSING)`
            - `PVP_STATUS_CHANGE(FINISHED)` → 피드백 불러와서 표시
            - 연결 끊김 → `MatchDisconnectedModal` → (호스트 `/waiting`, 게스트 `/rooms`)
    - Props
    
    ```tsx
    export interface PvpMatchingLocalState {
      micState: MicPermissionState;
      recordingState: RecordingState;
      myBlob?: Blob;
    
      submissionId?: string;
      opponentSubmitted: boolean;
    
      serverOffsetMs: number; // statusChange의 serverTimestamp로 계산
    }
    ```
    

- **`/pvp/rooms/{roomId}/feedback` : 매칭 피드백 페이지**
    - **주요 기능:**
        - 대결 결과 피드백 제공
    - **라우팅:**
        - `CloseButton` 클릭 시 → `/main` 으로 라우팅
    - **사용 컴포넌트:**
        - `Header`
        - `CategoryBox`
        - `ParticipantBox`
        - `RandomKeyword`
        - `WinnerProfileBox`
        - `FeedbackTab`
        - `CloseButton`
        - `FeedbackErrorModal`
    - **데이터 로딩 시점:**
        - 페이지 진입 시 GET `/pvp/rooms/{room_id}/result` (폴링 3초 간격)
        - server status: `PROCESSING` → 피드백 대기 UI 제공
        - 페이지 진입 후 server status: `PROCESSING` → `FINISHED` 일 때 피드백 제공
            - fallback: 결과를 조회하기 위해 GET `/pvp/rooms/{roomId}/result` API 사용
    - UI 상태
        - `loading`(polling) → `ready`(결과 표시) → `error`
        - 전이
            - `READY`면 결과 렌더
            - 닫기 → `/main`

- **`/mypage` : 마이 페이지**
    - **주요 기능:**
        - 프로필 대시보드 제공
        - 학습 기록 제공
        - 대결 기록 제공
        - 기록 목록 필터링 기능 제공
    - **라우팅:**
        - 카드 클릭 시 카드 상세 페이지로 라우팅 `/mypage/levelup/cards/{cardId}` / `/mypage/pvp/cards/{cardId}`
        - `LogoIcon` 클릭 시 → `/main` 으로 라우팅
    - **사용 컴포넌트:**
        - `Header`
        - `ProfileDashboard`
        - `LevelUpCardList`
        - `PvPCardList`
        - `LevelUpCard`
        - `PvPCard`
        - `FilteringBottomSheet`
    - **데이터 로딩 시점:**
        - 페이지 진입 시 학습 목록 조회를 위해 GET `/cards` API 사용
        - 페이지 진입 시 대결 결과 목록 조회를 위해 GET `/pvp/my-rooms` API 사용
        - 필터링 조건 입력 시 필터링 조건에 해당하는 학습 목록 조회를 위해  GET `/cards` API 사용
            - category_id, keyword_id 넣어서 요청 보내기
        - 필터링 조건 입력 시 필터링 조건에 해당하는 대결 목록 조회를 위해 GET `/pvp/my-rooms` API 사용
            - category_id, keyword_id 넣어서 요청 보내기

- **`/mypage/pvp/cards/{cardId}` : 마이 페이지 - PvP 결과 상세 페이지**
    - **주요 기능:**
        - 선택한 대결 카드에 대한 피드백 내용 제공
    - **라우팅:**
        - `CloseButton` 클릭 시 → `/mypage` 로 라우팅
    - **사용 컴포넌트:**
        - `Header`
        - `CategoryBox`
        - `ParticipantBox`
        - `RandomKeyword`
        - `WinnerProfileBox`
        - `FeedbackTab`
        - `CloseButton`
        - `FeedbackErrorModal`
    - **데이터 로딩 시점:**
        - 페이지 진입 시 결과를 조회하기 위해 GET `/pvp/rooms/{roomId}/result` API 사용

**주요 컴포넌트(Components):**

- **`PvPModeButton`: PvP 모드 진입 버튼**
    - 역할: ****`/main` 페이지로부터 PvP 모드로 라우팅
- **`RecentPvPCardList`: 최근 대결 기록 리스트**
    - 역할: ****`/main` 페이지에서 최근 학습 기록(최대 3개) `/pvp` 페이지에서 최근 대결 기록(최소 4개) 표시
    - 부품 컴포넌트: ****`PvPCard`
    - 데이터 로딩 시점:
        - 페이지 진입 시 최근 대결 기록 가져오기 위해 GET `/pvp/my-rooms` API 사용
            - cursor 1로 보내기
            - size 3으로 보내기
- **`JoinMatchButton`:**
    - 역할: `/pvp` 페이지에서 매칭 입장하기 선택 버튼
- **`CreateMatchButton`:**
    - 역할: ****`/pvp` 페이지에서 매칭 만들기 선택 버튼
- **`CategoryList`: 카테고리 리스트**
    - 역할: PvP 모드 방 만들기 시 선택 가능한 카테고리 표시
    - 데이터 로딩 시점:
        - 페이지 진입 시 카테고리 목록 조회를 위해 GET `/categories` API 사용
- **`RoomNameForm`: 방 이름 설정 폼**
    - 역할: PvP 모드 방 만들기 시 카테고리 선택 후 방 이름 입력 form
- **`RoomCreateFailToastMessage`:**
    - 역할: 방 만들기 실패 시 나타나는 토스트 메시지
- **`CreateRoomButton`: 방 만들기 버튼**
    - 역할: 카테고리, 방 이름 입력 후 방 만들기 버튼
    - 데이터 로딩 시점:
        - 방 이름 입력 완료 시에만 클릭 가능
- **`Room`: 대결 방**
    - 역할: 방 1개를 표시하는 컴포넌트
    - 데이터 로딩 시점:
        - 방 클릭 시 POST `/pvp/rooms/{roomId}/join` API 사용
- **`RoomList`: 대결 방 목록**
    - 역할: 방 목록을 나타내는 컴포넌트
    - 디자인 시안:
        - `Room`  컴포넌트의 리스트 형태
    - 부품 컴포넌트: `Room`
- **`FilteringBottomSheet`: 필터링 설정 바텀 시트**
    - 역할: ****마이 페이지에서 대결 기록 필터링 조건 설정 바텀 시트
- **`BackButton`: 뒤로 가기 버튼**
    - 역할: 뒤로 가기
    - 라우팅:
        - `/pvp` 에서 클릭 시 → `/main` 으로 라우팅
        - `/pvp/rooms` 에서 클릭 시 → `/pvp` 로 라우팅
        - `/pvp/create` 에서 클릭 시 → `RoomDeleteModal` 오픈
            - 네 클릭 시 -> `/pvp`로 라우팅
- **`ParticipantBox`: 매칭 참가자 프로필**
    - 역할: `/pvp/rooms/{roomId}/matching` 및 `/mypage/pvp/cards/{cardId}` 페이지에서 참가자들의 프로필을 표시하는 컴포넌트
    - Props
    
    ```tsx
    export interface Participant {
      userId: number;
      nickname: string;
      profileImageUrl?: string | null;
      role: "HOST" | "GUEST";
      isMe?: boolean;
    }
    
    export interface ParticipantBoxProps {
      participants: Participant[];
      status: PvpRoomStatus;
    }
    ```
    
- **`CategoryBox`: 선택한 카테고리**
    - 역할: 선택한 카테고리 표시
- **`RoomDeleteModal`: 방 삭제 모달**
    - 역할: 매칭 대기 중 호스트가 뒤로 가기를 클릭했을 때 나타나는 모달
    - 데이터 로딩 시점:
        - 네 클릭 시 → DELETE `/pvp/rooms/{roomId}` API 호출
- **`MatchWaitingBox`: 매칭 대기 상태 표시**
    - 역할: `/pvp/rooms/{roomId}/waiting` 페이지에서 상대 연결 대기 중을 나타내는 컴포넌트
- **`MatchConnectedBox`:**
    - 역할: ****`/pvp/rooms/{roomId}/waiting` 페이지에서 상대 연결 성공을 나타내는 컴포넌트
- **`RandomKeyword`:**
    - 역할: `/pvp/rooms/{roomId}/matching` 페이지에서 생성될 랜덤 키워드를 나타내는 컴포넌트
    - Props
        
        ```tsx
        export interface RandomKeywordProps {
          keywordText?: string; // 없으면 로딩/대기 UI
          isLoading?: boolean;
          onRetry?: () => void; // 키워드 실패시
        }
        ```
        
- **`MatchDisconnectedModal`:**
    - 역할: `/pvp/rooms/{roomId}/matching` 페이지에서 예기치 못한 오류로 연결이 끊길 때 나타나는 모달
    - 라우팅:
        - 모달 닫을 시 호스트 → `/pvp/rooms/{roomId}/waiting` 페이지로 라우팅
        - 모달 닫을 시 게스트 → `/pvp/rooms` 페이지로 라우팅
    - Props
    
    ```tsx
    export interface MatchDisconnectedModalProps {
      open: boolean;
      role: "HOST" | "GUEST";
      onExit: () => void; // host: waiting, guest: rooms
      onRetry?: () => void; // 재연결 시도 UI가 있으면
    }
    ```
    
- **`KeywordLoadErrorModal`:**
    - 역할: ****`/pvp/rooms/{roomId}/matching` 페이지에서 랜덤 키워드 생성 과정에서 오류 발생 시 나타나는 모달
    - 데이터 로딩 시점:
        - 키워드 생성 API 재호출
- **`MicrophoneConsent`:** **마이크 권한 확인 모달**
    - 역할: ****마이크 권한 허용 여부 확인
    - Props
    
    ```tsx
    export type MicPermissionState = "unknown" | "granted" | "denied" | "blocked";
    
    export interface MicrophoneConsentProps {
      state: MicPermissionState;
      onRequestPermission: () => void;
      onClose?: () => void;
    }
    ```
    
- **`MicrophoneBox`: 음성 녹음 컴포넌트**
    - 역할: 음성 녹음
    - Props
    
    ```tsx
    export type RecordingState = "idle" | "recording" | "recorded" | "uploading";
    
    export interface MicrophoneBoxProps {
      maxSeconds: number;
      disabled?: boolean; // 서버 상태가 RECORDING이 아닐 때 등
      onRecorded: (blob: Blob) => void;
      onError?: (err: Error) => void;
    }
    ```
    
- **`CountdownBox`: 매칭 카운트다운 컴포넌트**
    - 역할: `/pvp/rooms/{roomId}/matching` 페이지에서 매칭 연결 후 대결 시작 전 나타나는 카운트다운 표시 컴포넌트
    - Props
    
    ```tsx
    export interface CountdownBoxProps {
      endsAt: string;            // ISO (서버 기준)
      serverOffsetMs: number;    // server - local
      label: "THINKING" | "RECORDING";
    }
    ```
    
- **`ConfirmButton`: 녹음 완료 버튼**
    - 역할: ****`/pvp/rooms/{roomId}/matching` 페이지에서 녹음 완료 및 제출을 위한 버튼
    - 데이터 로딩 시점:
        - 클릭 시 음성 분석을 위해 POST `/pvp/rooms/{roomId}/submissions` API 호출
    - Props
    
    ```tsx
    export interface ConfirmButtonProps {
      disabled?: boolean;
      isLoading?: boolean;
      onClick: () => void;
      label?: string; // "제출하기" 등
    }
    ```
    
- **`PvPCard`: 대결 기록 카드**
    - 역할: ****메인 페이지 및 마이 페이지에서 대결 기록 표시
    - 부품 컴포넌트: ****`CardDeleteButton`
    - 라우팅:
        - 클릭 시 → `/mypage/pvp/cards/{cardId}` 로 라우팅
- **`CardDeleteButton`: 카드 삭제 버튼**
    - 역할: ****대결 ****기록 카드 삭제 버튼
    - 디자인 시안: ****대결 기록 카드 왼쪽으로 슬라이드 시, 카드 삭제 버튼 표시
    - 데이터 로딩 시점:
        - 클릭 시 → PATCH `/pvp/my-rooms/{history_id}` API 사용
- **`PvPCardList`: PvP 대결 기록 목록**
    - 역할: PvP 카드 목록을 나타내는 컴포넌트
    - 디자인 시안: PvP 카드들의 리스트 형태
    - 부품 컴포넌트: `PvPCard`
- **`WinnerProfileBox`: 대결 승자 프로필**
    - 역할: `/pvp/rooms/{roomId}/feedback` 페이지 및 `/mypage/pvp/cards/{cardId}` 페이지에서 승자 프로필을 나타내는 컴포넌트
- **`FeedbackTab`:** **피드백 항목별 탭**
    - 역할: ****카드 상세 페이지 및 피드백 페이지에서 피드백 항목별 탭 제공
    - Props
    
    ```tsx
    export interface FeedbackTabItem {
      key: string;      // "summary" | "detail" ...
      title: string;
    }
    
    export interface FeedbackTabProps {
      tabs: FeedbackTabItem[];
      activeKey: string;
      onChange: (key: string) => void;
    }
    ```
    
- **`FeedbackErrorModal`:** **분석 에러 모달**
    - 역할: ****피드백 분석 중 에러 발생 시 표시하는 모달
    - 데이터 로딩 시점:
        - 피드백 가져오기 API 재사용
- **`CloseButton`: 대결 결과 창 닫기 버튼**
    - 역할: `/mypage/pvp/cards/{cardId}` 창 닫기 버튼
    - 라우팅:
        - 클릭 시 `/mypage` 로 라우팅

### 서버 상태

- Room Status (PvP 룸 상태 머신)
    
    ```tsx
    export type PvpRoomStatus =
      | "OPEN"        // 호스트 생성, 게스트 대기
      | "MATCHED"     // 2명 매칭 성립
      | "THINKING"    // 생각 시간(동시)
      | "RECORDING"   // 녹음 시간(동시)
      | "PROCESSING"  // 양쪽 제출 완료 후 결과 생성
      | "FINISHED";   // 결과 확정
    ```
    
    - 전이
        - `OPEN → MATCHED → THINKING → RECORDING → PROCESSING → FINISHED`
- Submission Status
    
    ```tsx
    export type PvpSubmissionStatus =
      | "DRAFT"        // presigned 발급 전/녹음 중
      | "UPLOADING"    // S3 PUT 업로드 중
      | "UPLOADED"     // 업로드 성공(아직 submit 전)
      | "SUBMITTED"    // submit API 성공(서버 접수 완료)
      | "FAILED";      // 업로드/submit 실패
    ```
    

- Result Status
    
    ```tsx
    export type PvpResultStatus = "PENDING" | "READY" | "FAILED";
    ```
    
- Query Keys

```tsx
exportconst qk = {
me: ["users","me"]asconst,
pvp: {
myRooms:(params: { cursor?:string |null; size:number }) =>
      ["pvp","my-rooms", params]asconst,
rooms:(params: { categoryId?:number; cursor?:string |null; size:number }) =>
      ["pvp","rooms", params]asconst,
result:(roomId:string) => ["pvp","room", roomId,"result"]asconst,
  },
};
```

- Queries
    - 방 목록: `GET /pvp/rooms?...` → cursor/nextCursor 방식
    - 내 대결 기록: `GET /pvp/my-rooms`
    - 결과: `GET /pvp/rooms/{roomId}/result` (**polling 3s**, `enabled: status === "PROCESSING"` or feedback page에서만)
- Mutations
    - create room: `POST /pvp/rooms`
    - join room: `POST /pvp/rooms/{roomId}/join`
    - submit flow:
        1. `POST /pvp/rooms/{roomId}/submissions` (uploadUrl + submissionId 받기)
        2. `PUT uploadUrl` (S3)
        3. `POST /pvp/rooms/{roomId}/submissions/{submissionId}/submit`
- Invalidate 규칙
    - `PVP_STATUS_CHANGE(FINISHED)` 수신 시
        - `invalidateQueries(qk.pvp.myRooms(...))` (파라미터 여러 개면 broad로 `["pvp","my-rooms"]`)
        - `invalidateQueries(qk.me)`
    - 결과 submit 성공 직후
        - `prefetchQuery(qk.pvp.result(roomId))` 또는 feedback 페이지에서 polling 시작

# **이외 고려사항들 (Other Considerations) (Optional)**

## 1) 소켓 연결/상태 동기화 정책

- PvP는 **“명령은 REST, 상태 동기화는 WebSocket”** 원칙을 따른다.
- 클라이언트는 로컬 타이머/로컬 상태를 신뢰하지 않고, 서버가 푸시하는 룸 상태(`PVP_STATUS_CHANGE`)를 단일 진실로 사용한다.
- 재연결/네트워크 지연 상황에서도 **서버 상태 재동기화로 UI 불일치를 최소화**한다.

### 연결 정보 및 인증

- Endpoint: `wss://api.mine.com/ws/v1?token={access_token}`
- 브라우저 환경에서 핸드셰이크 헤더 제어가 어려우므로 **Query Parameter 기반 인증**을 사용한다.
- 보안:
    - 반드시 `wss://`(TLS) 사용
    - 토큰 만료 시 서버가 연결을 종료할 수 있으며, 클라이언트는 **새 토큰으로 재연결**한다.
    - (운영) 프록시/로드밸런서에서 Query String 로깅 정책을 점검한다.

### 프론트 책임 범위

- 소켓 연결은 페이지가 직접 관리하지 않고, **Socket Service(싱글톤) + Hook** 형태로 추상화한다.
- 페이지 컴포넌트는 아래만 수행한다.
    - 방 입장 REST 성공 후 `PVP_JOIN(roomId)` 전송
    - 페이지 이탈 시 `PVP_LEAVE(roomId)` 전송(또는 연결 종료로 자동 해제)
- 메시지 수신에 따른 상태 반영은 `pvpRoomStore`(Zustand)에 모아 관리한다.

### 이벤트 목록 및 처리 규칙

- Server → Client
    - `PVP_STATUS_CHANGE`: 룸의 현재 상태/키워드/타이머/결과 등 동기화
    - `PVP_OPPONENT_SUBMITTED`: 상대 제출 완료 UI 표시
    - `NOTIFICATION`: 앱 내 실시간 알림
    - `ERROR`: 에러 처리(UNAUTHORIZED 등)
    - `PING`: 연결 유지 확인 → 클라이언트는 `PONG` 즉시 전송
- Client → Server
    - `PVP_JOIN`: 특정 방 구독(입장)
    - `PVP_LEAVE`: 방 구독 해제(퇴장)
    - `PONG`: ping 응답

### 재연결 및 상태 복구(Exponential Backoff)

- 소켓 close 발생 시 백오프 방식으로 재연결한다.
    - 1s → 2s → 4s … 최대 30s
- 재연결 성공 시 복구 절차:
    1. 진행 중인 roomId가 있으면 `PVP_JOIN(roomId)` 재전송
    2. 서버가 최신 상태를 `PVP_STATUS_CHANGE`로 재전송
    3. 타이머는 `started_at/ends_at`로 재계산하여 즉시 동기화
- `ERROR.UNAUTHORIZED` 수신 또는 인증 실패 close 시:
    - REST로 토큰 갱신 → 새 토큰으로 소켓 재연결

- PvP는 소켓 기반으로 룸 상태를 동기화하며, 클라이언트는 다음 상태 머신을 따른다.
    - `OPEN → MATCHED → THINKING → RECORDING → PROCESSING → FINISHED`
- 소켓 연결이 끊기면 즉시 사용자에게 안내하고, 재연결 시 룸의 “현재 상태”를 서버에서 다시 동기화하여 UI 불일치를 방지한다.
- 상대 이탈/강제 종료 시 룸 상태를 “종료”로 전환하고, 승패/무승부/기권 처리는 서버 기준을 따른다(정책은 Open Questions에서 확정).

### 공정성(동시 시작/동시 종료) 규칙

- 동시 진행을 보장하기 위해 “클라이언트 로컬 타이머”만 신뢰하지 않고, **서버 이벤트를 기준으로 시작/종료를 동기화**한다.
- 카운트다운은 서버 기준 시작 시각을 전달받아 렌더링하고, `RECORDING_START` 이벤트 수신 시에만 실제 녹음을 시작한다.
- THINKING(30초), RECORDING(2분)은 **서버가 전달하는 종료 시각**(`thinking_ends_at`, `recording_ends_at`)을 기준으로 남은 시간을 계산한다.
- 클라이언트는 메시지의 `timestamp`를 이용해 서버-클라이언트 시간 오프셋을 추정하고, 다음처럼 계산한다.
    - `serverOffsetMs = serverTimestampMs - localNowMs`
    - `remainingMs = endsAtMs - (Date.now() + serverOffsetMs)`
- 타이머 “종료 판정”은 서버 상태 전이를 기준으로 한다.
    - 예: THINKING 종료 시 서버가 `PVP_STATUS_CHANGE(RECORDING)`를 보내면 그때 녹음을 시작한다.

## 2) 음성 권한 UX 정책

- 마이크 권한은 “녹음 시작” 시점에 요청하며, 거부/차단 시 대체 UX를 제공한다.
    - 거부: 재요청 버튼
    - 차단: 브라우저 설정 안내 문구

## 3) 업로드/제출 안정성(표준 플로우)

- 음성 제출은 presigned URL 업로드 방식으로 표준화한다.
    1. upload-url 발급
    2. PUT 업로드(`Content-Type` 헤더 포함)
    3. `/pvp/rooms/{roomId}/submissions`에 제출(업로드 결과 key 포함)
- 업로드/제출 실패 시 사용자에게 상태를 보여주고 재시도를 제공한다.
    - URL 만료/403이면 “URL 재발급부터” 수행한다.

## 4) 결과 조회/대기 UX

- 결과는 `GET /pvp/rooms/{roomId}/result`로 조회한다.
- 실패 시 `FeedbackErrorModal`에서 재시도(다시 조회)와 나가기 버튼을 제공한다.

## 5) 캐시/상태 갱신 규칙(TanStack Query)

- `PVP_STATUS_CHANGE(FINISHED)` 수신 시:
    - `['pvp','history','recent']`, `['pvp','my-rooms']`, `['users','me']` 등 PvP 기록/대시보드 관련 Query invalidate
    - 결과 페이지 진입 직전에 `['pvp','room', roomId, 'result']` prefetch 가능

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

## 1) 소켓 이벤트/상태 동기화 스펙 확정

- 재연결 시 클라이언트가 어떤 API/이벤트로 “현재 룸 상태”를 복원하나요?
- `GET /result`는 즉시 결과를 주나요? 아니면 `PENDING` 상태를 주나요?

## 2) 키워드 생성 방식

- 랜덤 키워드 생성에서 양쪽에 동일 키워드 보장 방식은?
- 키워드 생성 실패 시 재시도는 클라이언트가 하나요, 서버가 자동 재시도 하나요?
- PvP 기록 카드 삭제 버튼이 있는데, 실제 삭제 endpoint가 무엇인가요?
    - `DELETE /pvp/history/{id}` 또는 `DELETE /pvp/cards/{cardId}` 등 정확한 경로 확정 필요

# **용어 정의 (Glossary) (Optional)**

- **Room(룸)**: PvP 대결이 진행되는 단위(호스트/게스트가 참여).
- **Host / Guest**: 방을 생성한 사용자 / 참여한 사용자.
- **Match(매칭)**: 두 사용자가 룸에 연결되어 대결을 시작할 수 있는 상태.
- **Socket Event(소켓 이벤트)**: 룸 상태를 동기화하기 위해 서버↔클라이언트가 주고받는 실시간 메시지.
- **Countdown(카운트다운)**: 대결 시작 전 동시 시작을 위해 제공되는 대기 시간.
- **Submission(제출)**: 업로드된 음성(audio)을 서버에 “대결 제출물”로 등록하는 단계.
- **Result(결과)**: 승패/점수/판정 근거 등 대결의 최종 산출물.
- **Presigned URL**: 스토리지에 직접 업로드할 수 있도록 서버가 발급하는 임시 업로드 URL.