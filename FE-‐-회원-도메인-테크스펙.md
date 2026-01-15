[Notion](https://www.notion.so/FE-2e31734cf3f1806db82ae053b6bc79ae?source=copy_link)

# **배경 (Background)**

### 프로젝트 목표(Objective)

- 카카오 소셜 로그인 제공
    - 카카오 OAuth 기반으로 사용자가 최소 단계로 로그인/회원가입을 완료할 수 있도록 한다.
    - 최초 로그인 시 필요한 사용자 식별 정보를 안전하게 수집·저장하고, 이후 재로그인은 동일 계정으로 일관되게 처리한다.
- 세션(인증 상태) 일관성 보장
    - 로그인 성공 시 프론트 전역에서 “로그인 상태”가 즉시 반영되도록 한다.
    - 토큰 기반 인증 수단을 공통 정책에 맞게 관리하고, 만료/갱신/재인증 흐름을 명확히 한다.
    - 보호된 화면은 인증 여부에 따라 접근 제어를 적용한다.
- 안전하고 예측 가능한 로그아웃
    - 로그아웃 이후 UI/라우팅 상태가 깨지지 않도록 표준 동작을 보장한다.
- 프로필 변경 기능 제공
    - 사용자가 자신의 프로필 정보(닉네임, 프로필 이미지)를 수정할 수 있게 한다.
    - 변경 사항은 서버와 동기화되며, 성공/실패/로딩 상태를 일관된 UX로 제공한다.
    - 수정 후 관련 화면(프로필 대시보드, 마이페이지)에 즉시 반영되도록 캐시/상태를 갱신한다.
    - 프로필 이미지가 없거나 로딩/오류가 발생하더라도, 디폴트 이미지를 사용해 UI가 항상 안정적으로 렌더링되도록 한다.

# **목표가 아닌 것 (Non-goals) (Optional)**

- 카카오 외 소셜 로그인 지원
    - Google/Apple/Naver 등 다른 소셜 로그인 추가는 포함하지 않는다.(향후 추가 가능)
- 이메일/비밀번호 기반 회원가입·로그인
    - 자체 계정(로컬 계정) 생성, 비밀번호 재설정/변경, 이메일 인증 등은 범위에서 제외한다.
- 프로필 확장 기능 전반
    - 프로필 변경은 기본 정보(예: 닉네임, 소개, 프로필 이미지 등) 수준으로 제한하며, 배경 이미지/꾸미기/프로필 히스토리/프로필 방문자 분석 등 확장 기능은 포함하지 않는다.
- 멀티 디바이스 동기화/세션 관리 고도화
    - 모든 기기 로그아웃, 세션 목록/강제 로그아웃, 동시 로그인 제한 등 고도화된 세션 관리 기능은 포함하지 않는다.
- 계정 연동/병합
    - 동일 사용자가 여러 로그인 수단을 하나의 계정으로 연결하거나(연동), 중복 계정 병합 처리 로직은 포함하지 않는다.
- 디폴트 이미지 커스터마이징
    - 사용자별 랜덤 아바타 생성, 기본 이미지 선택(갤러리), 테마별 디폴트 이미지 제공 등 고도화 기능은 이번 범위에 포함하지 않는다.
    - 이번 범위에서는 단일 디폴트 이미지 1종을 표준으로 사용한다.

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

### 주요 페이지/컴포넌트 구조

**페이지(Pages):**

- **`/login`: 로그인 페이지**
    - 주요 기능: 카카오 OAuth 인가(Authorization) 시작
        - 사용자가 버튼을 누르면 카카오 Authorization Endpoint로 리다이렉트하여 인가 코드를 발급
    - 사용 컴포넌트:
        - `KakaoLoginButton` (카카오 소셜 로그인 버튼)
    - 라우팅:
        - `/login` → 사용자가 `KakaoLoginButton` 클릭 시 → 카카오 인증 페이지로 이동
        - 인증 성공 시 카카오가 `redirect_uri=/oauth/kakao/callback`으로 리다이렉트하며 `code`(및 `state`) 전달
    - 상태
        - `idle`: 버튼 노출
        - `redirecting`: 카카오 인증 페이지로 이동 중(버튼 disabled)
    - 전이
        - `idle` → (KakaoLoginButton 클릭) → `redirecting` → **카카오 Authorization Endpoint로 이동**
    
    ```tsx
    type LoginPageStatus ="idle" |"redirecting";
    
    interface LoginPageState {
    	status: LoginPageStatus;
    	errorMessage?: string;
    }
    ```
    
- **`/oauth/kakao/callback` : 카카오 OAuth 콜백 처리 경로**
    - 주요 기능: 카카오 인증 서버가 redirect한 `code`를 수신한 뒤, **Next.js Route Handler에서** 백엔드 로그인/회원가입을 완료하고 refresh token httpOnly 쿠키 세팅 후 `/main` 으로 라우팅
    - 데이터 로딩 시점:
        - 브라우저가 `/oauth/kakao/callback`로 진입하면 Route Handler가 즉시 실행되어,
            - Query Parameter의 `code`로 백엔드에 POST `/auth/oauth/{provider}` API를 호출
            - 성공 시 POST `/users/me/devices` API 호출하여 기기 등록 진행 후 `/main`으로 리다이렉트
            - 실패 시 에러 페이지(`/login?error=oauth`)로 리다이렉트
    - 상태/전이(서버)
        - `CODE_RECEIVED`: `code` 수신
        - `AUTH_PENDING`: `POST /auth/oauth/{provider}` 호출
        - `DEVICE_REGISTER_PENDING`: `POST /users/me/devices` 호출(성공 시)
        - `REDIRECT_MAIN`: 성공 → `/main`
        - `REDIRECT_ERROR`: 실패 → `/login?error=oauth`
    
    ```tsx
    type OAuthCallbackServerStatus =
      |"CODE_RECEIVED"
      |"AUTH_PENDING"
      |"DEVICE_REGISTER_PENDING"
      |"REDIRECT_MAIN"
      |"REDIRECT_ERROR";
    ```
    
- **`/mypage`: 마이 페이지**
    - 주요 기능:
        - 프로필 대시보드
        - 학습 카드 목록 보기
            - 이어서 학습하기
            - 학습 카드 목록 필터링
            - 학습 카드 삭제
        - 대결 기록 목록 보기
            - 대결 기록 필터링
            - 대결 기록 삭제
    - 사용 컴포넌트:
        - `Header`
        - `SettingsButton`
        - `ProfileDashboard`
        - `LevelUpCardList`
        - `LevelUpCard`
        - `PvPCardList`
        - `PvPCard`
        - `FilterBottomSheet`
    - 데이터 로딩 시점:
        - 페이지 진입 시 프로필 조회를 위해 GET `/users/me` API 사용 → `ProfileDashboard` 데이터 입력
    - UI 상태
        - `loading`: `GET /users/me`
        - `ready`: 정상 렌더
        - `error`: 조회 실패(재시도 버튼/토스트)
        - 전이
            - 진입 → `loading`
            - 성공 → `ready`
            - 실패 → `error`
            - `SettingsButton` 클릭 → `SettingsModal: open`
            - `ProfileEdit` 선택 → `ProfileEditModal: open`
            - `Logout` 선택 → `logoutPending` → 성공 시 `/login`

```tsx
type MyPageStatus = "loading" | "ready" | "error";

interface MyPageState {
  status: MyPageStatus;
  me?: UserMe;
  errorMessage?: string;
  isSettingsOpen: boolean;
  isProfileEditOpen: boolean;
  logoutStatus: "idle" | "pending" | "success" | "error";
}
```

**주요 컴포넌트(Components):**

- **`KaKaoLoginButton` : 카카오 로그인하기 버튼**
    - 역할: 카카오 소셜 로그인
    - 디자인 시안: 카카오 제공 로그인 버튼
    - Props

```tsx
interface KakaoLoginButtonProps {
	isLoading?: boolean;
	onClick: () => void;
	disabled?: boolean;
}
```

- **`SettingsButton` : 설정창 버튼**
    - 역할: 설정창 모달 오픈
    - 디자인 시안: 햄버거 버튼
    - Props

```tsx
interface SettingsButtonProps {
  onClick: () => void;
}
```

- **`SettinsModal` : 설정창 모달**
    - 역할: 프로필 변경, 도움말, 로그아웃 기능 제공 모달 컴포넌트
    - 디자인 시안: 프로필 변경, 도움말, 로그아웃 버튼을 제공하는 모달 레이아웃
    - Props

```tsx
interface SettingsModalProps {
  open: boolean;
  onOpenChange: (open: boolean) => void;

  onClickProfileEdit: () => void;
  onClickHelp?: () => void;

  logoutStatus?: "idle" | "pending" | "error";
  onLogout: () => void;
}
```

- **`ProfileEditModal` : 프로필 변경하기 모달**
    - 역할: 프로필 이미지 및 닉네임 변경 기능 제공
    - 디자인 시안: 프로필 이미지 input, 닉네임 input, 프로필 변경하기 버튼을 제공하는 모달 레이아웃
    - 데이터 로딩 시점:
        - 닉네임 변경 시 닉네임 중복 확인을 위해 GET `/users/me/nickname/check?nickname={nickname}` API 사용
        - 프로필 이미지 및 닉네임 변경 시 PATCH `/users/me` API 사용
            - 프로필 이미지 유지, 닉네임 변경 시 → 프로필 관련 body: null
            - 프로필 이미지 변경, 닉네임 유지 시 →  `profile_image_url`과 `profile_image_key` **둘 다** 전달, 닉네임: null
        - 프로필 이미지 업로드 후 프로필 이미지 키 전송을 위해  PATCH `/users/me` API 사용
    - Props

```tsx
interface ProfileEditModalProps {
  open: boolean;
  onOpenChange: (open: boolean) => void;

  initialMe: UserMe; // 현재 유저 프로필 값 표시

  onCheckNickname: (nickname: string) => Promise<{ available: boolean }>;

  onSubmit: (payload: UpdateProfilePayload) => Promise<UserMe>;

  onRequestUploadUrl: (req: ProfileImageUploadUrlRequest) => Promise<ProfileImageUploadUrlResponse>;
  onUploadToS3: (uploadUrl: string, file: File, onProgress?: (p: number) => void) => Promise<void>;
  onConfirmProfileImage: (req: ConfirmProfileImageRequest) => Promise<{ profileImageUrl: string }>;
}
```

- **`ProfileImageUpload` : 프로필 이미지 변경**
    - 역할: 프로필 이미지 S3 업로드
    - 디자인 시안: 프로필 이미지 input
    - 데이터 로딩 시점:
        - 프로필 이미지 업로드 시 URL 발급을 위해 POST `/users/me/profile-image/upload-url` API 사용
    - Props

```tsx
interface ProfileImageUploadProps {
  currentUrl: string | null;
  onSelectFile: (file: File) => void;

  status: UploadStatus;
  progress?: number;

  // 디폴트 이미지
  defaultSrc: string;
}
```

- **`LogoutButton`: 로그아웃 버튼**
    - 역할: 사용자 로그아웃
    - 데이터 로딩 시점:
        - 클릭 시 POST `/auth/logout` API 사용
    - Props

```tsx
interface LogoutButtonProps {
  status?: "idle" | "pending" | "error";
  onClick: () => void;
}
```

- **`PvPConsent`: PvP 약관동의 모달**
    - 역할: PvP 모드 약관동의 진행
    - 데이터 로딩 시점:
        - PvP 동의 상태 확인을 위해 GET `/pvp/consent` API 사용
        - PvP 동의 처리를 위해 POST `/pvp/consent` API 사용

- **`Profile`: 프로필 표시**
    - 역할: PvP 모드, 챌린지 모드 진행 시 프로필 표시
    - 디자인 시안: 프로필 이미지, 닉네임 구성
- **`ProfileDashboard`: 프로필 대시보드**
    - 역할: 메인 페이지, 마이페이지 프로필 대시보드 표시 / 클릭 시 마이 페이지로 라우팅
    - 디자인 시안(v3):
        - 프로필 이미지, 닉네임, 카드 수, 승리 횟수, 레벨 표시
    - Props

```tsx
interface ProfileProps {
  nickname: string;
  profileImageUrl: string | null;
	cardCount: number;
	winCount: number;
	level: number;
  fallbackSrc: string;
}

interface ProfileDashboardProps {
  me: UserMe;
  fallbackSrc: string;
  onClick?: () => void; // 마이페이지 라우팅
}
```

- **`LevelUpModal` : 레벨업 모달**
    - 역할: 레벨업 알림 및 다음 레벨까지 남은 카드 개수 표시

### 서버 상태(TanStack Query) 요약

**Query Keys**

- `["me"]` : 내 정보(전역에서 공통 사용)
- `["nickname-check", nickname]` : 닉네임 중복 확인

---

**Queries**

1) 내 정보 조회

