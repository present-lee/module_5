# TODO List

## Feature 1: 로그인/회원가입 기능

### DB (Database)
- [ ] User 모델 생성
  - [ ] 기본 필드: id, email, username, hashed_password
  - [ ] 타임스탬프: created_at, updated_at
  - [ ] 유니크 제약조건: email, username
- [ ] User CRUD 함수 구현
  - [ ] create_user (회원가입)
  - [ ] get_user_by_email (이메일로 사용자 조회)
  - [ ] get_user_by_username (사용자명으로 조회)
  - [ ] authenticate_user (인증 검증)

### BE (Backend)
- [ ] 인증 관련 유틸리티 구현
  - [ ] 비밀번호 해싱 (bcrypt)
  - [ ] JWT 토큰 생성/검증
  - [ ] 의존성: get_current_user
- [ ] Pydantic 스키마 정의
  - [ ] UserCreate (회원가입 요청)
  - [ ] UserLogin (로그인 요청)
  - [ ] UserResponse (사용자 정보 응답)
  - [ ] Token (토큰 응답)
- [ ] API 엔드포인트 구현
  - [ ] POST /api/auth/register (회원가입)
  - [ ] POST /api/auth/login (로그인)
  - [ ] GET /api/auth/me (현재 사용자 정보)
  - [ ] POST /api/auth/logout (로그아웃, optional)

### FE (Frontend)
- [ ] 회원가입 페이지
  - [ ] /signup 페이지 생성
  - [ ] 회원가입 폼 컴포넌트
  - [ ] 입력 검증 (이메일, 비밀번호 형식)
  - [ ] API 연동 (회원가입 요청)
- [ ] 로그인 페이지
  - [ ] /login 페이지 생성
  - [ ] 로그인 폼 컴포넌트
  - [ ] API 연동 (로그인 요청)
  - [ ] 토큰 저장 (localStorage/cookie)
- [ ] 인증 상태 관리
  - [ ] 전역 상태 관리 (Context API or Zustand)
  - [ ] 로그인 여부 확인
  - [ ] 보호된 라우트 구현
- [ ] 네비게이션/헤더
  - [ ] 로그인/로그아웃 버튼
  - [ ] 사용자 정보 표시

---

## 작업 순서 (권장)
1. DB: User 모델 및 CRUD 구현
2. BE: 인증 유틸리티 및 API 엔드포인트 구현
3. FE: 회원가입/로그인 페이지 및 인증 상태 관리 구현
