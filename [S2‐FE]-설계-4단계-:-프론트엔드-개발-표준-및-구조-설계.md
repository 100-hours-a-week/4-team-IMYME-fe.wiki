[Notion](https://www.notion.so/2e71734cf3f180d98dc0ebd28fd9ec45?source=copy_link)

<h1><strong>배경 (Background)</strong></h1>
<ul>
<li>MVP1→MVP2→MVP3 확장 과정에서 <strong>구조 혼선과 중복 구현을 줄이기 위해</strong>, App Router 엔트리와 기능 코드를 분리하고 FSD 기반 모듈 경계를 확립</li>
<li>코드 컨벤션·린트/포맷·CI/PR 규칙을 표준화해 <strong>품질을 유지하면서 개발 속도를 확보</strong></li>
</ul>
<h1><strong>목표가 아닌 것 (Non-goals) (Optional)</strong></h1>
<ul>
<li>디자인 시스템을 완전 자동화(토큰 파이프라인, 컴포넌트 전량 규격화)까지 구축하지 않습니다.</li>
<li>IE 및 매우 구형 브라우저 지원은 제외합니다(지원 범위에 명시).</li>
<li>마이크로프론트엔드 전환은 이번 범위가 아닙니다.</li>
<li>FSD(Feature-Sliced Design)는 적용하되, “완벽한 FSD 준수/전면 리팩토링”을 목표로 하지 않습니다.</li>
</ul>
<h1><strong>설계 및 기술 자료 (Architecture and Technical Documentation)</strong></h1>
<h2>1) 프로젝트 폴더 구조 (Next.js App Router + TS / FSD)</h2>
<blockquote>
<p>목표: App Router(app/)는 라우팅과 레이아웃 중심, 실제 기능 코드는 src 내부 모듈로 분리</p>
</blockquote>
<p>&lt;aside&gt;</p>
<p>FSD</p>
<ul>
<li>Feature-Sliced Design → 프론트엔드 코드를 기능과 도메인 중심으로 나누고, <code>app → pages → widgets → features → entities → shared</code> 레이어 규칙으로 의존성을 통제하는 아키텍처</li>
<li>장점
<ul>
<li>기능 확장 시 파일이 커지는 것 방지</li>
<li>변경 영향 범위를 Slice 단위로 제한 → 유지보수성과 협업 효율 높임</li>
<li>레이어 규칙 덕분에 의존성 방향 예측 가능</li>
</ul>
</li>
<li>선정 이유
<ul>
<li>MVP1→MVP2→MVP3로 기능이 늘어날수록 “어디에 코드를 둘지”가 흔들리기 쉬워, FSD로 모듈 경계와 책임을 고정해 확장 과정의 혼선과 리팩토링 비용을 줄이기 위해 선택
&lt;/aside&gt;</li>
</ul>
</li>
</ul>
<pre><code class="language-bash">└── src/
    ├── app/
    │   ├── layout.tsx
    │   ├── (public)/
    │   │   ├── login/page.tsx
    │   │   └── oauth/kakao/callback/route.ts
    │   ├── (protected)/
    │   │   ├── main/page.tsx
    │   │   ├── mypage/page.tsx
    │   │   └── ...
    │   ├── api/
    │   │   ├── auth/refresh/route.ts
    │   │   └── auth/logout/route.ts
    │   └── providers/
    │       └── ...
    ├── pages/
    │   ├── login/
    │   │   ├── ui/
    │   │   │   └── client/LoginPage.tsx
    │   │   └── index.ts
    │   ├── main/
    │   │   ├── ui/
    │   │   │   └── server/MainPage.tsx
    │   │   └── index.ts
    │   ├── mypage/
    │   │   ├── ui/
    │   │   │   └── server/MyPage.tsx
    │   │   └── index.ts
    │   └── ...
    ├── widgets/
    │   ├── profile-dashboard/
    │   │   ├── ui/
    │   │   │   └── server/ProfileDashboard.tsx
    │   │   └── index.ts
    │   ├── card-list/
    │   │   ├── ui/
    │   │   │   └── server/CardList.tsx
    │   │   └── index.ts
    │   ├── room-list/
    │   │   ├── ui/
    │   │   │   └── client/RoomList.tsx
    │   │   └── index.ts
    │   ├── settings/
    │   │   ├── ui/
    │   │   │   └── client/SettingsModal.tsx
    │   │   └── index.ts
    │   └── ...
    ├── features/
    │   ├── auth/
    │   │   ├── model/
    │   │   │   └── AuthStore.ts
    │   │   ├── api/
    │   │   │   ├── refresh.ts
    │   │   │   └── logout.ts
    │   │   ├── lib/
    │   │   │   └── withAuthRetry.ts
    │   │   ├── ui/
    │   │   │   └── client/
    │   │   │       ├── KakaoLoginButton.tsx
    │   │   │       └── LogoutButton.tsx
    │   │   └── index.ts
    │   ├── room-join/
    │   │   ├── api/joinRoom.ts
    │   │   ├── ui/JoinRoomButton.tsx
    │   │   └── index.ts
    │   └── ...
    ├── entities/
    │   ├── user/
    │   │   ├── model/
    │   │   │   ├── types.ts
    │   │   │   └── queries.ts
    │   │   ├── api/getMe.ts
    │   │   └── index.ts
    │   ├── levelup-card/
    │   │   ├── model/
    │   │   │   └── types.ts
    │   │   ├── ui/
    │   │   │   └── client/LevelUpCardItem.tsx
    │   │   ├── api/
    │   │   │   ├── getLevelUpCardList.ts
    │   │   │   └── getLevelUpCardItem.ts
    │   │   └── index.ts
    │   └── ...
    └── shared/
        ├── api/
        │   └── http.ts
        ├── react-query/
        │   ├── queryClient.ts
        │   └── keys.ts
        ├── ui/
        │   ├── client/
        │   │   ├── Button.tsx
        │   │   ├── Input.tsx
        │   │   ├── Modal.tsx
        │   │   └── ...
        │   └── server/
        │       ├── Text.tsx
        │       └── ...
        ├── config
        └── ...