- API: `GET /users/me`
- 사용처: `/main`, `/mypage`, 프로필 표시 컴포넌트
- 정책
    - 로그인(accessToken 확보) 이후에만 실행(`enabled`)
    - 프로필 변경/이미지 변경 성공 시 갱신

---

2) 닉네임 중복 확인

- API: `GET /users/me/nickname/check?nickname=...`
- 사용처: ProfileEditModal
- 정책
    - 입력값이 유효할 때만 실행(`enabled`)
    - 결과는 `available: boolean`

---

**Mutations**

1) 프로필 수정(닉네임)

- API: `PATCH /users/me`
- 성공 시: `invalidateQueries(["me"])` 또는 `setQueryData(["me"], updatedMe)`

2) 프로필 이미지 변경

- API
    1. `POST /users/me/profile-image/upload-url` (uploadUrl, imageKey)
    2. `PUT uploadUrl` (S3 업로드)
    3. `PATCH /users/me` (imageKey 확정)
- 성공 시: `invalidateQueries(["me"])`

### 3) 로그아웃

- API: `POST /auth/logout`
- 성공 시
    - `queryClient.clear()`
    - accessToken/me 초기화
    - device_id 초기화
    - `/login` 이동

---

# **이외 고려사항들 (Other Considerations) (Optional)**

