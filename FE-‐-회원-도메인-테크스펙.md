<h1><strong>배경 (Background)</strong></h1>
<h3>프로젝트 목표(Objective)</h3>
<ul>
<li>카카오 소셜 로그인 제공
<ul>
<li>카카오 OAuth 기반으로 사용자가 최소 단계로 로그인/회원가입을 완료할 수 있도록 한다.</li>
<li>최초 로그인 시 필요한 사용자 식별 정보를 안전하게 수집·저장하고, 이후 재로그인은 동일 계정으로 일관되게 처리한다.</li>
</ul>
</li>
<li>세션(인증 상태) 일관성 보장
<ul>
<li>로그인 성공 시 프론트 전역에서 “로그인 상태”가 즉시 반영되도록 한다.</li>
<li>토큰 기반 인증 수단을 공통 정책에 맞게 관리하고, 만료/갱신/재인증 흐름을 명확히 한다.</li>
<li>보호된 화면은 인증 여부에 따라 접근 제어를 적용한다.</li>
</ul>
</li>
<li>안전하고 예측 가능한 로그아웃
<ul>
<li>로그아웃 이후 UI/라우팅 상태가 깨지지 않도록 표준 동작을 보장한다.</li>
</ul>
</li>
<li>프로필 변경 기능 제공
<ul>
<li>사용자가 자신의 프로필 정보(닉네임, 프로필 이미지)를 수정할 수 있게 한다.</li>
<li>변경 사항은 서버와 동기화되며, 성공/실패/로딩 상태를 일관된 UX로 제공한다.</li>
<li>수정 후 관련 화면(프로필 대시보드, 마이페이지)에 즉시 반영되도록 캐시/상태를 갱신한다.</li>
</ul>
</li>
</ul>
<h1><strong>목표가 아닌 것 (Non-goals) (Optional)</strong></h1>
<p>&lt;aside&gt;
💡</p>
<p><strong>🤔 이 섹션은 왜 필요한가요?</strong></p>
<ul>
<li>
<p>프로젝트의 범위를 명확히 합니다. &quot;이번에는 여기까지 한다&quot;를 정의하여, 관련 있지만 이번 범위에 포함되지 않는 내용을 명시합니다.</p>
</li>
<li>
<p>프로젝트가 불필요하게 커지는 것을 방지하고, 핵심 목표에 집중하도록 돕습니다.
&lt;/aside&gt;</p>
</li>
<li>
<p>카카오 외 소셜 로그인 지원</p>
<ul>
<li>Google/Apple/Naver 등 다른 소셜 로그인 추가는 포함하지 않는다.(향후 추가 가능)</li>
</ul>
</li>
<li>
<p>이메일/비밀번호 기반 회원가입·로그인</p>
<ul>
<li>자체 계정(로컬 계정) 생성, 비밀번호 재설정/변경, 이메일 인증 등은 범위에서 제외한다.</li>
</ul>
</li>
<li>
<p>프로필 확장 기능 전반</p>
<ul>
<li>프로필 변경은 기본 정보(예: 닉네임, 소개, 프로필 이미지 등) 수준으로 제한하며, 배경 이미지/꾸미기/프로필 히스토리/프로필 방문자 분석 등 확장 기능은 포함하지 않는다.</li>
</ul>
</li>
<li>
<p>멀티 디바이스 동기화/세션 관리 고도화</p>
<ul>
<li>모든 기기 로그아웃, 세션 목록/강제 로그아웃, 동시 로그인 제한 등 고도화된 세션 관리 기능은 포함하지 않는다.</li>
</ul>
</li>
<li>
<p>계정 연동/병합</p>
<ul>
<li>동일 사용자가 여러 로그인 수단을 하나의 계정으로 연결하거나(연동), 중복 계정 병합 처리 로직은 포함하지 않는다.</li>
</ul>
</li>
</ul>
<h1><strong>설계 및 기술 자료 (Architecture and Technical Documentation)</strong></h1>
<p>&lt;aside&gt;
💡</p>
<p><strong>🤔 이 섹션은 왜 필요한가요?</strong></p>
<ul>
<li>프론트엔드 구현을 위한 구체적인 기술 계획과 구조를 설명합니다.</li>
<li>주요 페이지/컴포넌트 구조, 상태 관리 전략, 컴포넌트 설계, API 연동 방식, 비동기처리, SSR 적용범위 등을 명시하여 개발의 방향성을 제시하고 코드의 일관성을 유지합니다.
&lt;/aside&gt;</li>
</ul>
<h3>API</h3>

