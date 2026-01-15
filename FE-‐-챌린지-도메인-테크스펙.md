[Notion](https://www.notion.so/FE-2e61734cf3f180f9adeed74cc82c3a18?source=copy_link)

# **배경 (Background)**

## **프로젝트 목표 (Objective)**

1. **시간 기반 챌린지 플로우 제공**
    - 사용자가 매일 **오후 10시(22:00)**에 시작되는 챌린지에 참여하여, **10시 10분(22:10)**까지 제시된 키워드에 대한 음성 녹음을 제출할 수 있도록 한다.
    - 제출 마감 이후 **10시 30분(22:30)**에 결과를 확인할 수 있도록 한다.
    - 각 단계(대기 → 참여 가능 → 제출 진행 → 제출 마감 → 결과 대기 → 결과 공개)의 상태를 UI에 명확히 표현한다.
2. **참여 인원 제한 및 공정한 참여 경험**
    - 챌린지는 최대 **10명**까지 참여 가능하며, 정원 마감/참여 실패 케이스를 명확히 안내한다.
    - 동일한 키워드/조건에서 참여자들이 제출하도록 하여, 결과가 비교 가능하도록 한다.
3. **제출 UX 안정화(권한/업로드/재시도)**
    - 마이크 권한 확인 및 안내(거부/차단 포함)를 제공하고, 녹음/중지/재녹음/제출 흐름을 안정적으로 지원한다.
    - 제출 시 업로드 진행 상태를 사용자에게 명확히 보여주고, 실패 시 **마감 시간 내 재시도 가능**하도록 한다.
4. **결과 공개 UX 및 데이터 반영**
    - 결과 공개 시점(22:30)에 결과를 안정적으로 표시하고, 승/순위/피드백 등 결과 정보를 명확한 구조로 제공한다.
    - 결과는 메인/마이페이지/랭킹 등 관련 화면에 즉시 반영되도록 캐시/상태 갱신 규칙을 명시한다.
5. **예외 상황 처리 표준화**
    - 참여 시간 종료(22:10), 결과 지연, 서버 오류, 네트워크 장애, 업로드 실패 등 주요 예외 상황을 표준 UX로 처리한다.
    - 사용자가 현재 상태를 오해하지 않도록 남은 시간, 제출 여부, 결과 공개까지의 대기 시간을 명확히 안내한다.

### **목표가 아닌 것 (Non-goals) (Optional)**

- **실시간(동시) 대결/소켓 기반 PvP 기능**
    - 챌린지는 실시간 1:1 대결이 아니라, 정해진 시간 창에서 “동일 과제 제출” 방식으로 진행한다.
    - 실시간 매칭, 실시간 상호작용(채팅/음성 대화/상대 진행상태 표시)은 포함하지 않는다.
- **대규모 토너먼트/리그/시즌 랭킹 고도화**
    - 챌린지 결과를 기반으로 하는 시즌제 티어, 리그, 토너먼트, 클랜전 등 확장 경쟁 시스템은 이번 범위에 포함하지 않는다.
- **고급 음성 분석/편집**
    - 잡음 제거, 발화 속도/발음 평가, 음성 편집(자르기/합치기) 등 고도화 기능은 제공하지 않는다.
    - 재녹음 수준의 단순 조작만 지원한다.
- **오프라인 제출 및 장기 큐 기반 업로드**
    - 네트워크가 없는 상태에서 녹음 후 나중에 자동 업로드하는 기능은 포함하지 않는다.
    - 마감 시간 내 업로드/제출 성공을 전제로 하며, 실패 시 재시도만 제공한다.
- **키워드 개인화/추천 고도화**
    - 사용자 맞춤 키워드 추천, 난이도 자동 조절, 개인별 커리큘럼 생성은 이번 범위에 포함하지 않는다.
    - 챌린지 키워드는 운영/시스템 규칙에 따라 공통으로 제공한다.
- **운영 어드민/신고·제재 도구**
    - 참가자 제재, 신고 처리, 어드민 페이지 등 운영 툴은 이번 범위에 포함하지 않는다.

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

- **`/challenge`: 챌린지 페이지**
    - **주요 기능:**
        - 오늘의 키워드 확인
        - 챌린지 참여 인원 현황 제공
    - **라우팅:**
        - `Header` 의 `LogoIcon` 클릭 시 → `/main` 으로 라우팅
        - 녹음 제출 후 `CompleteButton` 클릭 시 → `/main` 으로 라우팅
    - **사용 컴포넌트:**
        - `Header`
        - `BackButton`
        - `KeywordBox`
        - `MicrophoneConsent`
        - `MicrophoneBox`
        - `ChallengeStatusBox`
        - `CompleteButton`
        - `ConnectErrorModal`
    - **데이터 로딩 시점:**
        - 페이지 진입 시 → 챌린지 상태 확인을 위해 GET `/challenges/today` API 사용
            - `keyword` 클라이언트 상태로 보관
        - 챌린지 참여 신청을 위해 POST `/challenges/{challenge_id}/attempts`
            - `challenge_id`, `attempt_id`, `upload_url` 클라이언트에 보관
        - 녹음 시작 시점:
            - 마이크 권한 확인/요청
            - 녹음 시작
        - 파일 업로드:
            - PUT `upload-url` ⇒ S3 (필수: `Content-Type` 헤더 설정)
        - 음성 업로드 완료 후 POST `/challenges/{challenge_id}/attempts/{attempt_id}/submit`  API 사용
    - 서버 상태
        
        ```tsx
        export type ChallengeServerStatus =
          | "BEFORE_OPEN"          // 22:00 이전
          | "OPEN"                 // 22:00~22:10 제출 가능
          | "CLOSED_WAITING_RESULT"// 22:10~22:30 결과 대기
          | "RESULT_OPEN";         // 22:30 이후 결과 조회 가능
        ```
        
        - 전이
            - `GET /challenges/today`로 `status` 값 가져옴
                - `BEFORE_OPEN` Challenge 시작 전→ `ChallengeModeButton` 비활성
                - `OPEN` → `ChallengeModeButton`Challenge 시작 - 참여 가능 활성화
                - `CLOSED_WAITING_RESULT` → 결과 집계 중, 참여 불가`ChallengeModeButton` 비활성
                - `RESULT_OPEN` → 결과 집계 완료, 결과 조회 가능`ChallengeModeButton` 비활성, `RankingPreview` 활성화

- **`/challenge/ranking` : 챌린지 랭킹 페이지**
    - **주요 기능:**
        - 해당 일자의 챌린지 랭킹 제공
        - 유저의 챌린지 결과 제공
    - **라우팅:**
        - `Header` 의 `LogoIcon` 클릭 시 → `/main` 으로 라우팅
        - `BackButton` 클릭 시 → `/main` 으로 라우팅
    - **사용 컴포넌트:**
        - `Header`
        - `BackButton`
        - `MyRanking`
        - `Ranking`
        - `FeedbackBox`
        - `FeedbackTab`
        - `FeedbackLoadErrorModal`
    - **데이터 로딩 시점:**
        - 페이지 진입 시 → 챌린지 랭킹을 가져오기 위해 GET `/challenges/{challenge_id}/rankings` API 사용
        - 피드백 보기 클릭 시 → 유저의 챌린지 결과를 가져오기 위해 GET `/challenges/today/result/me` API 사용
    - 페이지 UI 상태
    
    ```tsx
    export type ChallengeRankingPhase =
      | "LOADING"
      | "READY"
      | "ERROR";
    ```
    
    - 전이
        - 진입 시 `GET /challenges/{challengeId}/rankings`
            - 불러오는 중 → `LOADING` + 스켈레톤 UI
            - 성공 → `READY` + 내용 렌더
            - 실패 → `ERROR` + `FeedbackLoadErrorModal(재시도)`
        - “피드백 보기” 클릭 시 `GET /challenges/today/result/me`
            - 불러오는 중 → `LOADING` + 스켈레톤 UI
            - 성공 → `READY` + `FeedbackBox` 내용 렌더
            - 실패 → `ERROR` + `FeedbackLoadErrorModal(재시도)`

**주요 컴포넌트(Components):**

- **`ChallengeModeButton`: 챌린지 모드 진입 버튼**
    - 역할: `/main` 페이지로부터 챌린지 모드로 라우팅
    - 라우팅:
        - 클릭 시 → `/challenge` 로 라우팅
    - UI 상태
        
        ```tsx
        export type ChallengeModeButtonStatus =
          | "BEFORE_OPEN"
          | "OPEN_READY"        // OPEN + 아직 참여/녹음 전
          | "OPEN_RECORDED"     // 녹음 완료(업로드/제출 가능)
          | "CLOSED_WAITING"    // 마감 후 결과 대기
          | "ERROR";
        ```
        
        - 참여(시도 생성)
            - `BEFORE_OPEN` 에서 클릭 시 → 챌린지 참여 시간 안내 토스트 메시지
            - `OPEN_READY`에서 클릭 시 → `/challenge` 로 라우팅
            - `OPEN_RECORDED` 에서 클릭 시 → 중복 참여 불가 안내 토스트 메시지
            - `CLOSED_WAITING` 에서 클릭 시 → 결과 집계 중 토스트 메시지
            - `ERROR` 에서 클릭 시 → 에러 토스트 메시지
    - UI 상태
        
        ```tsx
        export type ChallengeModeButtonStatus =
          | "BEFORE_OPEN"
          | "OPEN_READY"        // OPEN + 아직 참여/녹음 전
          | "OPEN_RECORDED"     // 녹음 완료(업로드/제출 가능)
          | "CLOSED_WAITING"    // 마감 후 결과 대기
          | "RESULT_OPEN"       // 결과 공개
          | "ERROR";            // 에러
        ```
        
        - BEFORE_OPEN → `ChallengeModeButton` 에 챌린지 시작 시간 표시 및 disable
        - OPEN_READY → `ChallengeModeButton` 클릭 시 `/chllenge` 페이지로 라우팅
        - OPEN_RECORDED → `ChallengeModeButton` 클릭 시 중복 참여 불가 토스트 메시지
        - CLOSED_WAITING → `ChallengeModeButton` 에 결과 집계중 표시 및 disable
        - RESULT_OPEN → `ChallengeModeButton` 클릭 시 `/challenge/ranking` 페이지로 라우팅
        
- **`BackButton`: 뒤로 가기 버튼**
    - 역할: 뒤로 가기 기능 제공
    - 라우팅:
        - 녹음 전의 경우 → `/main` 으로 라우팅
        - 녹음 중의 경우 → 버튼 `disabled`
        - `/challenge/ranking` 페이지에서 클릭 시 → `/main` 으로 라우팅 
        ****
- **`RankingPreview`: 챌린지 랭킹 미리보기**
    - 역할: `/main` 페이지에서 챌린지 랭킹 미리보기 제공
- **`KeywordBox` : 챌린지 키워드 표시**
    - 역할: `/challenge` 페이지에서 챌린지 키워드 표시
    - Props
    
    ```tsx
    export interface KeywordBoxProps {
      keywordText?: string;     // 없으면 "오늘의 키워드 준비 중"
      status: ChallengeStatus;  // BEFORE_OPEN이면 잠금/예고 UI 가능
    }
    ```
    
- **`MicrophoneConsent`:** **마이크 권한 확인 모달**
    - 역할: ****마이크 권한 허용 여부 확인
    - Props
    
    ```tsx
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
    
    export interface MicrophoneBoxProps {
      disabled?: boolean;       // OPEN 아닐 때, 업로드 중일 때 등
      maxSeconds: number;
      onRecorded: (blob: Blob) => void;
      onError?: (err: Error) => void;
    }
    ```
    
- **`ChallengeStatusBox`: 챌린지 참여 인원 현황**
    - 역할: `/challenge` 페이지에서 챌린지 참여 인원 현황 표시
    - Props
    
    ```tsx
    export interface ChallengeStatusBoxProps {
      status: ChallengeStatus;
      capacity: number;         // 10
      participantCount: number;
      my: { joined: boolean; submitted: boolean };
      // 남은 시간 표시용(서버 기준)
      serverNow: string; openAt: string; closeAt: string; resultAt: string;
    }
    ```
    
- **`CompleteButton`:챌린지 참여 완료 및 제출 버튼**
    - 역할: `/challenge` 페이지에서 녹음 제출
    - 데이터 로딩 시점:
        - 음성 업로드 완료 후 제출을 위해 POST `/challenges/{challenge_id}/attempts/{attempt_id}/submit`  API 사용
    - Props
    
    ```tsx
    export interface CompleteButtonProps {
      disabled?: boolean;     // 마감 이후, 녹음 전, 업로드 중 등
      isLoading?: boolean;    // 업로드/submit 중
      label?: string;         // "제출하기" / "제출 완료"
      onClick: () => void;
    }
    ```
    
- **`ConnectErrorModal`: 연결 오류 모달**
    - 역할: 챌린지 접속 오류 시 나타나는 모달
    - 라우팅:
        - `/main` 페이지로 라우팅
    - Props
    
    ```tsx
    export interface ConnectErrorModalProps {
      open: boolean;
      message?: string;
      onGoMain: () => void;
    }
    ```
    
- **`MyRanking` : 사용자 챌린지 랭킹**
    - 역할: `/challenge/ranking` 페이지에서 사용자의 랭킹 표시
    - Props
    
    ```tsx
    export interface MyRankingProps {
      mine?: RankingItem; // 없으면 "참여 기록 없음"
    }
    ```
    
- **`Ranking`: 챌린지 랭킹**
    - 역할: `/challenge/ranking` 페이지에서 챌린지 랭킹 표시
- **`FeedbackBox`: 챌린지 피드백 박스**
    - 역할: `/challenge/ranking` 페이지에서 피드백 내용 컨테이너
    - 데이터 로딩 시점:
        - 클릭 시 → GET `/challenges/today/result/me` API 호출하여 `FeedbackTab` 컴포넌트에 로드
    - Props
    
    ```tsx
    export interface RankingProps {
      items: RankingItem[];
    }
    ```
    
- **`FeedbackTab`: 피드백 항목별 탭**
    - 역할: `/challenge/ranking` 페이지에서 챌린지 피드백 항목별 탭 제공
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
    
- **`FeedbackLoadErrorModal`: 피드백 불러오기 에러 모달**
    - 역할: 피드백 불러오기 실패 시 나타나는 모달ㄷ
    - 데이터 로딩 시점:
        - 피드백 불러오기 GET `/challenges/today/result/me` API 재시도
    - Props
    
    ```tsx
    export interface FeedbackLoadErrorModalProps {
      open: boolean;
      onRetry: () => void;
      onClose: () => void;
    }
    ```
    

### 서버 상태

- Challenge Status

```tsx
export type ChallengeStatus =
  | "BEFORE_OPEN"          // 22:00 이전
  | "OPEN"                 // 22:00~22:10 제출 가능
  | "CLOSED_WAITING_RESULT"// 22:10~22:30 결과 대기
  | "RESULT_OPEN";         // 22:30 이후 결과 조회 가능
```

- Query Key

```tsx
export const qk = {
	challenge: {
		today: ["challenge", "today"] as const,
		rankings:(challengeId:string) => ["challenge", challengeId,"rankings"] as const,
		myResultToday: ["challenge", "today", "result", "me"] as const,
		yesterdayPreview: ["challenge", "yesterday", "ranking"] as const,// /main 프리뷰용
	  },
};
```

- Queries
    - `/challenge` 진입:
        - `useQuery(qk.challenge.today, GET /challenges/today)`
    - `/challenge/ranking` 진입:
        - `useQuery(qk.challenge.rankings(challengeId), GET /challenges/{id}/rankings, { enabled: status === "RESULT_OPEN" })`
    - “피드백 보기” 클릭:
        - `useQuery(qk.challenge.myResultToday, GET /challenges/today/result/me, { enabled: false })` 후 `refetch()`로 호출

- Mutations
    - 참여(시도 생성): `POST /challenges/{challengeId}/attempts`
    - 제출(submit): `POST /challenges/{challengeId}/attempts/{attemptId}/submit`
        - (S3 PUT은 Query/Mutation보단 별도 async로 처리하는 편이 보통 깔끔합니다.)
- Invalidate 규칙
    - 참여 성공(시도 생성 성공)
        - `invalidateQueries(qk.challenge.today)` (participantCount/my.joined 최신화)
    - 제출 성공(submit 성공)
        - `invalidateQueries(qk.challenge.today)`
        - 결과 공개 이후 화면 반영을 위해:
            - `invalidateQueries(qk.challenge.yesterdayPreview)` (메인 프리뷰가 “어제 랭킹”을 보여주면)
            - `invalidateQueries(["users","me"])` (메인/마이페이지에 포인트/승/기록 반영이 있으면)
- 결과 공개 시점 처리(22:30)
    - `/challenge`에서 status가 `CLOSED_WAITING_RESULT`면
        - `resultAt`까지 남은 시간 표시 + `resultAt` 이후에 `refetch()` 한 번 트리거(또는 짧은 polling)
    - `/challenge/ranking`에서 결과가 지연될 수 있으니
        - `enabled` 조건으로 “RESULT_OPEN일 때만 조회” + 실패 시 재시도 모달 제공

# **이외 고려사항들 (Other Considerations) (Optional)**

## 1) 시간 기준 정책(서버 시간 기준)

- 챌린지 시간(22:00 시작, 22:10 마감, 22:30 결과 공개)은 **클라이언트 로컬 시간이 아닌 서버 시간**을 기준으로 한다.
- 클라이언트는 서버가 제공하는 “현재 시간/상태”를 받아 UI를 결정한다.
    - 예: `GET /challenges/today` 응답에 `status`, `openAt`, `closeAt`, `resultAt`, `serverNow` 포함(또는 별도 time endpoint)

## 2) 상태 머신(화면/행동 제어)

챌린지 상태를 아래로 고정하고, 상태별 허용 행동을 제한한다.

- `BEFORE_OPEN` (22:00 이전)
    - 키워드: 공개 여부 정책에 따라 “미공개/예고” 표시
    - 녹음/제출: 불가(버튼 비활성화)
- `OPEN` (22:00~22:10)
    - 참여 정원(최대 10명) 및 현재 참여자 수 표시
    - 녹음/제출: 가능(마감 시각 이후 제출 버튼 자동 비활성화)
- `CLOSED_WAITING_RESULT` (22:10~22:30)
    - 제출: 불가, “마감” 안내
    - 결과: “대기” UI 제공(남은 시간 표시)
- `RESULT_OPEN` (22:30 이후)
    - `/challenge/ranking` 진입 및 결과 조회 가능

## 3) 참여 인원 제한(최대 10명) 처리

- 정원 마감 시:
    - “정원이 마감되었습니다” 안내 + 다음 챌린지 시간 안내
- 이미 참여한 사용자 재진입 시:
    - “이미 참여/제출함” 상태를 안내하고 중복 제출 방지 정책을 적용한다(서버 기준).

## 4) 녹음/권한 UX 정책

- 마이크 권한은 “녹음 시작” 시점에 요청한다.
- 권한 거부/차단 시:
    - 거부: 재요청 버튼 제공
    - 차단: 브라우저 설정 안내 문구 제공
- 녹음 중 이탈 방지:
    - 뒤로가기/로고 클릭 시 “녹음 손실” 안내 모달(취소 확인)

## 5) 업로드/제출 안정성(표준 플로우)

- 제출은 presigned URL 업로드 방식으로 표준화한다.
    1. upload-url 발급
    2. PUT 업로드(`Content-Type` 헤더 포함)
    3. 제출 등록: `POST /challenges/today/attempts`(audioKey 포함)
- 실패 시 재시도 정책
    - 마감(22:10) 전까지만 재시도 가능
    - URL 만료/403 발생 시 “URL 재발급부터” 수행

## 6) 결과 조회/지연 처리

- 결과는 22:30 공개가 원칙이나, 지연될 수 있으므로 다음 UX를 제공한다.
    - 결과 지연 시: “집계 중” 안내 + 재조회(새로고침) 버튼
    - 결과 실패 시: `FeedbackLoadErrorModal`로 재시도/나가기 제공

## 7) 캐시/상태 갱신(TanStack Query)

- Query Key 예시
    - 챌린지 상태/오늘 정보: `['challenge','today']`
    - 오늘 결과(내 결과): `['challenge','today','result','me']`
    - 오늘 랭킹: `['challenge','today','ranking']`
    - 어제 랭킹 프리뷰: `['challenge','yesterday','ranking']`
- 제출 성공 시 invalidate
    - `['challenge','today']`, `['challenge','today','ranking']` (가능하다면)
- 결과 공개 이후 invalidate
    - 메인 프리뷰/랭킹/마이페이지 관련 데이터 동기화

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

# **용어 정의 (Glossary) (Optional)**

- **Challenge(챌린지)**: 매일 정해진 시간(22:00~22:10) 동안 동일 키워드로 음성 제출을 받는 이벤트.
- **Capacity(정원)**: 챌린지 참여 가능 최대 인원(100명).
- **Status(상태)**: 챌린지의 진행 상태
    - `SCHEDULED` →(22:00 자동 전환) `OPEN` → `CLOSED` → `ANALYZING` → `COMPLETED`
- **Presigned URL(업로드 URL)**: 클라이언트가 스토리지에 직접 업로드하도록 서버가 발급하는 임시 URL.
- **Ranking(랭킹)**: 챌린지 결과의 순위/점수 목록.
- **My Result(내 결과)**: 사용자의 순위/점수/피드백 등 개인 결과 정보.