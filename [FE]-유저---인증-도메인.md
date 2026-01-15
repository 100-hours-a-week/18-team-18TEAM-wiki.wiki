# **배경 (Background)**

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## 아키텍처 개요

- 프레임워크 : Next.js - CSR+SSR 사용, OG품질 향상, 미들웨어 사용
- 전역상태관리 : Jotai - Atom 단위로 설계하여 적은 전역상태관리에 용이, 채팅 알림에 필요
- 서버상태관리 : TanStack Query - 캐싱과 데이터 동기화를 위해 사용, 명함 정보에 필요
- UI 컴포넌트 : Shadcn/ui - tailwind CSS와 조합이 좋으며, 공통 컴포넌트 UI에 적합
- 스타일링 : Tailwind CSS - 가벼운 번들 사이즈와 단일 목적 클래스 기반

## 주요 페이지

### 1. `/login`

- 기능 : 카카오 소셜 로그인
- 컴포넌트 :
    - 카카오 로그인 버튼
    - 서비스 로고
    - 이용약관, 개인정보처리 방침 버튼
- 라우팅 : /login → 카카오 로그인 버튼 → Kakao 소셜 로그인 페이지

### 2. `/login/failure`

- 기능 : 로그인 실패 시, 재시도 유도
- 컴포넌트 :
    - 다시 로그인 하기 버튼
    - 로그인 실패 메세지(card 영역)
- 라우팅 : /login/failure → 다시 로그인 하기 버튼 → /login

### OAuth 연동 URI

`/oauth/kakao/callback`

- 기능 : 카카오 인가 코드를 받아서 벡엔드로 전달
- 라우팅:
    - 성공 case : /oauth/kakao/callback → (인가 코드 백엔드 전송, 백엔드에서 로그인 성공) → /main으로 이동
    - 실패 case :  /oauth/kakao/callback → /login/failure으로이동

## 주요 컴포넌트

### 1. KakaoLoginButton

- 클릭시 카카오 OAuth 인증을 시작하는 컴포넌트

### **props & interface**

```tsx
interface KakaoLoginButtonProps {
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
```

### **내부 이벤트**

- 버튼 클릭 시 kakao OAuth Authorization Endpoint로 이동
- 인증 완료 후 kakao는 `authRedirectUri`로 redirect
- OAuth 결과는 백엔드 callback에서 처리
    - 성공 시 메인 페이지로 이동
    - 실패 시 로그인 실패 페이지로 redirect

### **에러 처리**

- 클라이언트 즉시 오류 (버튼 클릭하자마자 오류)
    - Kakao Client ID 누락
    - Authorization URL 생성 실패
- 인증 과정 실패
    - 사용자 인증 취소
    - 인가 코드 만료
    - 백엔드 통신 실패
    - 서버 오류
    
    → /login/failure 페이지에서 재로그인 유도
    

### 2. ConsentButton

- 로그인 페이지 내 카카오 로그인 버튼 하단에 위치
- 이용약관/개인정보처리방침 버튼 제공

### 동작

- 2개의 버튼 존재, 각각의 버튼 클릭 → Modal

### 종류

1. **TermsModal**
2. **PrivacyModal**
- 이용약관 전문을 모달에서 표기
- 스크롤 가능한 영역 제공