기능 | Method | EndPoint | Request | Response | 비고
-- | -- | -- | -- | -- | --
카카오 로그인 | POST | /auth/kakao/login | { code } | { message, data: { accessToken, refreshToken, accessTokenExpiressIn, refreshTokenExpriesIn, user: { id, nickname, profileImageUrl, level, totalCardCount, consecutiveDays, winCount, isNewUser}}} |  
토큰 재발급 | POST | /auth/token/refresh | { refreshToken } | { message, data: { accessToken, accessTokenExpriresIn, refreshToken }} |  
로그아웃 | POST | /auth/logout | { refreshToken } | { message, data } |  
내 정보 조회 | GET | /users/me |   | { message, data: { id, nickname, profileImageUrl, level, totalCardCount, consecutiveDays, winCount, nextLevelCardCount }} |  
닉네임 중복 확인 | GET | /users/me/nickname/check?nickname={nickname} |   | { message, data: { available }} |  
내 정보 수정(닉네임) | PATCH | /users/me | { nickname } | { message, data: { id, nickname, profileImageUrl, updatedAt }} |  
프로필 이미지 업로드 URL 발급 | POST | /users/me/profile-image/upload-url | { contentType, fileSize } | { message, data: { uploadUrl, imageKey, expiresIn }} |  
프로필 이미지 업로드 완료 | PATCH | /users/me/profile-image | { imageKey } | { message, data: { profileImageUrl }} |  


