<h1><strong>배경 (Background)</strong></h1>
<h1><strong>목표가 아닌 것 (Non-goals) (Optional)</strong></h1>
<h1><strong>설계 및 기술 자료 (Architecture and Technical Documentation)</strong></h1>
<h2>아키텍처 개요</h2>
<ul>
<li>프레임워크 : Next.js - CSR+SSR 사용, OG품질 향상, 미들웨어 사용</li>
<li>전역상태관리 : Jotai - Atom 단위로 설계하여 적은 전역상태관리에 용이, 채팅 알림에 필요</li>
<li>서버상태관리 : TanStack Query - 캐싱과 데이터 동기화를 위해 사용, 명함 정보에 필요</li>
<li>UI 컴포넌트 : Shadcn/ui - tailwind CSS와 조합이 좋으며, 공통 컴포넌트 UI에 적합</li>
<li>스타일링 : Tailwind CSS - 가벼운 번들 사이즈와 단일 목적 클래스 기반</li>
</ul>
<h2>주요 페이지</h2>
<h3><code>/login</code></h3>
<ul>
<li>기능 : 카카오 소셜 로그인</li>
<li>컴포넌트 :
<ul>
<li>카카오 로그인 버튼</li>
<li>서비스 로고</li>
<li>이용약관, 개인정보처리 방침 버튼</li>
</ul>
</li>
<li>라우팅 : /login → 카카오 로그인 버튼 → Kakao 소셜 로그인 페이지</li>
</ul>
<h3><code>/login/failure</code></h3>
<ul>
<li>기능 : 로그인 실패 시, 재시도 유도</li>
<li>컴포넌트 :
<ul>
<li>다시 로그인 하기 버튼</li>
<li>로그인 실패 메세지(card 영역)</li>
</ul>
</li>
<li>라우팅 : /login/failure → 다시 로그인 하기 버튼 → /login</li>
</ul>
<h3>OAuth 연동 URI</h3>
<p><code>/oauth/kakao/callback</code></p>
<ul>
<li>기능 : 카카오 인가 코드를 받아서 백엔드로 전달</li>
<li>라우팅:
<ul>
<li>성공 case : /oauth/kakao/callback → (인가 코드 백엔드 전송, 백엔드에서 로그인 성공) → /main으로 이동</li>
<li>실패 case :  /oauth/kakao/callback → /login/failure으로이동</li>
</ul>
</li>
</ul>
<h2>주요 컴포넌트</h2>
<h3>1. KakaoLoginButton</h3>
<ul>
<li>클릭시 카카오 OAuth 인증을 시작하는 컴포넌트</li>
</ul>
<h3><strong>props &amp; interface</strong></h3>
<pre><code class="language-tsx">interface KakaoLoginButtonProps {
  /**
   * Kakao OAuth authorization redirect URI
   * (보통 백엔드 callback)
   */
  authRedirectUri: string;

  /**
   * 로그인 실패 시 최종 이동 경로
   * (백엔드 callback에서 redirect)
   */
  failureRedirectPath?: string;
}
</code></pre>
<h3><strong>내부 이벤트</strong></h3>
<ul>
<li>버튼 클릭 시 kakao OAuth Authorization Endpoint로 이동</li>
<li>인증 완료 후 kakao는 <code>authRedirectUri</code>로 redirect</li>
<li>OAuth 결과는 백엔드 callback에서 처리
<ul>
<li>성공 시 메인 페이지로 이동</li>
<li>실패 시 로그인 실패 페이지로 redirect</li>
</ul>
</li>
</ul>
<h3><strong>에러 처리</strong></h3>
<ul>
<li>
<p>클라이언트 즉시 오류 (버튼 클릭하자마자 오류)</p>
<ul>
<li>Kakao Client ID 누락</li>
<li>Authorization URL 생성 실패</li>
</ul>
</li>
<li>
<p>인증 과정 실패</p>
<ul>
<li>사용자 인증 취소</li>
<li>인가 코드 만료</li>
<li>백엔드 통신 실패</li>
<li>서버 오류</li>
</ul>
<p>→ /login/failure 페이지에서 재로그인 유도</p>
</li>
</ul>
<h3>2. ConsentButton</h3>
<ul>
<li>로그인 페이지 내 카카오 로그인 버튼 하단에 위치</li>
<li>이용약관/개인정보처리방침 버튼 제공</li>
<li>이용약관과 개인정보처리방침 단어 자체를 클릭 가능한 링크(Underline 등)로 만들고, 클릭 시 모달(Modal)을 띄움</li>
</ul>
<h3>동작</h3>
<ul>
<li>2개의 버튼 존재, 각각의 버튼 클릭 → Modal</li>
</ul>
<h3>종류</h3>
<ol>
<li><strong>TermsModal</strong></li>
<li><strong>PrivacyModal</strong></li>
</ol>
<ul>
<li>이용약관 전문을 모달에서 표기</li>
<li>스크롤 가능한 영역 제공</li>
</ul>
<h2>상태 관리 전략</h2>

계층 | 상태 관리 도구 | 관리 내용
-- | -- | --
Server State | Next.js Cookies / Middleware | 로그인 여부(is_logged_in), 리프레시 토큰(httpOnly). 서버가 페이지를 그릴지, 리다이렉트할지 결정하는 기준.
Global State | Jotai | 액세스 토큰(Access Token), 유저 기본 정보(이름, 이메일 등). 클라이언트 로직 및 UI 분기용.
Server Cache | TanStack Query | 서버에서 가져온 도메인 데이터(명함 리스트, 채팅 내역 등). 인증 만료 시 일괄 삭제 처리.


