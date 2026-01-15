[Notion](https://www.notion.so/FE-2e31734cf3f180149612fe5c4dde10bf?source=copy_link)

# **배경 (Background)**

---

### 프로젝트 목표(Objective)

1. **API/서버 통신 표준화**
    - 요청/응답 타입(또는 스키마), 에러 모델, 재시도/캐싱 정책, 인증 헤더 처리 방식 통일
2. **상태 관리 기준 정립**
    - 서버 상태 vs UI 상태의 역할 분리 및 권장 패턴 제시
3. **UI 일관성**
    - 공통 UI 컴포넌트, 디자인 토큰(색/타이포/스페이싱), 접근성 기준 제공
4. **개발 생산성**
    - 공통 유틸/훅/타입 제공

---

# **목표가 아닌 것 (Non-goals) (Optional)**

- 다국어 지원
- 다크 모드
- 완전한 디자인 시스템(전사급 DS) 구축

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

### 아키텍처 개요(Architecture Overview)

---

### 프레임워크/라이브러리

- **Next.js(v16.1.1)**
    - App Router 기반 라우팅
    - SSR 활용

### 스타일링

- **Tailwind CSS(v4.1.18)**
    - 스타일링을 빠르고 간결하게 진행할 수 있도록 도와주는 도구
- **shadcn/ui**
    - 필요한 컴포넌트 코드를 프로젝트에 직접 추가해 Tailwind 기반으로 커스터마이징하며 사용하는 UI 컴포넌트 모음

### UI 라이브러리

- **clsx**
    - 조건에 따라 className 문자열을 깔끔하게 합쳐주는 유틸리티
- **tailwind-merge**
    - Tailwind 클래스들을 합칠 때 발생하는 충돌(중복) 클래스를 Tailwind 규칙에 맞게 정리해주는 유틸리티

### 클라이언트 상태 관리

- **Zustand(v5)**
    - 전역 상태를 “필요한 만큼만” 단순하게 관리 가능
    - selector 기반 구독으로 리렌더링을 통제하기 쉬움

### API 통신

- **axios(v1.13.2)**
    - Blob/FormData 업로드를 안정적으로 처리

### 서버 상태 관리

- **TanStack Query(v5)**
    - 서버 상태를 “클라이언트 상태”와 분리해 안정적으로 관리
    - 캐싱과 요청 중복 제거로 성능 및 UX 개선

### 폰트 시스템

- **Pretendard Variable Font**

---

### 주요 페이지/컴포넌트 구조

- **페이지(Pages):**
    - 로그인 페이지 제외한 모든 페이지 적용 사항
        - 사용 컴포넌트: `Header`
            - 부품. 컴포넌트: `LogoIcon`, `SettingsButton`

- **컴포넌트(Components):**
    - `Header`
        - 역할: 로고 아이콘과 설정창 모달 버튼 제공
        - 기능
            - `LogoIcon` - 메인 페이지로 네비게이션(레벨업, PvP, 챌린지 모드 기능에서는 네비게이션이 동작하지 않음)
            - `SettingsButton` - 설정창 모달 오픈
                - 메인 페이지 및 마이 페이지에서만 제공
    - `LogoIcon`
        - 역할: 헤더 부품
        - 기능
            - 메인 페이지로 네비게이션
    - `SettingsButton`
        - 역할: 헤더 부품
        - 기능
            - 설정창 모달 오픈
    - `BackgroundPanel`
        - 역할: 데스크톱 환경에서 제공되는 배경
        - 기능
            - 모바일 레이아웃을 벗어나는 부분 표시
    
- **부품 컴포넌트:**
    - **`Button`**
        - 역할: 공통 버튼 컴포넌트
    - **`Card`**
        - 역할: 공통 카드 컴포넌트
        - 기능: 레벨업 모드 피드백 카드, PvP 모드 대결 결과 카드 구분하여 제공
    - **`Modal`**
        - 역할: 공통 모달 컴포넌트
        - 기능: 설정창, 알림 등의 모달 컨테이너
    - **`ToastMessage`**
        - 역할: 일시적인 알림 기능
        - 기능
            - 일시적으로 알림 메시지 제공
    - `BottomSheet`
        - 역할: 바텀 시트 컴포넌트
        - 기능
            - 카드 목록 필터링 시 카테고리 및 키워드 선택 창 제공

---

### 레이아웃

- 모바일 레이아웃
    - 최소 390px, 최대 430px 반응형 디자인
- 데스크탑 환경
    - 모바일 레이아웃 중앙 배치
    - 테스크탑용 배경 패널 제공

# **이외 고려사항들 (Other Considerations) (Optional)**

## UI 일관성/접근성 가이드

- 공통 컴포넌트는 `shared/ui`에서만 제공(각 도메인에서 버튼/모달 재구현 금지)
- 접근성 최소 규칙
    - 모달/바텀시트: 포커스 트랩, ESC 닫기, aria 속성
    - 버튼/링크 구분, 키보드 내비게이션 지원
- 반응형 기준
    - 390~430px 중심이지만 320px에서도 레이아웃 깨짐 방지

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

- **인증 방식**
    - 토큰 저장 위치가 무엇인가요? (httpOnly 쿠키 / localStorage / 메모리)
    - refresh token/갱신 플로우가 있나요? 401 처리 정책은?
- **Next(App Router)에서의 데이터 패칭 경계**
    - 어떤 데이터는 Server Component/SSR로 가져오고, 어떤 데이터는 클라이언트(Query)로 관리하나요?
    - Next 캐시(revalidate) 정책과 Query 캐시가 충돌하지 않게 운영 기준이 있나요?
- **API 에러 스펙 합의**
    - 백엔드 에러 응답 표준이 있나요? (예: `{code, message, traceId}` 형태)
    - 프론트에서 사용자 메시지 매핑 테이블을 유지할 건가요?
- **업로드 정책**
    - 프로필 이미지 업로드 방식: presigned URL / 서버 업로드 / 스토리지 직접 업로드 중 무엇인가요?
    - 파일 크기/확장자 제한은?
- **UI 컴포넌트 소유권**
    - shadcn 컴포넌트 커스터마이징 범위는 어디까지 허용하나요?
    - 공통 컴포넌트 수정 PR의 리뷰 기준/담당은?
- **모달/바텀시트 라우팅 여부**
    - 모달을 URL로 열어야 하나요? (딥링크/뒤로가기 UX 요구)
- **상태 관리 경계**
    - Zustand는 어떤 상태까지 허용하나요? (예: auth, UI-only, feature flag 등)
    - 서버 데이터는 Query로만 관리한다는 규칙을 강제하나요?

# **용어 정의 (Glossary) (Optional)**

- **Server State**: 서버에서 내려오는 데이터(캐싱/동기화가 필요, TanStack Query로 관리)
- **Client(UI) State**: 화면 표현을 위한 상태(모달 열림, 선택 탭 등, Zustand/로컬 state로 관리)
- **Query Key**: TanStack Query에서 캐시를 식별하는 키 규칙

---