<h3>주요 페이지/컴포넌트 구조</h3>
<p><strong>페이지(Pages):</strong></p>
<ul>
<li><strong><code>/login</code>: 로그인 페이지</strong>
<ul>
<li>주요 기능: 카카오 소셜 로그인 진행</li>
<li>사용 컴포넌트:
<ul>
<li><code>KakaoLoginButton</code> (카카오 소셜 로그인 버튼)</li>
</ul>
</li>
<li>라우팅:
<ul>
<li><code>/login</code> → 사용자가 카카오로 로그인하기 클릭 시 → 로그인 or 회원가입 → <code>/main</code></li>
</ul>
</li>
</ul>
</li>
<li><strong><code>/oauth/kakao/callback</code> : 카카오 OAuth 콜백 처리 페이지</strong>
<ul>
<li>주요 기능: 카카오 인증 코드로 로그인/회원가입 후 메인 페이지로 라우팅</li>
<li>사용 컴포넌트:</li>
<li>데이터 로딩 시점: 페이지 진입 시 Query Parameter의 code를 사용하여 POST <code>/auth/kakao/login</code> API 호출</li>
</ul>
</li>
<li><strong><code>/mypage</code>: 마이 페이지</strong>
<ul>
<li>주요 기능:
<ul>
<li>프로필 대시보드</li>
<li>학습 목록 보기
<ul>
<li>이어서 학습하기</li>
<li>학습 목록 필터링</li>
<li>학습 카드 삭제</li>
</ul>
</li>
<li>대결 목록 보기</li>
</ul>
</li>
<li>사용 컴포넌트:
<ul>
<li><code>Header</code></li>
<li><code>SettingsButton</code></li>
<li><code>ProfileDashboard</code></li>
<li><code>LevelUpCardList</code></li>
<li><code>PvPCardList</code></li>
<li><code>FilterBottomSheet</code></li>
</ul>
</li>
<li>데이터 로딩 시점: 페이지 진입 시 GET <code>/users/me</code> API 호출</li>
</ul>
</li>
</ul>
<p><strong>주요 컴포넌트(Components):</strong></p>
<ul>
<li><strong><code>KaKaoLoginButton</code> : 카카오 로그인하기 버튼</strong>
<ul>
<li>역할: 카카오 소셜 로그인</li>
<li>디자인 시안: 카카오 제공 로그인 버튼</li>
</ul>
</li>
<li><strong><code>SettingsButton</code> : 설정창 버튼</strong>
<ul>
<li>역할: 설정창 모달 오픈</li>
<li>디자인 시안: 햄버거 버튼</li>
</ul>
</li>
<li><strong><code>SettinsModal</code> : 설정창 모달</strong>
<ul>
<li>역할: 프로필 변경, 도움말, 로그아웃 기능 제공 모달 컴포넌트</li>
<li>디자인 시안: 프로필 변경, 도움말, 로그아웃 버튼을 제공하는 모달 레이아웃</li>
</ul>
</li>
<li><strong><code>ProfileEditModal</code> : 프로필 변경하기 모달</strong>
<ul>
<li>역할: 프로필 이미지 및 닉네임 변경 기능 제공</li>
<li>디자인 시안: 프로필 이미지 input, 닉네임 input, 프로필 변경하기 버튼을 제공하는 모달 레이아웃</li>
<li>데이터 로딩 시점:
<ul>
<li>닉네임 변경 시 닉네임 중복 확인을 위해 GET <code>/users/me/nickname/check?nickname={nickname}</code> API 호출</li>
<li>닉네임 변경 시 PATCH <code>/users/me</code> API 호출</li>
<li>프로필 이미지 업로드 시 URL 발급을 위해 POST <code>/users/me/profile-image/upload-url</code> API 호출</li>
<li>프로필 이미지 완료 시 프로필 이미지 키 전송을 위해 PATCH <code>/users/me/profile-image</code> API 호출</li>
</ul>
</li>
</ul>
</li>
<li><strong><code>ProfileImageUpload</code> : 프로필 이미지 변경</strong>
<ul>
<li>역할: 프로필 이미지 S3 업로드</li>
<li>디자인 시안: 프로필 이미지 input</li>
</ul>
</li>
<li><strong><code>LogoutButton</code>: 로그아웃 버튼</strong>
<ul>
<li>역할: 사용자 로그아웃</li>
</ul>
</li>
<li><strong><code>PvPConsent</code>: PvP 약관동의 모달</strong>
<ul>
<li>역할: PvP 모드 약관동의 진행</li>
<li>데이터 로딩 시점:
<ul>
<li>PvP 동의 상태 확인을 위해 GET <code>/pvp/consent</code> API 호출</li>
<li>PvP 동의 처리를 위해 POST <code>/pvp/consent</code> API 호출</li>
</ul>
</li>
</ul>
</li>
<li><strong><code>Profile</code>: 프로필 표시</strong>
<ul>
<li>역할: PvP 모드, 챌린지 모드 진행 시 프로필 표시</li>
<li>디자인 시안: 프로필 이미지, 닉네임 구성</li>
</ul>
</li>
<li><strong><code>ProfileDashboard</code>: 프로필 대시보드</strong>
<ul>
<li>역할: 메인 페이지, 마이페이지 프로필 대시보드 표시 / 클릭 시 마이 페이지로 라우팅</li>
<li>디자인 시안(v3):
<ul>
<li>프로필 이미지, 닉네임, 카드 수, 승리 횟수, 레벨 표시</li>
</ul>
</li>
</ul>
</li>
<li><strong><code>LevelUpModal</code> : 레벨업 모달</strong>
<ul>
<li>역할: 레벨업 알림 및 다음 레벨까지 남은 카드 개수 표시</li>
<li>
<h2>데이터 로딩 시점:</h2>
</li>
</ul>
</li>
</ul>
<h1><strong>이외 고려사항들 (Other Considerations) (Optional)</strong></h1>
<p>&lt;aside&gt;
💡</p>
<p><strong>🤔 이 섹션은 왜 필요한가요?</strong></p>
<ul>
<li>프론트엔드 개발 시 특별히 신경 써야 할 비기능적 요구사항이나 협업 관련 내용을 다룹니다.</li>
<li>테스트 전략, UI 일관성 유지 방안, 에러 처리 정책, 로깅/모니터링 계획 등을 포함할 수 있습니다.
&lt;/aside&gt;</li>
</ul>
<h3>인증/세션 정책</h3>
<ul>
<li>인증은 <strong>AccessToken + RefreshToken 기반</strong>으로 처리한다.</li>
<li>AccessToken 만료 시에는 <strong><code>/auth/token/refresh</code>로 재발급</strong> 후 기존 요청을 1회 재시도한다.</li>
<li>RefreshToken 만료 또는 재발급 실패 시 사용자를 <strong>로그아웃 처리</strong>하고 <code>/login</code>으로 이동한다.</li>
<li>로그아웃 시에는 서버에 <code>/auth/logout</code>을 호출한 뒤, 클라이언트 저장소의 토큰과 사용자 캐시를 정리한다.</li>
</ul>
<h3>토큰 저장 위치(정책 필요)</h3>
<ul>
<li>토큰 저장 위치: <code>[예: httpOnly 쿠키 / localStorage / sessionStorage / 메모리]</code></li>
<li>저장 위치에 따라 XSS/CSRF 방어 전략을 따른다(민감정보 로깅 금지 포함).</li>
</ul>
<h3>에러 처리 정책</h3>
<ul>
<li>API 에러는 <code>Toast</code>로 1차 안내하고, 폼 입력 관련 오류(닉네임 중복 등)는 <strong>헬퍼 텍스트</strong>로 표현한다.</li>
<li>네트워크 오류/타임아웃은 사용자에게 재시도 안내를 제공한다.</li>
<li>401/403은 인증 만료/권한 부족으로 분류하여 표준 메시지로 처리한다.</li>
</ul>
<h3>프로필 이미지 업로드 정책(S3 presigned URL)</h3>
<ul>
<li>업로드 URL 발급 시 <code>contentType</code>, <code>fileSize</code>를 검증한다.
<ul>
<li>허용 확장자/형식: <code>[예: jpg/png/webp]</code></li>
<li>최대 용량: <code>[5MB]</code></li>
</ul>
</li>
<li>업로드 순서(표준 플로우)
<ol>
<li><code>POST /users/me/profile-image/upload-url</code>로 <code>uploadUrl</code> 발급</li>
<li><code>uploadUrl</code>에 PUT 업로드</li>
<li><code>PATCH /users/me/profile-image</code>로 <code>imageKey</code> 전달하여 서버에 최종 반영</li>
</ol>
</li>
</ul>
<h3>캐시/상태 일관성(로그아웃 포함)</h3>
<ul>
<li>로그아웃 시 사용자 관련 캐시를 반드시 제거하여 <strong>이전 사용자 데이터 노출을 방지</strong>한다.</li>
</ul>
<h3>보안/로깅</h3>
<ul>
<li>Access/Refresh Token, presigned URL, imageKey 등 민감정보는 <strong>콘솔/로그에 출력하지 않는다.</strong></li>
</ul>
<h1><strong>함께 논의하고 싶은 내용 (Open Questions) (Optional)</strong></h1>
<p>&lt;aside&gt;
💡</p>
<p><strong>🤔 이 섹션은 왜 필요한가요?</strong></p>
<ul>
<li>
<p>프론트엔드 개발 중 발생하는 기술적/정책적 질문이나 다른 팀(백엔드, 기획, 디자인)과의 협의가 필요한 사항을 명시합니다.</p>
</li>
<li>
<p>구현 전에 불확실한 부분을 해소하고 의사결정을 돕습니다.
&lt;/aside&gt;</p>
</li>
<li>
<p><strong>토큰 재발급 재시도 규칙</strong></p>
<ul>
<li>access token 만료 시 refresh를 먼저 시도하고, 원 요청을 1회 재시도하는 정책으로 갈까요?</li>
<li>refresh 실패 시 즉시 로그아웃 처리하는가, 재로그인 유도만 하는가?</li>
</ul>
</li>
<li>
<p><strong>API 응답 필드명 확정</strong></p>
<ul>
<li><code>expiresIn</code> 등의 필드명이 camelCase로 확정인가요?</li>
<li>현재 문서에 오타로 보이는 필드명(<code>Expriesln</code> 등)은 실제 스펙인지 확인 필요</li>
</ul>
</li>
<li>
<p><strong>닉네임 정책</strong></p>
<ul>
<li>닉네임 허용 범위(최소/최대 길이, 허용 문자, 공백 허용 여부)는?</li>
<li>중복 확인은 입력 중 디바운스로 할지, 버튼 클릭으로만 할지?</li>
</ul>
</li>
<li>
<p><strong>프로필 이미지 정책</strong></p>
<ul>
<li>최대 업로드 용량/허용 이미지 포맷은?</li>
<li>이미지 업로드 실패 시 재시도 UX는?</li>
</ul>
</li>
</ul>
<h1><strong>용어 정의 (Glossary) (Optional)</strong></h1>
<p>&lt;aside&gt;
💡</p>
<p><strong>🤔 이 섹션은 왜 필요한가요?</strong></p>
<p>&lt;/aside&gt;</p>
<ul>
<li><strong>OAuth Code</strong>: 카카오 인증 후 콜백 URL로 전달되는 1회성 인증 코드</li>
<li><strong>Access Token</strong>: API 요청 시 인증을 위해 사용하는 토큰</li>
<li><strong>Refresh Token</strong>: Access Token 만료 시 재발급을 위해 사용하는 토큰</li>
<li><strong>Token Refresh(토큰 재발급)</strong>: 만료된 Access Token을 Refresh Token으로 갱신하는 과정</li>
<li><strong>Presigned URL</strong>: S3에 직접 업로드할 수 있도록 서버가 발급하는 임시 업로드 URL</li>
</ul>
<!-- notionvc: 2538603c-fd18-4a6e-87e6-edb5f511153b -->