</code></pre>
<p>구조 작성할 때 레퍼런스 확인할 것</p>
<p>구조 원칙(강제 규칙)</p>
<ul>
<li><code>app/</code>는 라우팅 엔트리 전용
<ul>
<li><code>layout.tsx</code>, <code>page.tsx</code>, <code>route.ts</code>(Route Handler), <code>metadata</code> 외 로직 최소화</li>
<li>화면/비즈니스 로직은 <code>src/pages|widgets|features|entities</code>로 위임</li>
</ul>
</li>
<li>FSD 레이어 의존성 규칙을 따른다
<ul>
<li>허용 방향: <code>app-&gt; pages → widgets → features → entities → shared</code></li>
<li>금지: 하위 레이어가 상위 레이어를 import</li>
<li>공통 유틸/컴포넌트는 <code>shared/</code>로만 둔다.</li>
</ul>
</li>
<li>Public API(<code>index.ts</code>)로만 import 한다
<ul>
<li>슬라이스(예: <code>entities/user</code>, <code>features/auth</code>)는 <code>index.ts</code>에서 export를 정의</li>
<li>다른 레이어에서는 가급적 <code>@/entities/user</code>, <code>@/features/auth</code>처럼 <strong>공개 경로로만</strong> 가져온다.</li>
<li>깊은 경로 import(예: <code>@/entities/user/api/getMe</code>)는 예외적으로만 허용(리팩토링 대상).</li>
</ul>
</li>
<li>Server/Client 컴포넌트는 <code>ui/server</code>와 <code>ui/client</code>로 명시적으로 구분한다.
<ul>
<li><code>ui/client</code>의 파일은 최상단에 <code>&quot;use client&quot;</code>를 선언한다.</li>
<li><code>ui/server</code>에는 <code>useState/useEffect</code>, <code>window/document</code> 접근, 브라우저 전용 API 사용을 금지한다.</li>
</ul>
</li>
<li>Server Component는 Client Component를 포함할 수 있으나, Client Component는 Server Component를 import하지 않는다.
<ul>
<li>필요한 경우 Server가 데이터를 준비해 Client에 직렬화 가능한 props로 전달한다.</li>
</ul>
</li>
<li>경로 규칙
<ul>
<li>import는 alias(<code>@/…</code>)로 통일해 상대경로 지옥을 방지한다.</li>
<li>슬라이스 내부에서는 같은 슬라이스 기준 상대경로를 허용하되, 외부로 나갈 때는 Public API를 우선한다.</li>
<li>같은 Layer 내 다른 슬라이스는 참조 불가</li>
</ul>
</li>
</ul>
<h2>2) 반응형 디자인 전략</h2>
<h3>기준(Design Baseline)</h3>
<ul>
<li>기본 기준 화면(Design baseline): 390px(width) × 844px(min-height)
<ul>
<li>모든 UI는 우선 390px 폭에서 깨짐 없이 동작하도록 구현</li>
<li>높이는 최소 844px을 기준으로 하되, 실제 기기별 안전 영역과 주소창 변화에 대응</li>
</ul>
</li>
</ul>
<h3>원칙</h3>
<ul>
<li>Mobile-first: 390px 기준으로 먼저 완성한 뒤, 더 큰 화면은 점진적으로 확장</li>
<li>레이아웃은 <code>Grid/Flex + max-width container</code> 중심으로 구성</li>
<li>텍스트/버튼/간격은 고정 px 남용을 피하고, 상대 단위/토큰을 우선</li>
</ul>
<h2>3) 코드 컨벤션</h2>
<h3>3-1. 기본 규칙</h3>
<ul>
<li>TypeScript <code>strict</code> 활성화
<ul>
<li><code>any</code> 는 불가피한 구간만 허용 후 점진적으로 제거</li>
</ul>
</li>
<li>컴포넌트는 함수형 + Props 타입 명확화
<ul>
<li><code>Props</code> 는 <code>interface</code> 로 타입 명확화</li>
</ul>
</li>
<li>UI와 로직 분리:
<ul>
<li>UI: <code>components/</code>, <code>modules/*/components</code></li>
<li>로직/상태: <code>modules/*/hooks</code></li>
<li>API: <code>modules/*/services</code></li>
</ul>
</li>
<li>side effect는 훅/서비스로 격리
<ul>
<li>컴포넌트 본문에서 직접 <code>fetch</code>/timeout 처리 지양</li>
<li>단, 단순한 1회성 호출(예시: 버튼 클릭 후 모달 닫기)은 컴포넌트 내부에서 허용</li>
</ul>
</li>
</ul>
<h3>3-2. 네이밍 규칙</h3>
<ul>
<li>컴포넌트/타입: <code>PascalCase</code> (예시: <code>AttemptUploader</code>, <code>AttemptStatus</code>)</li>
<li>훅: <code>useCamelCase</code> (예시: <code>usePollAttemptStatus</code>)</li>
<li>변수/함수: <code>camelCase</code></li>
<li>상수: <code>UPPER_SNAKE_CASE</code></li>
<li>boolean: <code>is/has/can/should</code> prefix</li>
<li>핸들러: <code>handleX</code> , <code>onX</code>(Props용)
<ul>
<li>내부 함수: <code>handleSubmit</code> , <code>handleClose</code></li>
<li>props 콜백: <code>onSubmit</code>, <code>onClose</code></li>
</ul>
</li>
<li>배열: 복수형(<code>attempts</code>, <code>cards</code>)</li>
</ul>
<h3>3-3. Prettier</h3>
<ul>
<li>저장/커밋 시 자동 포맷</li>
</ul>

옵션 | 값 | 설명
-- | -- | --
semi | false | 세미콜론 제거
singleQuote | true | 문자열은 작은따옴표(’) 사용
plugins | ["prettier-plugin-tailwindcss"] | Tailwind class/className 내부 클래스 자동 정렬
bracketSpacing | true | { foo: bar } 처럼 중괄호 내부 공백 유지
bracketSameLine | false | 멀티라인 JSX에서 닫는 꺾쇠(>)를 새 줄에 배치
printWidth | 100 | 줄 길이
tabWidth | 2 | 들여쓰기 폭
singleAttributePerLine | true | JSX Prop 많을 때 한 줄에 하나씩 표시
trailingComma | all | 멀티라인에서 후행 쉼표 추가
endOfLine | auto | OS 개행 차이로 생기는 불필요한 diff 방지


<h3>3-5. 자동화</h3>
<ul>
<li>pre-commit: <code>prettier —write</code> + <code>eslint --fix</code> (lint-staged로 변경 파일만)</li>
<li>CI(PR): <code>lint</code> + <code>typecheck</code> + <code>test</code> + <code>build</code></li>
</ul>
<h2>4) Git 규칙</h2>
<h3>4-1. 기본 브랜치 전략</h3>
<ul>
<li><code>main</code> : 배포/운영(항상 배포 가능 상태)</li>
<li><code>dev</code> : 통합 개발(다음 릴리즈 준비)</li>
<li>기능 브랜치에서 작업 후 <code>dev</code> 로 PR, 릴리즈 시 <code>dev</code> → <code>main</code> PR</li>
</ul>
<h3>4-2. 작업 브랜치 네이밍</h3>
<ul>
<li><code>feat/xxx</code>: 기능 개발
<ul>
<li>예시: <code>feat/login-page</code></li>
</ul>
</li>
<li><code>fix/xxx</code>: 버그 수정
<ul>
<li>예시: <code>fix/upload-retry</code></li>
</ul>
</li>
<li><code>refactor/xxx</code>: 리팩토링
<ul>
<li>예시: <code>refactor/api-client</code></li>
</ul>
</li>
<li><code>chore/xxx</code> : 설정/의존성/빌드 등</li>
<li><code>docs/xxx</code>: 문서</li>
</ul>
<h3>4-3. 커밋 메시지(Conventional Commits)</h3>
<ul>
<li><code>feat:</code>, <code>fix:</code> , <code>refactor:</code> , <code>chore:</code> , <code>docs:</code></li>
</ul>
<h3>4-4. PR 컨벤션</h3>
<ul>
<li><code>dev ← feat/*</code> (기능 PR은 dev로)</li>
<li><code>main ← dev</code> (릴리즈 PR)</li>
</ul>
<h3>4-5. PR 템플릿</h3>
<p><code>.github/pull_request_template.md</code></p>
<pre><code class="language-markdown">## 개요
- (배경/문제)

## 변경사항
- (변경 요약)

## Screenshots (UI 변경 시)
- before/after

## How to test
- [ ] 로컬에서 ~ 확인
- [ ] 시나리오 재현

## 관련 이슈
- Issue: #

## Checklist
- [ ] lint/typecheck 통과
- [ ] 주요 케이스 테스트 완료
- [ ] 문서/주석 업데이트(필요 시)

## References
- Docs:

</code></pre>
<hr>
<h2>5) 브라우저 지원 범위</h2>
<ul>
<li>Desktop: Chrome/Edge/Firefox/Safari 최신 2개 메이저 버전</li>
<li>Mobile: iOS Safari/Android Chrome 최신 2개 버전</li>
<li>제외: IE, 구형 Android WebView</li>
<li>구형 환경은 “완전 동일 UX”가 아니라 <strong>핵심 기능 동작 우선 + degrade 허용</strong></li>
</ul>
<hr>
<h2>6) Polyfill 전략</h2>
<h3>6-1. 원칙</h3>
<ul>
<li>전역 폴리필 최소화(번들 증가 및 불필요 코드 로딩 방지)</li>
<li>필요한 경우에만 기능 단위로 선택적 폴리필 적용</li>
<li>Web API는 폴리필보다 기능 감지(feature detection) + 대체 UX를 우선</li>
<li>Next.js(App Router) 특성상:
<ul>
<li><code>window</code>, <code>document</code> 접근은 Client Component에서만</li>
<li>폴리필 로딩도 Client 진입점에서만 수행</li>
</ul>
</li>
</ul>
<h3>6-2. 적용 방식</h3>
<ul>
<li>CSS: <code>browserslist</code> + <code>autoprefixer</code>로 처리
<ul>
<li><code>browserslist</code> 는 <code>package.json</code> 에 고정하여 팀 기준 통일</li>
</ul>
</li>
<li>Web API(예: MediaRecorder/getUserMedia):
<ul>
<li>폴리필보다 기능 감지 + 안내 + 대체 플로우를 우선 적용
<ul>
<li>녹음 기능 미지원 환경: 녹음 불가 안내 + 파일 업로드로 대체 제공</li>
<li><code>if ('MediaRecorder' in window)</code> 기능 감지</li>
</ul>
</li>
</ul>
</li>
<li>JS 폴리필이 꼭 필요하면 <code>lib/polyfills/*</code>로 모아서 관리
<ul>
<li>로딩은 클라이언트 진입점(예: <code>app/providers/Providers.tsx</code>)에서 조건부로 수행</li>
</ul>
</li>
</ul>
<h1><strong>이외 고려사항들 (Other Considerations) (Optional)</strong></h1>
<h3>1) 에러 처리 / 사용자 메시지 정책</h3>
<ul>
<li>전역 에러 경계: <code>app/error.tsx</code>에서 예기치 못한 런타임 에러를 표준 UI로 처리</li>
<li>API 에러는 단일 규칙으로 분류
<ul>
<li>401: 인증 만료 → refresh 1회 시도 → 실패 시 로그아웃 + <code>/login</code> 이동</li>
<li>403: 권한 부족 → 안내 메시지 + 접근 차단</li>
<li>429/5xx: 일시적 장애 → 재시도 안내(토스트) + 필요 시 retry 버튼 제공</li>
</ul>
</li>
<li>폼 오류(닉네임 중복 등)는 토스트보다 필드 헬퍼 텍스트로 우선 노출</li>
</ul>
<h3>2) 로깅 / 모니터링</h3>
<ul>
<li>민감정보(Access/Refresh Token, presigned URL, imageKey 등)는 로그/콘솔 출력 금지</li>
</ul>
<h1><strong>함께 논의하고 싶은 내용 (Open Questions) (Optional)</strong></h1>
<h1><strong>용어 정의 (Glossary) (Optional)</strong></h1>
<!-- notionvc: 00988f08-eb46-4c1c-b67b-b8c0f951eaf1 -->