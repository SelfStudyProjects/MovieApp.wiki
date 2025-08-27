# MovieApp 프로젝트 소개 위키 페이지

## 프로젝트 구조 및 실행 환경

### 3.1. 최종 프로젝트 구조
```
react-movie-app-ko-master/
├── client/                 (React 프론트엔드)
├── server/                 (Node.js 백엔드)
│   ├── index.js           
│   ├── models/User.js
│   ├── routes/users.js
│   ├── middleware/auth.js
│   └── config/key.js
├── package.json           (통합 의존성 관리)
└── node_modules/
```

### 3.2. 실행 방법
* **개발환경**: `npm run dev` (프론트엔드 + 백엔드 동시 실행)
* **백엔드만**: `npm run backend` (nodemon 사용)
* **프론트엔드만**: `npm run frontend`
* **접속 주소**: `http://localhost:3000` (React 앱), `http://localhost:5000` (API 서버)