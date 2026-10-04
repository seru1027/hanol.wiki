# API 명세서

> **v0.1 작성 중** · 2026-10-05
> 기준 문서: Figma `02 기능정의서` (MVP 17개). 이 명세서의 API ID는 기능정의서의 기능 ID와 같습니다.
> 다음 단계: 이 명세서를 기반으로 [[DB 설계서|DB-설계서]]를 **ERD 설계서**로 다시 정리합니다.

---

## 0. 공통 규칙

### 0-1. 기본

| 항목 | 규칙 |
|---|---|
| 기본 주소 | 모든 API는 `/api`로 시작 (프론트 화면 URL과 분리) |
| 요청·응답 형식 | JSON (`Content-Type: application/json`) |
| 인증 | 로그인하면 Access Token(30분)을 `access_token` 쿠키(HttpOnly, SameSite=Lax)로 받음. 이후 요청은 브라우저가 쿠키를 자동으로 보냄 |
| 이름 표기 | 요청·응답 JSON은 camelCase (`loginId`), DB 칼럼은 snake_case (`login_id`) |
| 요청 body | 서버는 명세에 적힌 값만 골라 받고, 나머지는 무시 |
| 시각 | UTC, ISO 8601 문자열 (`"2026-10-05T09:30:00.000Z"`). 화면이 브라우저 시간대로 바꿔 표시 |
| 글자 수 | 앞뒤 공백 제거 후 `[...str].length`(코드 포인트)로 셈. DB `VARCHAR`와 같은 기준 |

### 0-2. 응답 형식

성공·실패 모두 같은 모양으로 감쌉니다.

```json
{ "status": 201, "code": "SIGNUP_SUCCESS", "message": null, "data": { } }
```

| 필드 | 뜻 |
|---|---|
| `status` | HTTP 상태 코드와 같은 값 |
| `code` | 결과를 구분하는 영문 코드. 프론트는 이 값으로 분기하고 화면 문구를 정함 |
| `message` | 항상 `null`. 사용자에게 보일 문구는 프론트가 `code`로 결정 |
| `data` | 성공 시 결과 데이터. 결과가 없거나 실패면 `null` |

### 0-3. 코드 이름 규칙

| 상황 | 이름 | 예 |
|---|---|---|
| 성공 | `{기능}_SUCCESS` | `SIGNUP_SUCCESS` |
| 값이 없음 (없음·`null`·공백뿐) | `REQUIRED_{필드}` | `REQUIRED_LOGIN_ID` |
| 문자열이 아님 | `INVALID_{필드}_TYPE` | `INVALID_LOGIN_ID_TYPE` |
| 길이 범위 밖 | `INVALID_{필드}_LENGTH` | `INVALID_LOGIN_ID_LENGTH` |
| 허용하지 않는 문자 | `INVALID_{필드}_FORMAT` | `INVALID_LOGIN_ID_FORMAT` |
| 중복 | `{필드}_ALREADY_EXISTS` | `LOGIN_ID_ALREADY_EXISTS` |

- 입력 오류가 여러 개여도 **첫 번째 하나만** 응답합니다. 검사 순서는 명세의 body 순서이고, 필드 안에서는 위 표의 순서(REQUIRED → TYPE → LENGTH → FORMAT)입니다.
- 화면이 칸별로 문구를 띄울 수 있게 코드에 필드 이름을 넣습니다.

### 0-4. 공통 에러 코드

| status | code | 언제 |
|---|---|---|
| 401 | `UNAUTHORIZED` | 로그인이 필요한 API에 쿠키가 없거나, 토큰이 위조·만료됐거나, 토큰의 사용자가 없음 |
| 500 | `INTERNAL_SERVER_ERROR` | 서버·DB 오류 (예상하지 못한 모든 실패) |

> 조직 API의 공통 에러(PENDING 403, 비회원 404 등)는 ORG-03을 작성할 때 추가합니다.

---

## API 목록

