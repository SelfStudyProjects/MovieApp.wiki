# React 영화 앱 MongoDB 연결 및 회원가입 기능 구현 트러블슈팅

이 문서는 MovieApp 컴포넌트 개발 과정에서 발생한 주요 문제점들과 그 해결책을 기록한 것입니다.

## 1. MongoDB 연결 오류

### 1.1. 증상
* `npm start` 실행 시 서버는 정상 시작되나 MongoDB Atlas 연결 실패
* 콘솔에 `MongooseServerSelectionError: Could not connect to any servers in your MongoDB Atlas cluster` 오류 출력
* IP 화이트리스트 관련 에러 메시지 표시
* 웹페이지 접속 시 `Cannot GET /` 메시지만 표시되고 React 앱이 로드되지 않음

### 1.2. 근본 원인
* **IP 화이트리스트 문제**: MongoDB Atlas의 보안 설정으로 허용되지 않은 IP에서 접근 시도
* **명령어 혼동**: `npm start`는 백엔드만 실행하므로 MongoDB 연결 실패 시 전체 프로세스가 중단됨
* **프론트엔드 미실행**: React 앱이 실행되지 않아 사용자 인터페이스가 표시되지 않음

### 1.3. 해결책
* **[MongoDB Atlas](https://cloud.mongodb.com/) 네트워크 설정**:
  * [MongoDB Atlas](https://cloud.mongodb.com/) 로그인 → "Network Access" 메뉴 접속
  * "Add IP Address" 버튼 클릭 후 "Add Current IP Address" 선택하여 현재 IP를 화이트리스트에 추가
  * 또는 개발환경에서는 `0.0.0.0/0` (모든 IP 허용) 설정 (보안 주의 필요)

* **올바른 실행 명령어 사용**:
  * `npm start` 대신 `npm run dev` 사용하여 프론트엔드와 백엔드 동시 실행
  * `concurrently` 패키지를 통해 MongoDB 연결 실패와 무관하게 React 앱은 정상 실행

## 2. 회원가입 기능 undefined 오류

### 2.1. 증상
* 회원가입 폼에서 Submit 버튼 클릭 시 브라우저에 "undefined" 알림 표시
* 콘솔에서 JavaScript 에러는 명확히 표시되지 않음
* MongoDB는 정상 연결되었으나 사용자 등록이 실행되지 않음
* 네트워크 탭에서 API 호출 자체가 실패하거나 비정상적인 데이터 전송 확인

### 2.2. 근본 원인
* **변수명 불일치**: 
  * `RegisterPage.js`의 Formik `initialValues`에서는 `lastName` (카멜케이스) 사용
  * `onSubmit` 함수에서는 `values.lastname` (소문자) 사용으로 데이터 매핑 실패
* **bcryptjs 변수명 오류**:
  * `User.js` 모델에서 `const bcrypt = require('bcryptjs')`로 변수 선언
  * 실제 함수 호출에서는 `bcryptjs.genSalt()` 사용으로 정의되지 않은 변수 참조
* **필수 파일 누락**: `auth.js` 미들웨어 파일 미생성으로 인증 관련 라우터 오류

### 2.3. 해결책
* **데이터 매핑 수정**:
  ```javascript
  // RegisterPage.js onSubmit 함수 수정
  let dataToSubmit = {
    email: values.email,
    password: values.password,
    name: values.name,
    lastname: values.lastName,  // ✅ lastName으로 수정
    image: `http://gravatar.com/avatar/${moment().unix()}?d=identicon`
  };
  ```

* **bcryptjs 함수 호출 수정**:
  ```javascript
  // User.js에서 변수명과 함수 호출 일치
  const bcrypt = require('bcryptjs');
  
  // 모든 bcryptjs.함수() → bcrypt.함수()로 변경
  bcrypt.genSalt(saltRounds, ...)
  bcrypt.hash(user.password, ...)
  bcrypt.compare(plainPassword, ...)
  ```

* **필수 미들웨어 파일 생성**:
  * `server/middleware/auth.js` 파일 생성하여 토큰 기반 인증 기능 구현
  * JWT 토큰 검증 및 사용자 정보 추출 로직 추가
