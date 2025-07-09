# 📘 소개 및 실행 방법

이 문서는 PandaMarket 백엔드 프로젝트의 개요와 실행 환경, 초기 설정 방법 등을 설명합니다.

---

## 🧩 프로젝트 개요

- Node.js + Express 기반 RESTful API 서버
- TypeScript 기반 코드 구조
- Prisma ORM 사용 (PostgreSQL, MySQL 등과 연동 가능)
- 주요 도메인: 사용자, 게시글, 상품, 댓글, 이미지 업로드
- JWT 기반 인증 시스템 (Access + Refresh Token)
- 유효성 검사: Superstruct 사용

---

## 🛠 실행 방법

### 1. 의존성 설치

```bash
npm install
```

### 2. 환경 변수 파일 (.env) 작성

```env
PORT=3000
DATABASE_URL=your_database_url
JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=1h
REFRESH_TOKEN_SECRET=your_refresh_token_secret
REFRESH_TOKEN_EXPIRES_IN=7d
```

### 3. 데이터베이스 초기화

```bash
npx prisma migrate dev --name init
```

또는 기존 DB에 맞춰 적용할 경우:

```bash
npx prisma db pull
```

### 4. 개발 서버 실행

```bash
npm run dev
```

### 5. 빌드 및 실행

```bash
npm run build
npm start
```

---

## 📂 주요 디렉토리

```
src/
├── auth/         # 사용자 인증
├── articles/     # 게시글
├── products/     # 상품
├── comments/     # 댓글
├── images/       # 이미지 업로드
├── middleware/   # 인증, 유효성 검증
├── lib/          # 공통 유틸리티, prisma, jwt, error 등
└── main.ts       # 앱 진입점
```

---

## 📌 기타

- Postman API 테스트 권장
- ERD 및 상세 API 명세는 Wiki 문서를 참고하세요.
