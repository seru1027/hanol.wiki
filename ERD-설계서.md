# ERD 설계서

> **v0.1** · 2026-10-06 · MySQL 8 / InnoDB / utf8mb4 · MVP 테이블 4개
> 기준 문서: [[API 명세서|API-명세서]] v0.1. 테이블마다 반영한 API ID를 적고, 제약과 SQL 조건이 어떤 응답 코드의 근거인지 연결합니다.
> 원본 SQL: [`server/src/db/schema.sql`](https://github.com/seru1027/35cheol/blob/main/server/src/db/schema.sql)

> 🚧 **작성 중** — `users`·`organizations` 재정리 완료. `memberships`·`notices`는 아직 사전 초안(DB 설계서 v0.1) 내용입니다.

---

## 0. 공통 규칙

### 0-1. 읽는 법

테이블마다 아래 순서로 적습니다.

1. **반영한 API** — 이 테이블을 읽거나 쓰는 API ID
2. **`CREATE TABLE`** — `schema.sql`과 같은 내용
3. **제약 → 응답** — `UNIQUE`·`NOT NULL`·길이 같은 DB 제약이 어느 API의 어떤 `code`의 근거인지
4. **SQL 조건 → 응답** — 제약이 아니라 `WHERE` 조건(조회 결과 0행, 바뀐 행 0개)에서 나오는 응답

### 0-2. 공통 규칙

| 항목 | 규칙 |
|---|---|
| 이름 | 테이블은 복수형 snake_case(`users`), 칼럼은 snake_case(`login_id`). API JSON은 camelCase(`loginId`) |
| ID | `INT UNSIGNED AUTO_INCREMENT` 기본 키. API의 `userId`·`orgId` 등은 이 값 |
| 제약 이름 | 기본 키 `PRIMARY KEY`, 유일 `uq_테이블_칼럼`, 인덱스 `idx_테이블_칼럼`, 외래 키 `fk_테이블_대상` |
| 시각 | 모두 `DATETIME`, UTC로 저장 (D6). 커넥션 풀이 세션 시간대를 `+00:00`으로 맞추므로 `CURRENT_TIMESTAMP`도 UTC. API는 ISO 8601 문자열로 응답 |
| 글자 수 | `VARCHAR(n)`의 n은 글자 수. 서버 검사도 `[...str].length`(코드 포인트)로 같은 기준 (D7) |
| 문자셋 | DB 기본 `utf8mb4` / `utf8mb4_0900_ai_ci`. 칼럼에 따로 적지 않으면 이 값을 물려받음 |
| 조직 데이터 | 조직에 속한 테이블은 모두 `org_id`를 가지며, 조회·수정·삭제 SQL에 항상 `org_id` 조건을 겁니다 (IDOR 방어) |
| 중복 에러 | `UNIQUE` 위반은 MySQL 에러 1062(`ER_DUP_ENTRY`). 서버는 미리 조회하지 않고 1062를 409로 바꿔 응답합니다 (동시 요청에도 1건만 성공) |
| 길이 초과 | 서버 검사가 먼저 400으로 막습니다. DB는 strict 모드라 초과 값을 잘라 저장하지 않고 에러(1406)를 냅니다 → 서버 버그이므로 500 |

---

## ERD

```mermaid
erDiagram
    users ||--o{ memberships : "소속"
    organizations ||--o{ memberships : "구성원"
    organizations ||--o{ notices : "공지"
    users ||--o{ notices : "작성"

    users {
        INT id PK
        VARCHAR login_id UK
        VARCHAR name
        CHAR password_hash
        DATETIME created_at
    }
    organizations {
        INT id PK
        VARCHAR name
        CHAR invite_code UK "NULL = 미발급"
        DATETIME created_at
    }
    memberships {
        INT id PK
        INT user_id FK
        INT org_id FK
        ENUM role "OWNER·ADMIN·MEMBER, PENDING이면 NULL"
        ENUM status "PENDING·ACTIVE·REJECTED"
        DATETIME requested_at
        DATETIME joined_at "NULL = 아직 가입 전"
    }
    notices {
        INT id PK
        INT org_id FK
        INT author_id FK
        VARCHAR title
        TEXT body
        DATETIME created_at
        DATETIME updated_at "NULL = 수정 안 됨"
    }
```

핵심은 **역할이 사용자가 아니라 `memberships`(사용자–조직 관계)에 붙는다**는 점입니다. 한 사람이 A 동아리에서는 회장, B 동아리에서는 일반 회원일 수 있습니다.

---

## 1. users 테이블

API 명세: AUTH-01(회원가입), AUTH-02(로그인), AUTH-03(내 정보 조회) 반영

```sql
CREATE TABLE users (
  id            INT UNSIGNED  NOT NULL AUTO_INCREMENT,
  login_id      VARCHAR(20)   NOT NULL,  -- 4~20자 영문·숫자. 서버가 앞뒤 공백 제거·소문자 변환 후 저장
  name          VARCHAR(20)   NOT NULL,  -- 앞뒤 공백 제거 후 1~20자, 중복 허용
  password_hash CHAR(60)      NOT NULL,  -- bcrypt 해시는 항상 60자. 원문 저장 금지
  created_at    DATETIME      NOT NULL DEFAULT CURRENT_TIMESTAMP,

  PRIMARY KEY (id),
  -- AUTH-01 409 LOGIN_ID_ALREADY_EXISTS의 근거 (동시 가입도 1건만). AUTH-02 로그인 조회도 이 인덱스를 쓴다
  -- DB 기본 콜레이션(ai_ci)이 대소문자를 구분하지 않아 소문자 변환이 빠져도 'Kim123'과 'kim123'은 중복
  CONSTRAINT uq_users_login_id UNIQUE (login_id)
) ENGINE = InnoDB;
```

**제약 → 응답**

- `login_id`: `UNIQUE` → AUTH-01 409 `LOGIN_ID_ALREADY_EXISTS`의 근거. INSERT에서 난 1062를 409로 바꿉니다. 같은 아이디로 동시에 가입해도 1건만 성공합니다.
- `login_id VARCHAR(20)`, `name VARCHAR(20)`: AUTH-01 400 `INVALID_LOGIN_ID_LENGTH`·`INVALID_NAME_LENGTH`의 상한(20자)과 같은 값. 서버가 먼저 막고, DB는 마지막 방어선입니다.
- `NOT NULL` (`login_id`, `name`, `password_hash`): `null` 저장만 막습니다. 빈 문자열 `''`은 막지 못하므로 `REQUIRED_LOGIN_ID`·`REQUIRED_NAME`(공백뿐인 값 포함)은 서버 검사가 맡습니다.
- `password_hash CHAR(60)`: 비밀번호 길이(8~64자)와 관계없이 해시는 항상 60자라 고정 길이 `CHAR`. `INVALID_PASSWORD_*` 400은 해싱 전 원문 검사라 DB와 무관합니다.

**SQL 조건 → 응답**

- AUTH-02: `SELECT id, login_id, name, password_hash FROM users WHERE login_id = ?` → 0행이면 가짜 해시로 비교한 뒤 401 `INVALID_LOGIN_ID_OR_PASSWORD`. `uq_users_login_id`가 인덱스 역할도 해서 이 조회가 빠릅니다.
- AUTH-03: `SELECT id, login_id, name FROM users WHERE id = ?` (토큰의 사용자 ID) → 0행이면 401 `UNAUTHORIZED` (토큰은 유효하지만 사용자가 없음).

**응답 필드 ↔ 칼럼** (AUTH-01·02·03 `data` 공통)

| 응답 필드 | 칼럼 |
|---|---|
| `userId` | `id` |
| `loginId` | `login_id` (소문자로 바뀐 값) |
| `name` | `name` |

- `password_hash`, `created_at`은 응답에 담지 않습니다.

**대소문자 처리**: 서버가 아이디를 **소문자로 바꿔 저장**하므로 `Kim123`과 `kim123`은 같은 값 `kim123`이 되어 UNIQUE에 걸립니다. `login_id`는 DB 기본 콜레이션(`utf8mb4_0900_ai_ci`, 대소문자 비구분)도 물려받아 비교 단계에서도 한 번 더 같은 값으로 봅니다. 화면에 원래 대소문자를 보여줄 필요가 없는 아이디라, 표시용 원본을 남기지 않고 저장값 자체를 하나로 통일했습니다.

---

## 2. organizations 테이블

API 명세: ORG-01(조직 생성), ORG-02(내 조직 목록), ORG-03(조직 조회), JOIN-01(초대 코드 발급·조회), JOIN-02(가입 신청) 반영

```sql
CREATE TABLE organizations (
  id          INT UNSIGNED  NOT NULL AUTO_INCREMENT,
  name        VARCHAR(30)   NOT NULL,  -- 앞뒤 공백 제거 후 1~30자, 중복 허용
  -- D1: 조직당 1개라 칼럼으로 둔다. 만료·횟수 제한(학습용 확장)이 생기면 별도 테이블로 분리
  -- 8자리, 대문자+숫자에서 0 O 1 I L을 뺀 31자 중 crypto로 뽑는다. NULL = 아직 발급 안 함. 재발급 = 덮어쓰기
  invite_code CHAR(8)       NULL,
  created_at  DATETIME      NOT NULL DEFAULT CURRENT_TIMESTAMP,

  PRIMARY KEY (id),
  -- 코드만으로 조직을 찾으므로(JOIN-02) 서비스 전체에서 유일. NULL끼리는 겹쳐도 된다(미발급 조직 여러 개)
  -- JOIN-01 발급에서 1062가 나면 409가 아니라 새 코드를 뽑아 다시 저장 (5번 연속 실패 → 500)
  CONSTRAINT uq_organizations_invite_code UNIQUE (invite_code)
) ENGINE = InnoDB;
```

**제약 → 응답**

- `invite_code`: `UNIQUE` → JOIN-02의 코드 조회가 **조직 하나**만 찾는 근거. 같은 코드가 두 조직에 있을 수 없으므로 404 `INVITE_CODE_NOT_FOUND`가 아니면 정확히 한 조직입니다.
- `invite_code`: `UNIQUE` 위반(1062) → JOIN-01 발급에서는 **409가 아닙니다.** 사용자가 고른 값이 아니라 서버가 뽑은 값이 다른 조직 코드와 겹친 것이므로, 새로 뽑아 다시 저장합니다. 5번 연속 겹치면 500 `INTERNAL_SERVER_ERROR`.
- `invite_code NULL` → JOIN-01 조회 200 `{ "inviteCode": null }` (미발급, 404 아님)의 근거.
- `name VARCHAR(30)` → ORG-01 400 `INVALID_ORG_NAME_LENGTH`의 상한(30자)과 같은 값.
- `name`에는 `UNIQUE`가 없음 → 이름 중복 허용(ORG-01). 그래서 ORG-01에는 409가 없고, 버튼 두 번 클릭은 프론트가 막습니다.

**SQL 조건 → 응답**

- ORG-01: 한 트랜잭션으로 `INSERT INTO organizations (name) VALUES (?)` → 새 `id`(insertId)로 `memberships`에 OWNER·ACTIVE 1행. 둘 중 하나라도 실패하면 둘 다 취소(500). 응답 `orgId` = 새 `id`.
- JOIN-01 발급: `UPDATE organizations SET invite_code = ? WHERE id = ?` → 덮어쓰므로 이전 코드는 이 순간 무효. 이미 들어온 신청(`memberships` 행)은 코드와 연결되어 있지 않아 그대로 남습니다.
- JOIN-01 조회: `SELECT invite_code FROM organizations WHERE id = ?`
- JOIN-02: `SELECT id, name FROM organizations WHERE invite_code = ?` (입력은 앞뒤 공백 제거·대문자 변환) → 0행이면 404 `INVITE_CODE_NOT_FOUND`. 재발급으로 무효가 된 코드도 여기서 0행입니다. `uq_organizations_invite_code`가 인덱스 역할을 합니다.
- ORG-02·ORG-03의 `name`은 `memberships`와 JOIN해서 읽습니다. 조직이 없거나 내가 회원이 아닐 때의 404 `ORG_NOT_FOUND`는 이 테이블이 아니라 `memberships`(멤버십 미들웨어)에서 나옵니다 → 3. memberships

**응답 필드 ↔ 칼럼**

| 응답 필드 | 칼럼 | API |
|---|---|---|
| `orgId` | `id` | ORG-01·02·03, JOIN-02 |
| `name` | `name` | ORG-02·03, JOIN-02 |
| `inviteCode` | `invite_code` | JOIN-01 |

- `created_at`은 MVP 응답에 담지 않습니다.
- 회장이 누구인지는 이 테이블에 없습니다(`owner_id` 칼럼 없음). 역할은 모두 `memberships.role`에 있습니다.

---

## 3. memberships 테이블

> ⏳ 재정리 전 — 사전 초안(DB 설계서 v0.1) 내용

| 칼럼 | 타입 | 규칙 |
|---|---|---|
| id | INT UNSIGNED PK | 가입 승인 URL에 사용 |
| user_id | FK → users | |
| org_id | FK → organizations | |
| role | ENUM NULL | OWNER·ADMIN·MEMBER. PENDING·REJECTED는 NULL |
| status | ENUM | PENDING·ACTIVE·REJECTED |
| requested_at | DATETIME | 신청 시각, 재신청 때 갱신 |
| joined_at | DATETIME NULL | ACTIVE가 된 시각, 재신청 때 NULL |

- `UNIQUE(user_id, org_id)`: 한 사람·한 조직은 1행. 재신청 시 행을 재사용
- `INDEX(org_id, status)`: 신청 목록·회원 목록 조회용

---

## 4. notices 테이블

> ⏳ 재정리 전 — 사전 초안(DB 설계서 v0.1) 내용. `body`는 `content`로 바뀔 예정 (API 명세서 NOTICE ②)

| 칼럼 | 타입 | 규칙 |
|---|---|---|
| id | INT UNSIGNED PK | |
| org_id | FK → organizations | 모든 조회·수정·삭제의 조건 (IDOR 방어) |
| author_id | FK → users | 서버가 토큰의 사용자 ID로 넣음 |
| title | VARCHAR(100) | 1~100자 |
| body | TEXT | 1~5,000자 일반 텍스트 |
| created_at | DATETIME | 작성 시각 |
| updated_at | DATETIME NULL | 수정된 적 없으면 NULL, NOTICE-04에서 기록 |

- `INDEX(org_id, created_at)`: 공지 목록(조직별 최신순)용

---

## 설계 결정

| ID | 결정 | 이유 |
|---|---|---|
| D1 | 초대 코드는 `organizations`의 칼럼 | 조직당 1개, 재발급은 덮어쓰기, 미발급은 NULL이라 칼럼 하나로 충분. 만료·횟수 제한(학습용 확장)이 생기면 별도 테이블로 분리 |
| D2 | PENDING·REJECTED의 역할은 NULL | 기능정의서상 '아직 역할 없음'. 재신청 때 이전 역할(예: 운영진)이 남아 승인 즉시 운영진이 되는 사고를 막음 |
| D3 | 역할 정렬은 ENUM 선언 순서 (`ORDER BY role`) | 칼럼 추가 없이 OWNER → ADMIN → MEMBER. 선언 순서가 곧 정렬 순서라는 숨은 규칙이라 SQL 주석으로 명시 |
| D4 | 탈퇴·추방은 행을 지우지 않고 상태값으로 | '기록이 남는 운영'이라는 핵심 가치. 핵심 기능 단계에서 status에 `LEFT`·`REMOVED` 추가 예정 |
| D5 | `requested_at` + `joined_at` 두 칼럼 | 행을 재사용하므로 신청 시각과 가입 시각이 따로 필요. 회원 목록 가입일 = `joined_at` |
| D6 | DATETIME + 세션 시간대 UTC 고정 | TIMESTAMP는 2038년 한계와 자동 시간대 변환으로 헷갈림. DATETIME은 받은 값 그대로 저장하므로 연결 시간대를 UTC로 고정하면 규칙이 하나 |
| D7 | 글자 수는 코드 포인트 기준 (`[...str].length`) | JS `length`(UTF-16)와 VARCHAR(글자)의 차이를 없애 '100자'가 화면·서버·DB에서 같은 뜻이 되게 |

---

## 이후 단계 (자리만)

| 단계 | 대상 |
|---|---|
| 핵심 | Refresh Token 저장 (AUTH-05) |
| 핵심 | 거절·역할 변경·추방·탈퇴·회장 위임 (JOIN-05, MEMBER-02~05) → `memberships.status`에 `LEFT`·`REMOVED` 추가 (D4) |
| 추가 | `audit_logs` 감사 로그 (승인자·삭제자 기록) |
| 추가 | `dues`·`due_payments` 회비 |
| 추가 | `schedules` 일정 |
| 추가 | 새 공지 표시 — 마지막 확인 시각 칼럼 (NOTICE-06) |

---

## 변경 이력

| 버전 | 날짜 | 내용 |
|---|---|---|
| v0.1 | 2026-10-06 | DB 설계서 v0.1에서 재정리. 기준 문서를 API 명세서 v0.1로 바꾸고 멘토 형식(반영 API · CREATE TABLE · 제약 → 응답)으로 작성 시작. `users`·`organizations` 완료 |
