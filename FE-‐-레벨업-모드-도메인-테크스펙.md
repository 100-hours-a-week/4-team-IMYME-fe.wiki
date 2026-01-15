[Notion](https://www.notion.so/FE-2e31734cf3f180cf92e8ff0a1d8e0c45?source=copy_link)

# **배경 (Background)**

## **프로젝트 목표 (Objective)**

1. **학습 플로우 표준화**
    - 사용자가 `카테고리 선택 → 키워드 선택 → 음성 녹음 → 제출 → AI 피드백 확인` 흐름을 최소 단계로 완료할 수 있도록 한다.
    - 학습 도중 이탈 포인트(권한, 업로드, 로딩)를 줄이고, 각 단계 상태(진행/완료/실패)를 명확히 표현한다.
2. **음성 기반 제출 경험 품질 확보**
    - 마이크 권한 확인 및 안내(거부/차단 포함)를 제공하고, 녹음/중지/재녹음 등 기본 조작을 안정적으로 지원한다.
    - 제출 시 업로드 진행 상태를 사용자에게 명확히 보여주고, 실패 시 재시도 가능하도록 한다.
3. **AI 피드백을 “대기 가능한 UX”로 제공**
    - 제출 후 AI 응답을 기다리는 동안 로딩 상태를 일관되게 제공하고(스피너/스켈레톤/대기 화면), 응답 완료 시 피드백을 명확한 구조로 노출한다.
    - 응답 지연/실패 시 사용자에게 안내하고, 재요청 또는 이전 단계로 돌아가는 경로를 제공한다.
4. **상태/데이터 일관성**
    - 레벨업 모드에서 생성되는 학습 기록(선택한 카테고리/키워드, 제출 시점, 결과 피드백 등)이 화면 전환 및 재방문에서도 일관되게 유지되도록 한다.
    - 제출 성공 후 관련 화면(학습 카드 목록, 마이페이지/대시보드)에 즉시 반영되도록 캐시/상태 갱신 규칙을 명시한다.
5. **확장 가능한 구조 마련**
    - 향후 키워드 추천, 피드백 포맷 확장(요약/퀴즈/추가 질문), 음성 품질 개선 등 기능 확장을 고려할 수 있도록 도메인 경계와 컴포넌트 책임을 분리한다.

# **목표가 아닌 것 (Non-goals) (Optional)**

- **실시간 대화형 튜터/양방향 음성 대화**
    - AI와 실시간으로 대화하며 끊김 없이 질문·답변을 주고받는 음성 챗(콜 형태)은 이번 범위에 포함하지 않는다.
    - 레벨업 모드는 “녹음 제출 → 비동기 피드백” 흐름에 집중한다.
- **고급 음성 편집 기능**
    - 구간 자르기, 잡음 제거, 볼륨 보정, 음성 합치기 등 편집 기능은 제공하지 않는다.
    - 재녹음(다시 녹음) 수준의 단순 조작만 지원한다.
- **오프라인 모드 및 로컬 임시 저장 고도화**
    - 네트워크가 없는 상태에서 녹음/제출을 완전 지원하거나, 장시간 로컬 큐에 저장 후 자동 업로드하는 기능은 범위에서 제외한다.
    - 실패 시 재시도는 지원하되, 장기 보관/동기화는 포함하지 않는다.
- **다국어 STT/번역 및 다국어 피드백**
    - 한국어 외 언어 인식(STT), 번역, 다국어 피드백 제공은 이번 범위에 포함하지 않는다.

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

### 주요 페이지/컴포넌트 구조

**페이지(Pages):**

- **`/main` : 메인 페이지**
    - 주요 기능:
        - 프로필 대시보드 제공
        - 각 모드로 라우팅
        - 레벨업 모드 최근 학습 기록 리스트 제공
        - PvP 모드 최근 대결 기록 리스트 제공
        - 챌린지 모드 어제의 랭킹 리스트 제공
    - 라우팅:
        - 프로필 대시보드 클릭  → `/mypage`로 라우팅
        - 레벨업 모드 클릭 → `/levelup/start` 로 라우팅
        - PvP 모드 클릭 → `/pvp` 로 라우팅
        - 챌린지 모드 클릭 → `/challenge` 로 라우팅
        - 어제의 랭킹 클릭 → `/challenge/ranking` 으로 라우팅
        - 최근 학습 기록 더보기 클릭 → `/mypage`로 라우팅
        - 최근 대결 기록 더보기 클릭 → `/mypage`로 라우팅
    - 사용 컴포넌트:
        - `Header`
        - `ProfileDashboard`
        - `LevelUpModeButton`
        - `PvPModeButton`
        - `ChallengeModeButton`
        - `RankingPreview`
        - `RecentLevelUpCardList`
        - `RecentPvPCardList`
        - `ShowMoreButton`
    - 데이터 로딩 시점:
        - 페이지 진입 시, 프로필 대시보드 가져오기 위해 GET `/users/me` API 사용
        - 페이지 진입 시 최근 학습 기록 가져오기 위해 GET `/cards` API 사용
            - cursor → `nextCursor`
            - size 3으로 보내기
        - 페이지 진입 시 최근 대결 기록 가져오기 위해 GET `/pvp/my-rooms` API 사용
            - cursor → `nextCursor`
            - size 3으로 보내기
        - 페이지 진입 시, 어제의 랭킹 결과를 가져오기 위해 GET `/challenges` API 사용
            - offset 1로 보내기

- **`/levelup/start` : 레벨업 모드 - 카테고리/키워드 선택 페이지**
    - 주요 기능:
        - 카테고리 선택
        - 키워드 선택
    - 라우팅:
        - 카드 이름 설정 후 확인 버튼 클릭 시 → `/levelup/study?categoryId=...&keywordId=...` 로 라우팅
        - `LogoIcon` 클릭 시 → `/main` 으로 라우팅
    - 사용 컴포넌트:
        - `Header`
        - `CategoryList`
        - `KeywordList`
        - `ProgressBar`
        - `CardNameModal`
        - `BackButton`
        - `ConfirmButton`
    - 데이터 로딩 시점:
        - 페이지 진입 시 카테고리 목록 조회를 위해 GET `/categories` API 사용
        - 카테고리 선택 후 키워드 목록 조회를 위해 GET `/categories/{category_id}/keywords` API 사용
        - 키워드 선택 후 카드 생성을 위해 `CardNameModal` 오픈, 카드 이름 설정 후 `ConfirmButton` 클릭 시 → POST `/cards` API 사용 및 라우팅
    - 클라이언트 상태:
        - 선택된 `categoryId`, `keywordId`는 URL state 또는 클라이언트 state로 유지한다.
        - 생성된 `cardId`, `attemptId`를 클라이언트 state에 보관
        - `cardName` 설정하여 클라이언트 state에 보관
    - UI 상태
    
    ```tsx
    type StartStep = "SELECT_CATEGORY" | "SELECT_KEYWORD" | "SET_CARD_NAME";
    
    interface LevelupStartUIState {
      step: StartStep;
      selectedCategoryId?: ID;
      selectedKeywordId?: ID;
      cardNameDraft: string;
      isCardNameModalOpen: boolean;
    }
    ```
    
    - 전이
        - `SELECT_CATEGORY` → 카테고리 선택 → `SELECT_KEYWORD`
        - `SELECT_KEYWORD` → 키워드 선택 → `SET_CARD_NAME`(모달 open)
        - 카드명 확정 → `POST /cards` 성공 → `/levelup/study?categoryId=...&keywordId=...` 이동(+ cardId는 라우팅 state로 넘긴다)
- **`/levelup/study?categoryId=...&keywordId=...`: 레벨업 모드 - 음성 녹음 페이지**
    - 주요 기능:
        - 음성 녹음
        - 음성 제출
    - 라우팅:
        - 음성 업로드 완료 및 제출 후 `/levelup/[cardId]/[attemptId]/feedback` 으로 라우팅
    - 사용 컴포넌트:
        - `Header`
        - `MicrophoneConsent`
        - `MicrophoneBox`
        - `ProgressBar`
        - `CategoryBox`
        - `KeywordBox`
        - `BackButton`
        - `ConfirmButton`
        - `RecordCancelModal`
        - `RecordErrorModal`
    - 데이터 로딩 시점:
        - 페이지 진입 시 URL query에서 `categoryId`, `keywordId`를 읽어 화면에 표시
        - 녹음 시작 시점:
            - 마이크 권한 확인/요청
            - 녹음 시작
        - 음성 녹음 완료 후 음성 업로드 URL 발급을 위해  POST `/learning/presigned-url` API 사용
        - 학습 시도 생성을 위해 POST `/cards/{cardId}/attempts` API 호출
            - 생성된 `attemptId`를 클라이언트 state에 보관
            - 업로드 대기 중 - 서버 status: `PENDING`
        - 파일 업로드:
            - PUT `upload-url` ⇒ S3 (필수: `Content-Type` 헤더 설정)
        - 음성 업로드 성공 시 처리를 위해 PUT `/cards/{card_id}/attempts/{attempt_id}/upload-complete` API 사용
            - 성공 시 → 서버 status: `UPLOADED`
        - 음성 업로드 실패 시 사용자에게 재제출 안내
            - 발급했던 presigned-url(expires_in: 300s) S3 재업로드 하기
            - presigned-url 만료 시 → DELETE `/cards/{card_id}/attempts/{attempt_id}` API 사용 후, `/main` 으로 라우팅

- **`/levelup/[cardId]/[attemptId]/feedback`: 레벨업 모드 - 피드백 페이지**
    - 주요 기능:
        - 제출한 음성에 대한 피드백 내용 제공
        - 첫 학습 시 카드 이름 설정 모달 오픈
    - 라우팅:
        - 학습 종료 클릭 시 → `/main` 으로 라우팅
        - 이어서 학습하기 클릭 시 → `/levelup/[card-id]/restudy` 로 라우팅
        - `BackButton` 클릭 시 → `/main` 으로 라우팅
        - `LogoIcon` 클릭 시 → `/main` 으로 라우팅
    - 사용 컴포넌트:
        - `Header`
        - `ProgressBar`
        - `CategoryBox`
        - `KeywordBox`
        - `BackButton`
        - `FeedbackCard`
        - `RestudyButton`
        - `CloseButton`
        - `CardNameModal`
        - `StudyCancelModal`
        - `FeedbackCancelModal`
        - `FeedbackErrorModal`
        - `FeedbackTab`
    - 데이터 로딩 시점:
        - 페이지 진입 시 분석 상태 조회를 위해 GET `/cards/{cardId}/attempts/{attempt_id}` API 사용**(폴링 - 3초 간격)**
        - 서버 상태:
            - 분석 대기 중 - `UPLOADED`
            - 분석 처리 중 - `PROCESSING`
            - 완료 - `COMPLETED`
            - 실패 - `FAILED`
            - 만료 - `EXPIRED`(presigned-url 만료)
    - UI 상태
        
        ```tsx
        type FeedbackViewState = "POLLING" | "READY" | "ERROR";
        
        interface LevelupFeedbackUIState {
          view: FeedbackViewState;
          status?: AttemptStatus; // 서버 상태
        
          activeTabKey: string;
        
          modals: {
            feedbackCancelOpen: boolean;
            feedbackErrorOpen: boolean;
            studyCancelOpen: boolean;
          };
        }
        ```
        
        - 전이
            - 진입 → `POLLING` (status가 COMPLETED면) → `READY` (feedback 조회 후 렌더)
            - status `FAILED/EXPIRED` → `ERROR` + 재시도/나가기

- **`/levelup/[cardId]/restudy` : 레벨업 모드 - 이어서 학습하기 페이지**
    - 주요 기능:
        - 이전 학습을 이어서 학습하기
    - 라우팅:
        - 음성 제출 후 `/levelup/[cardId]/[attemptId]/feedback` 으로 라우팅
    - 사용 컴포넌트:
        - `Header`
        - `MicrophoneConsent`
        - `MicrophoneBox`
        - `ProgressBar`
        - `CategoryBox`
        - `KeywordBox`
        - `BackButton`
        - `ConfirmButton`
        - `StudyCancelModal`
    - 데이터 로딩 시점:
        - 음성 제출 시 음성 업로드 URL 발급을 위해 POST `/learning/presigned-url` API 사용
        - 학습 시도 생성을 위해 POST `/cards/{cardId}/attempts` API 호출
            - 생성된 `attemptId`를 클라이언트 state에 보관
        - 파일 업로드:
            - PUT `upload-url` ⇒ S3 (필수: `Content-Type` 헤더 설정)
        - 음성 업로드 성공 시 처리를 위해 PUT `/cards/{card_id}/attempts/{attempt_id}/upload-complete` API 사용
        - 음성 업로드 실패 시 사용자에게 재제출 안내
            - POST `/cards/{cardId}/attempts` API 호출부터 재시도 또는 동일 `attempt_id`로 재업로드
        - 음성 업로드 및 제출 후 분석 상태 조회를 위해 GET `/cards/{cardId}/attempts/{attempt_id}` API 사용**(폴링)**
    - 상태/전이
        - `/levelup/study`와 동일 상태/전이지만 category/keyword는 고정, `POST /cards/{cardId}/attempts`로 attempt만 새로 생성.

- **`/mypage`: 마이 페이지**
    - 주요 기능:
        - 프로필 대시보드 제공
        - 학습 기록 제공
        - 대결 기록 제공
        - 기록 목록 필터링 기능 제공
    - 라우팅:
        - 카드 클릭 시 카드 상세 페이지로 라우팅 `/mypage/levelup/cards/{cardId}` / `/mypage/pvp/cards/{cardId}`
        - `LogoIcon` 클릭 시 → `/main` 으로 라우팅
    - 사용 컴포넌트:
        - `Header`
        - `ProfileDashboard`
        - `LevelUpCardList`
        - `PvPCardList`
        - `LevelUpCard`
        - `PvPCard`
        - `FilteringBottomSheet`
    - 데이터 로딩 시점:
        - 페이지 진입 시 학습 목록 조회를 위해 GET `/cards` API 사용
        - 페이지 진입 시 대결 결과 목록 조회를 위해 GET `/pvp/my-rooms` API 사용
        - 필터링 조건 입력 시 필터링 조건에 해당하는 학습 목록 조회를 위해  GET `/cards` API 사용
            - category_id, keyword_id 넣어서 요청 보내기
        - 필터링 조건 입력 시 필터링 조건에 해당하는 대결 목록 조회를 위해 GET `/pvp/my-rooms` API 사용
            - category_id, keyword_id 넣어서 요청 보내기

- **`/mypage/levelup/cards/[cardId]` : 마이 페이지 - 카드 상세 페이지**
    - 주요 기능:
        - 선택한 학습 카드에 대한 상세 피드백 내용 제공
        - 이어서 학습하기 기능 제공
    - 라우팅:
        - 이어서 학습하기 클릭 시 → `/mypage/[cardId]/restudy` 로 라우팅
    - 사용 컴포넌트:
        - `Header`
        - `LevelUpCard`
        - `RestudyButton`
        - `PrevButton`
        - `NextButton`
        - `BackButton`
        - `FeedbackTab`
        - `CardNameEditModal`
    - 데이터 로딩 시점:
        - 페이지 진입 시 피드백 조회를 위해 GET `/cards/{cardId}` API 사용

- **`/mypage/levelup/cards/[cardId]/restudy`: 이어서 학습하기 페이지**
    - 주요 기능:
        - 선택한 학습 카드에 대하여 이어서 학습하기 진행
    - 라우팅:
        - 음성 업로드 및 제출 후  `/mypage/[cardId]/feedback` 으로 라우팅
    - 사용 컴포넌트:
        - `Header`
        - `MicrophoneConsent`
        - `MicrophoneBox`
        - `ProgressBar`
        - `CategoryBox`
        - `KeywordBox`
        - `BackButton`
        - `ConfirmButton`
        - `RecordCancelModal`
        - `StudyCancelModal`
        - `RecordErrorModal`
    - 데이터 로딩 시점:
        - 음성 제출 시 음성 업로드 URL 발급을 위해 POST `/learning/presigned-url` API 사용
        - 학습 시도 생성을 위해 POST `/cards/{cardId}/attempts` API 호출
            - 생성된 `attemptId`를 클라이언트 state에 보관
        - 파일 업로드:
            - PUT `upload-url` ⇒ S3 (필수: `Content-Type` 헤더 설정)
        - 음성 업로드 성공 시 처리를 위해 PUT `/cards/{card_id}/attempts/{attempt_id}/upload-complete` API 사용
        - 음성 업로드 실패 시 사용자에게 재제출 안내
            - POST `/cards/{cardId}/attempts` API 호출부터 재시도 또는 동일 `attempt_id`로 재업로드()

- **`/mypage/[card-id]/[attemptId]/feedback` : 이어서 학습하기 피드백 페이지**
    - 주요 기능:
        - 제출한 음성에 대한 피드백 내용 제공
    - 라우팅:
        - 학습 종료 클릭 시 → `/main` 으로 라우팅
        - 이어서 학습하기 클릭 시 → `/mypage/[cardId]/[attemptId]/restudy` 로 라우팅
        - `BackButton` 클릭 시 → `/main` 으로 라우팅
        - `LogoIcon` 클릭 시 → `/main` 으로 라우팅
    - 사용 컴포넌트:
        - `Header`
        - `CategoryBox`
        - `KeywordBox`
        - `BackButton`
        - `FeedbackCard`
        - `RestudyButton`
        - `CloseButton`
        - `StudyCancelModal`
        - `FeedbackCancelModal`
        - `FeedbackTab`
        - `FeedbackErrorModal`
    - 데이터 로딩 시점:
        - 페이지 진입 시 분석 상태 조회를 위해 GET `/cards/{cardId}/attempts/{attempt_id}` API 사용**(폴링)**

**주요 컴포넌트(Components):**

- **`LevelUpModeButton` : 레벨업 모드 진입 버튼**
    - 역할: 메인 페이지로부터 레벨업 모드로 라우팅
- **`RecentLevelUpCardList`: 최근 학습 기록 리스트**
    - 역할: 메인 페이지에서 최근 학습 기록(최대 3개) 표시
    - 부품 컴포넌트: `LevelUpCard`
    - 데이터 로딩 시점
        - 페이지 진입 시 최근 학습 기록 가져오기 위해 GET `/cards` API 사용
            - sort → `updated_at` 으로 보내기(기본값)
            - cursor 1로 보내기
            - size 3으로 보내기
- **`CategoryList` : 카테고리 리스트**
    - 역할: 레벨업 모드 시작 시 선택 가능한 카테고리 표시
    - 데이터 로딩 시점**:**
        - 페이지 진입 시 카테고리 목록 조회를 위해 GET `/categories` API 사용
    - Props
    
    ```tsx
    export interface CategoryListProps {
      categories: Category[];
      selectedId?: ID;
      onSelect: (id: ID) => void;
      isLoading?: boolean;
      error?: string;
    }
    ```
    
- **`KeywordList`: 키워드 리스트**
    - 역할: 카테고리 선택 후 선택한 카테고리에 해당하는 선택 가능한 키워드를 표시
    - 데이터 로딩 시점**:**
        - 카테고리 선택 후 키워드 목록 조회를 위해 GET `/categories/{categoryId}/keywords` API 사용
    - Props
    
    ```tsx
    export interface KeywordListProps {
      keywords: Keyword[];
      selectedId?: ID;
      onSelect: (id: ID) => void;
      isLoading?: boolean;
      error?: string;
    }
    ```
    
- **`ProgressBar`: 진행 바**
    - 역할: 레벨업 모드 진행 상황을 표시
    - 디자인 시안**:**
        - bar 형태
        - 3단계로 나누어 표시
            - 카테고리 선택
            - 키워드 선택
            - 음성 녹음
- **`BackButton` :뒤로 가기 버튼**
    - 역할**:**
        - `/levelup/start` 페이지에서 클릭 시 → `/main`로 이동
        - `/levelup/study` 페이지에서 음성 녹음 전 클릭 시 → `/Levelup/start`로 라우팅
        - `/levelup/study` 페이지에서 음성 녹음 중 클릭 시 → `RecordCancelModal` 오픈
        - `…/restudy` 페이지에서 클릭 시 →  `StudyCancelModal` 오픈
- **`ConfirmButton` : 확인 버튼**
    - 역할**:**
        - `/levelup/start` 페이지에서 클릭 시 → 카테고리 선택 / 키워드 선택 후 `/levelup/study`
    - 라우팅**:**
        - `/levelup/study` , `/levelup/[cardId]/[attemptId]/restudy`, `/mypage/[cardId]/[attemptId]/restudy` 에서 클릭 시 → 음성 녹음 완료 및 제출
    - Props
    
    ```tsx
    export interface ConfirmButtonProps {
      disabled?: boolean;
      loading?: boolean;
      onClick: () => void;
      children: React.ReactNode;
    }
    ```
    
- **`RestudyButton`:이어서 학습하기 버튼**
    - 역할: `/levelup/[cardId]/[attemptId]/feedback` 및 `/mypage/[cardId]`페이지에서 이어서 학습하기 기능을 제공하는 버튼
    - 라우팅**:**
        - `/levelup/[cardId]/[attemptId]/feedback` 에서 클릭 시 → `/levelup/[cardId]/[attemptId]/restudy` 로 라우팅
        - `/mypage/[cardId]` 에서 클릭 시 → `/mypage/[cardId]/[attemptId]/restudy`로 라우팅
- **`PlayButton`: 팟캐스트 플레이 버튼**
    - 역할: `/mypage/levelup/cards/[cardId]` 페이지에서 팟캐스트 재생
    - 데이터 로딩 시점:
        - 팟캐스트 조회를 위해 GET `/cards/{card_id}/attempts/{attempt_id}/podcast` API 사용
- **`StopButton`: 팟캐스트 정지 버튼**
    - 역할: `/mypage/levelup/cards/[cardId]` 페이지에서 팟캐스트 정지
- **`RecordCancelModal` : 음성 녹음 취소 모달**
    - 역할: 음성 녹음 중 `BackButton` 클릭 시 음성 녹음이 취소됨을 안내하는 모달
    - 라우팅**:**
        - 네 클릭 시 → 녹음 전 `.../study` or `…/restudy`
- **`StudyCancelModal`: 학습 취소 모달**
    - 역할: 이어서 학습하기 중 `BackButton` 클릭 시 학습이 취소됨을 안내하는 모달
    - 라우팅**:**
        - 네 클릭 시 → `/main` 으로 라우팅
- **`FeedbackCancelModal`: 피드백 취소 모달**
    - 역할: 피드백 분석 중 `BackButton` 클릭 시 분석이 취소됨을 안내하는 모달
- **`RecordErrorModal`: 녹음 에러 모달**
    - 역할: 음성 녹음 중 에러 발생 시 표시하는 모달
- **`FeedbackErrorModal`: 분석 에러 모달**
    - 역할: 피드백 분석 중 에러 발생 시 표시하는 모달
- **`MicrophoneConsent` : 마이크 권한 확인 모달**
    - 역할: 마이크 권한 허용 여부 확인
    - Props
    
    ```tsx
    export interface MicrophoneConsentProps {
      open: boolean;
      reason: "DENIED" | "BLOCKED" | "UNKNOWN";
      onRetry: () => void;
      onClose: () => void;
    }
    ```
    
- **`MicrophoneBox` : 음성 녹음 컴포넌트**
    - 역할: 음성 녹음
    - Props
    
    ```tsx
    export interface MicrophoneBoxProps {
      state: "IDLE" | "RECORDING" | "RECORDED";
      durationSec?: number;
      maxDurationSec?: number; // e.g. 60
      onStart: () => void;
      onStop: () => void;
      onSuccess: () => void;
    }
    ```
    
- **`CategoryBox` : 선택한 카테고리**
    - 역할: 선택한 카테고리 표시
- **`KeywordBox` : 선택한 키워드**
    - 역할: 선택한 키워드 표시
- **`FeedbackTab` : 피드백 항목별 탭**
    - 역할: 카드 상세 페이지 및 피드백 페이지에서 피드백 항목별 탭 제공
    - Props
    
    ```tsx
    export interface FeedbackTabItem {
      key: string;
      title: string;
    }
    
    export interface FeedbackTabProps {
      tabs: FeedbackTabItem[];
      activeKey: string;
      onChange: (key: string) => void;
    }
    ```
    
- `FeedbackCard` : 피드백 항목별 카드
    - 역할: 카드 상세 페이지 및 피드백 페이지에서 피드백 항목 표시
    - Props
    
    ```tsx
    export interface FeedbackCardProps {
      feedback: Feedback;
      activeTabKey: string;
    }
    ```
    
- **`ProfileDashboard` : 프로필 대시보드**
    - 역할: 메인 페이지 및 마이 페이지에서 프로필 정보 제공
- **`LevelUpCard` : 학습 기록 카드**
    - 역할: 메인 페이지 및 마이 페이지에서 학습 기록 표시
    - 부품 컴포넌트: `CardDeleteButton`
    - 라우팅:
        - `/mypage` 에서 클릭 시 → `/mypage/levelup/cards/[cardId]` 페이지로 라우팅
    - Props
    
    ```tsx
    export interface LevelUpCardProps {
      card: Card;
      onClick: (cardId: ID) => void;
      onDelete?: (cardId: ID) => void;
    }
    ```
    
- **`CardDeleteButton` : 카드 삭제 버튼**
    - 역할: 학습 기록 카드 삭제 버튼
    - 디자인 시안: 학습 기록 카드 왼쪽으로 슬라이드 시, 카드 삭제 버튼 표시
    - 데이터 로딩 시점:
        - 클릭 시 DELETE `/cards/{cardId}` API 사용
- **`CardNameEditModal`: 카드 이름 수정 모달**
    - 역할: 카드 이름 수정
    - 부품 컴포넌트: `CardNameForm`, `CardNameEditButton`
    - 데이터 로딩 시점:
        - 카드 이름 수정 버튼 클릭 시 → `PATCH /cards/{cardId}` API 사용
- **`FilteringBottomSheet`: 필터링 설정 바텀 시트**
    - 역할: 마이 페이지에서 학습 기록 필터링 조건 설정 바텀 시트

### 서버 상태

Query Keys

```tsx
export const qk = {
  me: ["me"] as const,

  categories: ["categories"] as const,
  keywords: (categoryId: ID) => ["keywords", categoryId] as const,

  cards: (params: { cursor?: number; size?: number; categoryId?: ID; keywordId?: ID }) =>
    ["cards", params] as const,

  cardDetail: (cardId: ID) => ["card", cardId] as const,

  attempt: (cardId: ID, attemptId: ID) => ["attempt", cardId, attemptId] as const,
  attemptStatus: (cardId: ID, attemptId: ID) => ["attemptStatus", cardId, attemptId] as const,
  feedback: (cardId: ID, attemptId: ID) => ["feedback", cardId, attemptId] as const,
};
```

Queries

- `GET /users/me` → `qk.me`
- `GET /categories` → `qk.categories`
- `GET /categories/{categoryId}/keywords` → `qk.keywords(categoryId)`
- `GET /cards?cursor=&size=&...` → `qk.cards(params)`
- `GET /cards/{cardId}` → `qk.cardDetail(cardId)`
- `GET /cards/{cardId}/attempts/{attemptId}`(status 포함) → `qk.attemptStatus(cardId, attemptId)`  (refetchInterval: 3000)

Mutations 

- `POST /cards` 성공 → `invalidate(qk.cards(...recent...))`
- `POST /cards/{cardId}/attempts` 성공 → (보통 invalidate 불필요, 다음 단계에서 attemptId로 진행)
- `POST /learning/presigned-url` 성공 → 캐시 X(일회성)
- `PUT uploadUrl` 성공 → 캐시 X
- `PUT /cards/{cardId}/attempts/{attemptId}/upload-complete` 성공 →
    - 피드백 페이지에서 `attemptStatus` 폴링이 잡아감(여기서 invalidate 안 해도 됨)
- `DELETE /cards/{cardId}` 성공 → `invalidate(qk.cards(...))`

invalidate 규칙

- 카드 생성/삭제/이름 변경 → `invalidate(qk.cards(...))`, 필요 시 `invalidate(qk.cardDetail(cardId))`
- 피드백 완료 후(COMPLETED 감지 시) → `invalidate(qk.cards(...recent...))` 정도만

# **이외 고려사항들 (Other Considerations) (Optional)**

<aside>
💡

**🤔 이 섹션은 왜 필요한가요?**

- 프론트엔드 개발 시 특별히 신경 써야 할 비기능적 요구사항이나 협업 관련 내용을 다룹니다.
- 테스트 전략, UI 일관성 유지 방안, 에러 처리 정책, 로깅/모니터링 계획 등을 포함할 수 있습니다.
</aside>

## 1) 음성 녹음/권한 UX 정책

- 레벨업 모드의 음성 녹음은 브라우저 `MediaRecorder` 기반으로 동작하며, 페이지 진입 시점에 권한을 강제 요청하지 않고 **사용자가 “녹음 시작”을 시도하는 시점에 권한을 요청**한다.
- 마이크 권한 상태별 UX를 표준화한다.
    - `granted`: 정상 녹음 진행
    - `denied`(거부): “권한이 필요해요” 안내 + 재요청 버튼 제공
    - `blocked`(브라우저 설정에서 차단): 설정 변경 안내(브라우저 설정/사이트 설정) 문구 제공
- 녹음 중 페이지 이탈(뒤로가기/로고 클릭) 시에는 **취소 확인 모달**을 띄워 의도치 않은 녹음 손실을 방지한다.

## 2) 업로드 및 네트워크 안정성

- 음성 업로드는 presigned URL 방식(업로드 URL 발급 → PUT 업로드 → 완료 PATCH) 기준으로 설계하며, 업로드 상태를 사용자에게 명확히 표시한다.
    - 업로드 단계: `URL 발급 → 업로드 중 → 업로드 완료 처리 → 분석 요청`
- 네트워크 오류 발생 시 처리 원칙
    - URL 발급 실패: 재시도 버튼 제공
    - PUT 업로드 실패: 재시도(동일 URL 만료 시 재발급부터)
    - 완료 PATCH 실패: 재시도(서버 idempotent 여부 확인 필요)
    - 분석 요청 실패: 재시도 또는 피드백 페이지에서 “다시 분석 요청” 동작 제공(가능한 경우)

## 3) AI 분석 대기 UX(폴링/상태 조회)

- 분석은 비동기 처리를 가정하고, 피드백 페이지에서 상태 조회 API로 진행 상태를 확인한다.
    - 예: `GET /cards/{cardId}/attempts/{attemptId}/status`
- 상태별 화면을 명확히 분리한다.
    - `PENDING/PROCESSING`: 로딩 UI + 취소(Back) 시 `FeedbackCancelModal`
    - `COMPLETED`: 피드백 조회 후 렌더링
    - `FAILED`: `FeedbackErrorModal` + 재시도/나가기 제공
- 3초 간격 폴링
- SSE 전환 고려
    - SSE(Server-Sent Events)
    
    <aside>
    
    **서버가 클라이언트(브라우저)에게 “한 방향으로” 실시간 이벤트를 계속 푸시**할 수 있게 해주는 HTTP 기반 기술
    https://developer.mozilla.org/ko/docs/Web/API/Server-sent_events/Using_server-sent_events
    
    </aside>
    
    - 폴링 VS. SSE
        - 폴링
            - 구현이 단순하고 인프라 제약이 적음
            - “상태가 자주 바뀌지 않거나”, “동시 사용자 수가 크지 않음”
            - 모바일/불안정 네트워크에서도 단순 복구가 쉬움
        - SSE
            - 서버가 상태 변화를 알고 있고, 그 변화를 즉시 화면에 반영하고 싶을 때 적합
            - 폴링이 많아져서 `GET /status` 트래픽이 부담될 때 적합
            - “60~90초 지연 안내” 같은 UX에서, 실제로 변화가 생기면 즉시 풀어주고 싶을 때 적합
    - 기술 숙련도, 구현 난이도 및 MVP 개발 일정에 따른 제약으로 폴링 방식 채택
        - 추후 SSE 전환 도입 고려 중

## 4) 상태/캐시 갱신 규칙(TanStack Query)

- 주요 Query Key를 도메인 내에서 고정한다(예시).
    - 최근 학습: `['cards', 'recent']`
    - 학습 목록(마이페이지): `['cards', { categoryId, cursor, size }]`
    - 카드 상세: `['card', cardId]`
    - 시도 상태: `['attempt', cardId, attemptId, 'status']`
    - 피드백: `['attempt', cardId, attemptId, 'feedback']`
- mutation 성공 시 invalidate 기준(예시).
    - 학습(카드/시도) 생성 완료 → 최근 학습/목록 invalidate
    - 피드백 완료(분석 완료 시점) → 카드 상세/목록 invalidate
- 로그아웃 시 user 관련 캐시뿐 아니라 레벨업 도메인의 개인 데이터 캐시도 정리한다(이전 사용자 데이터 노출 방지).

## 5) 성능/리소스 관리

- 녹음 데이터(Blob/chunks)는 컴포넌트 생명주기와 무관하게 JS가 **참조를 유지하면 GC 대상이 아니다.**
- 녹음 파일(Blob)은 메모리 점유가 커질 수 있으므로 다음 원칙을 적용한다.
    - Blob URL은 “교체/종료/언마운트” 시점에 revoke
        - `URL.createObjectURL()`은 브라우저가 Blob을 가리키는 내부 핸들을 유지하므로, 사용 종료 시 `URL.revokeObjectURL()`로 명시 해제
        - revoke 후에 `<audio>.src = ""`(또는 `removeAttribute("src")` + `load()`)까지
    - MediaRecorder는 언마운트 시 stop + 이벤트 핸들러 제거
        - 이벤트 핸들러 제거: `recorder.ondataavailable = null`, `recorder.onstop = null`
        - MediaRecorder의 이벤트 핸들러는 Blob 등 대용량 데이터를 클로저로 잡아둘 수 있어, stop 및 핸들러 해제를 cleanup에서 수행
        - 언마운트 이후 setState 방지(선택): `isMountedRef`로 방어하거나, cleanup 이후 콜백에서 early return
    - MediaStream 트랙은 무조건 stop
        - `getUserMedia()`로 얻은 `MediaStreamTrack`은 하드웨어 자원을 점유하므로, 언마운트 시 `track.stop()`으로 마이크를 종료
            - 페이지 언마운트 시 MediaRecorder/Stream 트랙을 종료하여 마이크가 계속 켜져 있지 않도록 한다.
            - `recorder.stop()` → 녹음을 멈추는 것이지 `getUserMedia()` 로
    - 대용량 데이터(chunks, blob) 참조를 끊어 GC 유도
        - `chunksRef.current = []`, `blobRef.current = null`처럼 큰 데이터 참조를 명시적으로 끊기
    - **예시**
    
    ```jsx
    useEffect(() => {
      // recorderRef, streamRef, audioUrlRef, chunksRef 등을 사용한다고 가정
      return () => {
        // 1) Blob URL 해제
        if (audioUrlRef.current) {
          URL.revokeObjectURL(audioUrlRef.current);
          audioUrlRef.current = null;
        }
    
        // 2) MediaRecorder 정리
        const recorder = recorderRef.current;
        if (recorder) {
          try {
            if (recorder.state !== "inactive") recorder.stop();
          } catch (_) {}
          recorder.ondataavailable = null;
          recorder.onstop = null;
          recorderRef.current = null;
        }
    
        // 3) MediaStream 트랙 종료(마이크 끄기)
        const stream = streamRef.current;
        if (stream) {
          stream.getTracks().forEach((t) => t.stop());
          streamRef.current = null;
        }
    
        // 4) 대용량 참조 해제 (GC 유도)
        chunksRef.current = [];
        blobRef.current = null;
      };
    }, []);
    ```
    
- 녹음 최대 길이
    - 최대 60초

## 6) 입력/검증 정책(카테고리/키워드)

- 카테고리/키워드는 반드시 선택 후 다음 단계로 이동하도록 하고, 미선택 시 ConfirmButton 비활성화 또는 안내 문구를 제공한다.
- 키워드 목록이 비어있거나 조회 실패 시 빈 상태/재시도 UI를 제공한다.

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

# **용어 정의 (Glossary) (Optional)**

- **Card(학습 카드)**: 카테고리/키워드 기반으로 생성되는 학습 단위(학습 기록의 “묶음”).
- **Attempt(학습 시도)**: 동일 카드에 대해 사용자가 음성으로 제출한 1회 학습 실행 기록(재학습 시 attempt가 추가 생성).
- **Presigned URL(업로드 URL)**: 클라이언트가 스토리지에 직접 업로드할 수 있도록 서버가 발급하는 임시 URL.
- **Upload Complete(업로드 완료 처리)**: 업로드가 끝난 뒤 `imageKey/audioKey`를 서버에 전달해 리소스를 확정/연결하는 단계(PATCH).
- **Analyze(분석 요청)**: 업로드된 음성을 기반으로 AI 분석/피드백 생성을 시작하는 요청.
- **Status Polling(상태 폴링)**: 분석 진행 상태를 일정 주기로 조회하여 완료 여부를 확인하는 방식.
- **Feedback(피드백)**: AI가 제공하는 학습 평가/보완점/추천 등 결과 데이터.
- **Restudy(이어서 학습하기)**: 동일 카드에 대해 새 Attempt를 생성하여 다시 음성 제출을 수행하는 기능.
- **Cursor Pagination(커서 페이지네이션)**: 목록 조회 시 `cursor`를 이용해 다음 데이터를 이어서 불러오는 방식.