### 인증/세션 정책

- 인증은 AccessToken + RefreshToken 기반으로 처리한다.
- AccessToken 만료 시에는 POST `/auth/refresh`로 재발급 후 기존 요청을 1회 재시도한다.
- RefreshToken 만료 또는 재발급 실패 시 사용자를 **로그아웃 처리**하고 `/login`으로 이동한다.
- 로그아웃 시에는 서버에 `/auth/logout`을 호출한 뒤, 클라이언트 저장소의 토큰과 사용자 캐시를 정리한다.

- 전이(권장)
    - 앱 진입: `unknown` → (refresh 성공) `authenticated` / (실패) `unauthenticated`
    - 로그아웃: `authenticated` → `unauthenticated` + 캐시 제거 + `/login`

```tsx
type AuthStatus = "unknown" | "authenticated" | "unauthenticated";

interface AuthState {
  status: AuthStatus;
  accessToken: string | null;
  me: UserMe | null;

  // 메인 진입 시 refresh로 access 확보
  bootstrap: () => Promise<void>;

  // 로그아웃
  logout: () => Promise<void>;
}
```

### 토큰 저장 위치(정책 필요)

- 토큰 저장 위치:
    - Access Token → Zustand AuthStore에 저장한다.
    - Refresh Token → httpOnly Cookie에 저장(XSS 공격 방지)

