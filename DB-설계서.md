# DB 설계서

> ⚠️ **사전 초안 — 지금은 검토 대상이 아닙니다.**
> 진행 순서를 **API 명세서 → ERD 설계서**로 바로잡았습니다. [[API 명세서|API-명세서]]를 먼저 완성한 뒤, 이 페이지를 API 기준의 **ERD 설계서**로 다시 정리합니다. 아래 결정(D1~D7)은 그때의 출발점으로 남겨둡니다.

> **v0.1** · 2026-10-03 · MySQL 8 / InnoDB / utf8mb4
> 원본 SQL: [`server/src/db/schema.sql`](https://github.com/seru1027/35cheol/blob/main/server/src/db/schema.sql)
> 기준 문서: Figma `02 기능정의서` (MVP 17개, 기능 ID로 참조)

처음부터 완성하지 않고 초안을 올린 뒤 버전을 올려가며 고칩니다.

## 범위

| 단계 | 테이블 |
|---|---|
| **MVP (이번 버전)** | `users`, `organizations`, `memberships`, `notices` |
| 핵심 기능 | Refresh Token 저장, 멤버십 변경(거절·역할 변경·추방·탈퇴·회장 위임) — 자리만 |
| 추가 기능 | `audit_logs`, `dues`·`due_payments`, `schedules`, 새 공지 표시 — 자리만 |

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

## 공통 규칙

- **시각**: 모두 `DATETIME`, UTC로 저장합니다. 커넥션 풀이 연결마다 세션 시간대를 `+00:00`으로 맞추므로 `CURRENT_TIMESTAMP`·`NOW()`도 UTC입니다. 화면이 브라우저 시간대로 바꿔 표시합니다.
- **글자 수**: `VARCHAR(n)`의 n은 '글자' 수입니다. 서버 검증도 `[...str].length`(코드 포인트)로 세서 DB와 기준을 맞춥니다. (`'😀'.length`는 2, `[...'😀'].length`와 VARCHAR는 1)
- **조직 데이터**: 조직에 속한 테이블은 모두 `org_id`를 가지며, 조회·수정·삭제 SQL에 항상 `org_id` 조건을 겁니다 (IDOR 방어).

## 테이블

### users — 서비스 계정 (AUTH-01~03)

| 칼럼 | 타입 | 규칙 |
|---|---|---|
| id | INT UNSIGNED PK | 자동 증가 |
| login_id | VARCHAR(20) UNIQUE | 4~20자 영문·숫자, 소문자로 저장 |
| name | VARCHAR(20) | 1~20자, 중복 허용 |
| password_hash | CHAR(60) | bcrypt 해시(항상 60자) |
| created_at | DATETIME | 가입 시각 |

### organizations — 동아리 (ORG-01~03, JOIN-01·02)

| 칼럼 | 타입 | 규칙 |
|---|---|---|
| id | INT UNSIGNED PK | 자동 증가 |
| name | VARCHAR(30) | 1~30자, 중복 허용 |
| invite_code | CHAR(8) NULL UNIQUE | 8자리 대문자+숫자. NULL = 미발급, 재발급 = 덮어쓰기 |
| created_at | DATETIME | 생성 시각 |

### memberships — 소속 관계 (ORG·JOIN·MEMBER, 모든 조직 기능의 검문 ②③)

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

**기능별로 바뀌는 값**

| 기능 | role | status | requested_at | joined_at |
|---|---|---|---|---|
| ORG-01 조직 생성 | OWNER | ACTIVE | 지금 | 지금 |
| JOIN-02 가입 신청 (새 행) | NULL | PENDING | 지금 | NULL |
| JOIN-02 재신청 (기존 행) | NULL로 | PENDING으로 | 지금으로 | NULL로 |
| JOIN-04 가입 승인 | MEMBER로 | ACTIVE로 | 그대로 | 지금으로 |

**정렬 기준**

| 기능 | 정렬 |
|---|---|
| ORG-02 내 조직 목록 | `requested_at` (먼저 들어간 동아리가 앞) |
| JOIN-03 가입 신청 목록 | `requested_at` (오래된 신청 먼저) |
| MEMBER-01 회원 목록 | `role` → `joined_at` (회장 → 운영진 → 회원, 같은 역할은 가입 순). 가입일 = `joined_at` |

### notices — 공지 (NOTICE-01~05)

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

## SQL

<details>
<summary>v0.1 전체 SQL 펼치기</summary>

```sql
-- =============================================================
-- 35cheol DB 설계 v0.1
-- 범위: MVP 기능 17개 (AUTH-01~04, ORG-01~03, JOIN-01~04, MEMBER-01, NOTICE-01~05)
-- 기준: Figma 02 기능정의서, 설계 결정 D1~D7 (Wiki 'DB 설계서')
--
-- 실행: mysql -u root -p < server/src/db/schema.sql
-- 주의: 초안 단계라 실행할 때마다 테이블을 지우고 다시 만든다 (데이터도 사라짐)
--
-- 공통 규칙
--   - 시각은 모두 DATETIME, UTC로 저장한다 (D6). 커넥션 풀이 세션 시간대를 UTC로 맞춘다
--     → server/src/db/connection.js
--   - 글자 수 제한은 VARCHAR의 '글자' 기준. 서버 검증도 [...str].length로 같은 기준을 쓴다 (D7)
-- =============================================================

CREATE DATABASE IF NOT EXISTS `35cheol`
  DEFAULT CHARACTER SET utf8mb4
  DEFAULT COLLATE utf8mb4_0900_ai_ci;

USE `35cheol`;

-- 다른 테이블이 참조하는 테이블을 나중에 지운다 (만드는 순서의 반대)
DROP TABLE IF EXISTS notices;
DROP TABLE IF EXISTS memberships;
DROP TABLE IF EXISTS organizations;
DROP TABLE IF EXISTS users;


-- -------------------------------------------------------------
-- 1. users — 서비스 계정 (AUTH-01~03)
-- -------------------------------------------------------------
CREATE TABLE users (
  id            INT UNSIGNED  NOT NULL AUTO_INCREMENT,
  login_id      VARCHAR(20)   NOT NULL,  -- 4~20자 영문·숫자, 소문자로 바꿔 저장
  name          VARCHAR(20)   NOT NULL,  -- 1~20자, 중복 허용
  password_hash CHAR(60)      NOT NULL,  -- bcrypt 해시는 항상 60자. 원문 저장 금지
  created_at    DATETIME      NOT NULL DEFAULT CURRENT_TIMESTAMP,

  PRIMARY KEY (id),
  UNIQUE KEY uq_users_login_id (login_id)  -- 아이디 중복 → 409 (동시 가입도 1건만)
) ENGINE = InnoDB;


-- -------------------------------------------------------------
-- 2. organizations — 동아리 (ORG-01~03, JOIN-01·02)
-- -------------------------------------------------------------
CREATE TABLE organizations (
  id          INT UNSIGNED  NOT NULL AUTO_INCREMENT,
  name        VARCHAR(30)   NOT NULL,  -- 앞뒤 공백 제거 후 1~30자, 중복 허용
  -- D1: 조직당 1개라 칼럼으로 둔다. 만료·횟수 제한(학습용 확장)이 생기면 별도 테이블로 분리
  invite_code CHAR(8)       NULL,      -- 8자리 대문자+숫자. NULL = 아직 발급 안 함. 재발급 = 덮어쓰기
  created_at  DATETIME      NOT NULL DEFAULT CURRENT_TIMESTAMP,

  PRIMARY KEY (id),
  UNIQUE KEY uq_organizations_invite_code (invite_code)  -- 코드만으로 조직을 찾으므로 서비스 전체에서 유일. NULL끼리는 겹쳐도 됨
) ENGINE = InnoDB;


-- -------------------------------------------------------------
-- 3. memberships — 사용자와 조직의 소속 관계, 역할은 여기에 붙는다
--    (ORG-01·02·03, JOIN-02~04, MEMBER-01, 모든 조직 기능의 검문 ②③)
-- -------------------------------------------------------------
CREATE TABLE memberships (
  id           INT UNSIGNED  NOT NULL AUTO_INCREMENT,
  user_id      INT UNSIGNED  NOT NULL,
  org_id       INT UNSIGNED  NOT NULL,
  -- D2: PENDING·REJECTED는 역할 없음(NULL). 승인(JOIN-04) 때 MEMBER, 조직 생성(ORG-01) 때 OWNER
  --     재신청(JOIN-02)하면 다시 NULL로 → 이전 역할이 남아 승인 즉시 운영진이 되는 일을 막는다
  -- D3: 선언 순서 = 정렬 순서. ORDER BY role 하면 OWNER → ADMIN → MEMBER (MEMBER-01). 순서를 바꾸지 말 것
  role         ENUM('OWNER', 'ADMIN', 'MEMBER')        NULL,
  -- D4: 탈퇴·추방은 행을 지우지 않고 상태값으로 남긴다. 핵심 기능 단계에서 'LEFT', 'REMOVED' 추가 예정
  status       ENUM('PENDING', 'ACTIVE', 'REJECTED')   NOT NULL,
  -- D5: 행을 재사용하므로 시각 두 개를 따로 둔다
  requested_at DATETIME      NOT NULL DEFAULT CURRENT_TIMESTAMP,  -- 신청 시각. 재신청 때 갱신. 신청 목록(JOIN-03)·내 조직 목록(ORG-02) 정렬
  joined_at    DATETIME      NULL DEFAULT NULL,                   -- ACTIVE가 된 시각. 재신청 때 NULL로. 회원 목록 정렬·가입일(MEMBER-01)

  PRIMARY KEY (id),
  UNIQUE KEY uq_memberships_user_org (user_id, org_id),  -- 한 사람·한 조직은 1행 (재신청 시 재사용)
  KEY idx_memberships_org_status (org_id, status),        -- 신청 목록·회원 목록: WHERE org_id = ? AND status = ?

  CONSTRAINT fk_memberships_user FOREIGN KEY (user_id) REFERENCES users (id),
  CONSTRAINT fk_memberships_org  FOREIGN KEY (org_id)  REFERENCES organizations (id)
) ENGINE = InnoDB;


-- -------------------------------------------------------------
-- 4. notices — 공지 (NOTICE-01~05). 멀티테넌시를 처음 검증하는 테이블
-- -------------------------------------------------------------
CREATE TABLE notices (
  id         INT UNSIGNED  NOT NULL AUTO_INCREMENT,
  org_id     INT UNSIGNED  NOT NULL,  -- 서버가 URL의 조직 ID로 넣는다. 모든 조회·수정·삭제의 조건
  author_id  INT UNSIGNED  NOT NULL,  -- 서버가 토큰의 사용자 ID로 넣는다
  title      VARCHAR(100)  NOT NULL,  -- 앞뒤 공백 제거 후 1~100자
  body       TEXT          NOT NULL,  -- 1~5,000자 일반 텍스트, 입력 그대로 저장 (TEXT 최대 65,535바이트)
  created_at DATETIME      NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME      NULL DEFAULT NULL,  -- 수정된 적 없으면 NULL (NOTICE-02 '비움'). NOTICE-04에서 기록

  PRIMARY KEY (id),
  KEY idx_notices_org_created (org_id, created_at),  -- 공지 목록: WHERE org_id = ? ORDER BY created_at DESC

  CONSTRAINT fk_notices_org    FOREIGN KEY (org_id)    REFERENCES organizations (id),
  CONSTRAINT fk_notices_author FOREIGN KEY (author_id) REFERENCES users (id)
) ENGINE = InnoDB;


-- =============================================================
-- 이후 단계 (자리만 표시, 해당 단계에서 설계)
-- -------------------------------------------------------------
-- [핵심]   Refresh Token 저장 (AUTH-05)
-- [핵심]   거절·역할 변경·추방·탈퇴·회장 위임 (JOIN-05, MEMBER-02~05) → memberships.status에 LEFT·REMOVED 추가 (D4)
-- [추가 1] audit_logs — 감사 로그 (승인자·삭제자 기록이 여기로 넘어와 있음)
-- [추가 2] dues, due_payments — 회비 (DECIMAL, 집계)
-- [추가 3] schedules — 일정
-- [추가 4] 새 공지 표시 — 마지막 확인 시각 칼럼 (NOTICE-06)
-- =============================================================
```

</details>

## 변경 이력

| 버전 | 날짜 | 내용 |
|---|---|---|
| v0.1 | 2026-10-03 | MVP 4개 테이블, 설계 결정 D1~D7 반영 ([efbc524](https://github.com/seru1027/35cheol/commit/efbc524)) |