<h3><strong>SSR &amp; Hydration 전략</strong></h3>
<ul>
<li><strong>초기 상태 결정:</strong> 최상단 컴포넌트에서 쿠키를 읽어 초기 로그인 여부를 판단하고, 이를 <code>AuthProvider</code>를 통해 클라이언트 상태(Jotai)의 초기값으로 주입함.</li>
<li><strong>깜빡임 방지(Flicker-free):</strong> 서버에서 이미 로그인 여부를 알고 있으므로, 하이드레이션 이전에도 로그인 사용자용 레이아웃을 렌더링함.</li>
</ul>
<h3><strong>클라이언트 전역 상태 (Global State)</strong></h3>
<ul>
<li><strong>라이브러리:</strong> <code>Jotai</code> (상태 관심사 분리 및 렌더링 최적화를 위해 채택)</li>
<li><strong>상태 항목 정의:</strong>
<ul>
<li><code>isAuthenticatedAtom</code>: 서버 주입 초기값을 바탕으로 한 로그인 여부.</li>
<li><code>accessTokenAtom</code>: 보안을 위해 메모리 상에서만 관리되는 JWT.</li>
<li><code>userInfoAtom</code>: 서비스 전반에서 공통으로 사용되는 사용자 프로필 객체.</li>
</ul>
</li>
<li><strong>상태 항목:</strong>
<ul>
<li><code>isAuthenticated</code>: <code>boolean</code> (서버 쿠키값을 초기값으로 가짐)</li>
<li><code>accessToken</code>: <code>string | null</code> (메모리 변수로 관리)</li>
<li><code>userInfo</code>: <code>object | null</code> (이름, 프로필 사진 등)</li>
</ul>
</li>
</ul>
<pre><code class="language-jsx">// atoms/auth.ts

// 1. 서버 쿠키에서 읽어온 초기값을 가질 수 있는 상태
export const isAuthenticatedAtom = atom&lt;boolean&gt;(false); 

// 2. 메모리에서만 관리될 토큰 (새로고침 시 날아감)
export const accessTokenAtom = atom&lt;string | null&gt;(null);

// 3. 유저 상세 정보
export const userInfoAtom = atom&lt;UserInfo | null&gt;(null);
</code></pre>
<h3><strong>인증 유지 (Silent Refresh)</strong></h3>
<ul>
<li>앱 마운트 시 클라이언트에서 <code>/api/auth/rotation</code>을 호출하여 메모리 내 <code>accessToken</code>을 최신화함.</li>
<li>갱신 실패 시 <code>isAuthenticated</code>를 <code>false</code>로 변경하고 <code>is_logged_in</code> 쿠키를 삭제함.</li>
</ul>
<h3>단계별 인증 전략</h3>
<p><strong>Layer 1: 서버 컴포넌트 (SSR 단계)</strong></p>
<ul>
<li><code>is_logged_in</code> 쿠키 존재 여부로 초기 UI 결정.</li>
<li>쿠키가 있다면 <code>isAuthenticated</code> 상태의 초기값을 <code>true</code>로 주입하거나, 로그인 유저 전용 레이아웃을 렌더링.</li>
</ul>
<p><strong>Layer 2: 미들웨어 (Middleware)</strong></p>
<ul>
<li>쿠키가 없는 유저가 <code>/mypage</code> 같은 보호된 경로에 접근하면, 클라이언트에 도달하기 전에 서버 단계에서 즉시 <code>/login</code>으로 리다이렉트</li>
</ul>
<p><strong>Layer 3: 클라이언트 컴포넌트 (Hydration 단계)</strong></p>
<ul>
<li>실제로 유효한 <code>access_token</code>을 메모리에 올리기 위해 <code>silentRefresh</code>를 수행.</li>
<li>만약 리프레시 토큰이 만료되어 <code>rotation</code> API가 실패하면, 그제서야 <code>isAuthenticated</code>를 <code>false</code>로 바꾸고 쿠키를 삭제.</li>
</ul>
<h2>API 호출 처리 방식</h2>
<h3>토큰 저장 전략</h3>
<ul>
<li><strong>Access Token</strong>:
<ul>
<li>응답으로 받아 <strong>메모리 변수 또는 Axios 인스턴스에만 저장</strong></li>
</ul>
</li>
<li><strong>Refresh Token</strong>:
<ul>
<li>서버에서 <strong>HttpOnly + Secure Cookie</strong>로 설정</li>
</ul>
</li>
</ul>
<h3>새로고침 시 재인증</h3>
<ul>
<li>Silent Refresh
<ol>
<li>새로고침</li>
<li>Access Token 소멸</li>
<li>최상단 컴포넌트의 useEffect나 TanStack Query 실행</li>
<li>서버로 “쿠키(Refresh Token) 확인해서 Access Token 다시 주세요” 요청
<ol>
<li><code>/api/auth/rotation</code> 호출</li>
</ol>
</li>
<li>서버로부터 새 토큰을 받으면 다시 메모리 저장.</li>
</ol>
</li>
</ul>
<h1><strong>이외 고려사항들 (Other Considerations) (Optional)</strong></h1>
<h1><strong>함께 논의하고 싶은 내용 (Open Questions) (Optional)</strong></h1>
<h1><strong>용어 정의 (Glossary) (Optional)</strong></h1>
<!-- notionvc: 2149ddb5-df16-41b1-b18f-46bdda3209f8 -->