### 에러 처리 정책

- API 에러는 `Toast`로 1차 안내하고, 폼 입력 관련 오류(닉네임 중복 등)는 **헬퍼 텍스트**로 표현한다.
- 네트워크 오류/타임아웃은 사용자에게 재시도 안내를 제공한다.
- 401/403은 인증 만료/권한 부족으로 분류하여 표준 메시지로 처리한다.

### 프로필 이미지 업로드 정책(S3 presigned URL)

- 업로드 URL 발급 시 `contentType`, `fileSize`를 검증한다.
    - 허용 확장자/형식: `[image/jpeg`, `image/png`, `image/heic`, `image/webp`
    - 최대 용량: `[5MB]`
- 업로드 순서(표준 플로우)
    1. `POST /users/me/profile-image/upload-url`로 `uploadUrl` 발급
    2. `uploadUrl`에 PUT 업로드
    3. `PATCH /users/me/profile-image`로 `imageKey` 전달하여 서버에 최종 반영
- S3에 업로드 실패 시
    - 기존 발급 받은 `presigned-url`로 재시도 처리
    - `presigned-url` 만료 시 디폴트 이미지로 변경 처리
- S3에 업로드 후 서버로 프로필 수정 api 요청 실패 시 → 유저에게 토스트 메시지로 전달 후 업로드 했던 S3 이미지를 삭제하여 rollback 처리