| ID | 기능 | Method | URL | 상태 |
|---|---|---|---|---|
| AUTH-01 | 회원가입 | POST | `/api/auth/signup` | ✅ 작성 |
| AUTH-02 | 로그인 | | | 예정 |
| AUTH-03 | 내 정보 조회 | | | 예정 |
| AUTH-04 | 로그아웃 | | | 예정 |
| ORG-01 | 조직 생성 | | | 예정 |
| ORG-02 | 내 조직 목록 | | | 예정 |
| ORG-03 | 조직 조회 | | | 예정 |
| JOIN-01 | 초대 코드 발급 | | | 예정 |
| JOIN-01 | 초대 코드 조회 | | | 예정 |
| JOIN-02 | 가입 신청 | | | 예정 |
| JOIN-03 | 가입 신청 목록 | | | 예정 |
| JOIN-04 | 가입 승인 | | | 예정 |
| MEMBER-01 | 회원 목록 | | | 예정 |
| NOTICE-01 | 공지 목록 | | | 예정 |
| NOTICE-02 | 공지 상세 | | | 예정 |
| NOTICE-03 | 공지 작성 | | | 예정 |
| NOTICE-04 | 공지 수정 | | | 예정 |
| NOTICE-05 | 공지 삭제 | | | 예정 |

---

## AUTH-01. 회원가입

| Request method | url | body | 설명 |
|---|---|---|---|
| POST | `/api/auth/signup` | `loginId: String,`<br>`name: String,`<br>`password: String` | 필수: loginId, name, password. 아이디는 앞뒤 공백 제거·소문자 변환 후 검사·저장. 이름은 앞뒤 공백 제거 후 검사·저장. 비밀번호는 변환 없이 검사 후 bcrypt 해시로만 저장. 비밀번호 확인은 화면에서만 쓰고 보내지 않음. 로그인 필요 없음 |

> **검사 규칙** — 아이디: 4~20자, 영문·숫자만. 이름: 1~20자, 문자 제한 없음, 중복 허용. 비밀번호: 8~64자, 아스키 33~126번 문자만(공백·한글 불가), 필수 조합 없음.
> 아이디 중복은 미리 조회하지 않고 DB의 UNIQUE 제약 위반(1062)을 409로 바꿔 응답합니다. 같은 아이디로 동시에 가입해도 1건만 성공합니다.
> 가입해도 자동 로그인하지 않습니다(쿠키를 주지 않음). 화면은 로그인 탭으로 바꾸고 응답의 `loginId`(소문자로 바뀐 값)를 아이디 칸에 채웁니다.

> 🟡 **결정 필요 (임시값으로 작성)** — A1: 아이디·이름의 앞뒤 공백 제거 여부 · A2: 성공 응답 `data`에 무엇을 담을지

| Response status | data |
|---|---|
| 201 | `{ "status":201, "code":"SIGNUP_SUCCESS", "message":null, "data":{ "userId":1, "loginId":"kim123", "name":"김철수" } }` |
| 400 | `{ "status":400, "code":"REQUIRED_LOGIN_ID", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"INVALID_LOGIN_ID_TYPE", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"INVALID_LOGIN_ID_LENGTH", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"INVALID_LOGIN_ID_FORMAT", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"REQUIRED_NAME", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"INVALID_NAME_TYPE", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"INVALID_NAME_LENGTH", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"REQUIRED_PASSWORD", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"INVALID_PASSWORD_TYPE", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"INVALID_PASSWORD_LENGTH", "message":null, "data":null }` |
| 400 | `{ "status":400, "code":"INVALID_PASSWORD_FORMAT", "message":null, "data":null }` |
| 409 | `{ "status":409, "code":"LOGIN_ID_ALREADY_EXISTS", "message":null, "data":null }` |
| 500 | `{ "status":500, "code":"INTERNAL_SERVER_ERROR", "message":null, "data":null }` |

---

## 변경 이력

| 버전 | 날짜 | 내용 |
|---|---|---|
| v0.1 | 2026-10-05 | 공통 규칙, API 목록, AUTH-01 회원가입 |