### 디폴트 프로필 이미지 처리(Avatar 규칙)

- 규칙
    - `src`가 `null | ""` 이면 디폴트 이미지로 렌더
    - 로딩 실패(`onError`) 시 디폴트 이미지로 fallback
    - fallback 무한루프 방지: `hasError` 플래그 사용
- Props

```tsx
interface AvatarProps {
	src: string |null |undefined;
	alt: string;
	size?: number;// px
	className?: string;
	fallbackSrc?: string;// default avatar path
}

type AvatarStatus ="idle" |"loaded" |"error";

interface AvatarState {
	status: AvatarStatus;
	resolvedSrc: string;// 최종 렌더링 src
}
```

### 캐시/상태 일관성(로그아웃 포함)

- 로그아웃 시 사용자 관련 캐시를 반드시 제거하여 **이전 사용자 데이터 노출을 방지**한다.

### 보안/로깅

- Access/Refresh Token, presigned URL, imageKey 등 민감정보는 **콘솔/로그에 출력하지 않는다.**

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

- **토큰 재발급 재시도 규칙**
    - access token 만료 시 refresh를 먼저 시도하고, 원 요청을 1회 재시도하는 정책으로 갈까요?
    - refresh 실패 시 즉시 로그아웃 처리하는가, 재로그인 유도만 하는가?
- **API 응답 필드명 확정**
    - `expiresIn` 등의 필드명이 camelCase로 확정인가요?
    - 현재 문서에 오타로 보이는 필드명(`Expriesln` 등)은 실제 스펙인지 확인 필요
- **닉네임 정책**
    - 닉네임 허용 범위(최소/최대 길이, 허용 문자, 공백 허용 여부)는?
    - 중복 확인은 입력 중 디바운스로 할지, 버튼 클릭으로만 할지?
- **프로필 이미지 정책**
    - 최대 업로드 용량은?

# **용어 정의 (Glossary) (Optional)**

- **OAuth Code**: 카카오 인증 후 콜백 URL로 전달되는 1회성 인증 코드
- **Access Token**: API 요청 시 인증을 위해 사용하는 토큰
- **Refresh Token**: Access Token 만료 시 재발급을 위해 사용하는 토큰
- **Token Refresh(토큰 재발급)**: 만료된 Access Token을 Refresh Token으로 갱신하는 과정
- **Presigned URL**: S3에 직접 업로드할 수 있도록 서버가 발급하는 임시 업로드 URL