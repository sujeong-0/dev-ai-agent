# 메타 프레임워크 구조

Meta Framework Expert가 참조하는 메타 테이블 구조.

## 개요

이 프로젝트는 메타 기반 Low-code 방식으로 화면/CRUD를 생성합니다.

```
요구사항 → DB 메타데이터 → 자동 생성 → 예외만 코드
```

## 메타 테이블 구조

### TB_SCREEN (화면 정의)

| 컬럼 | 타입 | 설명 |
|-----|-----|-----|
| SCREEN_ID | VARCHAR | PK, 화면 ID |
| SCREEN_NAME | VARCHAR | 화면명 |
| SCREEN_TYPE | VARCHAR | LIST / FORM / TREE |
| TABLE_NAME | VARCHAR | 대상 테이블 |
| DESCRIPTION | VARCHAR | 설명 |

### TB_FIELD (필드 정의)

| 컬럼 | 타입 | 설명 |
|-----|-----|-----|
| SCREEN_ID | VARCHAR | FK |
| FIELD_ID | VARCHAR | 필드 ID |
| FIELD_NAME | VARCHAR | 표시명 |
| COLUMN_NAME | VARCHAR | DB 컬럼명 |
| FIELD_TYPE | VARCHAR | TEXT / NUMBER / DATE / SELECT |
| REQUIRED_YN | CHAR(1) | 필수 여부 |
| DISPLAY_ORDER | INT | 표시 순서 |
| VALIDATION_RULE | VARCHAR | 검증 규칙 |

### TB_MENU (메뉴 구조)

| 컬럼 | 타입 | 설명 |
|-----|-----|-----|
| MENU_ID | VARCHAR | PK |
| PARENT_ID | VARCHAR | 상위 메뉴 |
| MENU_NAME | VARCHAR | 메뉴명 |
| SCREEN_ID | VARCHAR | 연결 화면 |
| DISPLAY_ORDER | INT | 표시 순서 |
| ICON | VARCHAR | 아이콘 |

### TB_CRUD_CONFIG (CRUD 설정)

| 컬럼 | 타입 | 설명 |
|-----|-----|-----|
| SCREEN_ID | VARCHAR | FK |
| CRUD_TYPE | CHAR(1) | C/R/U/D |
| ENABLED_YN | CHAR(1) | 활성화 여부 |
| AUTH_CODE | VARCHAR | 필요 권한 |

### TB_SEARCH_COND (검색 조건)

| 컬럼 | 타입 | 설명 |
|-----|-----|-----|
| SCREEN_ID | VARCHAR | FK |
| FIELD_ID | VARCHAR | 필드 ID |
| SEARCH_TYPE | VARCHAR | EQUAL / LIKE / BETWEEN / IN |
| DEFAULT_VALUE | VARCHAR | 기본값 |

## ID 체계

```
화면: SCR_[도메인]_[번호]  예: SCR_USER_001
필드: FLD_[화면]_[번호]    예: FLD_USER_001_01
메뉴: MNU_[번호]           예: MNU_001
```

## 변환 규칙

### 메타로 처리 가능

- 단순 목록 조회 (페이징, 정렬)
- 단순 상세 조회
- 단순 등록 (INSERT)
- 단순 수정 (UPDATE)
- 단순 삭제 (DELETE)
- 기본 검색 조건

### 코드로 처리 필요

- 복잡한 비즈니스 로직
- 트랜잭션 복합 처리
- 외부 시스템 연동
- 파일 업로드/다운로드
- 상태 변경 워크플로우

## INSERT 예시

```sql
-- 사용자 목록 화면
INSERT INTO TB_SCREEN (SCREEN_ID, SCREEN_NAME, SCREEN_TYPE, TABLE_NAME)
VALUES ('SCR_USER_001', '사용자 목록', 'LIST', 'TB_USER');

-- 필드 정의
INSERT INTO TB_FIELD (SCREEN_ID, FIELD_ID, FIELD_NAME, COLUMN_NAME, FIELD_TYPE, DISPLAY_ORDER)
VALUES ('SCR_USER_001', 'FLD_001', '사용자ID', 'USER_ID', 'TEXT', 1);

INSERT INTO TB_FIELD (SCREEN_ID, FIELD_ID, FIELD_NAME, COLUMN_NAME, FIELD_TYPE, DISPLAY_ORDER)
VALUES ('SCR_USER_001', 'FLD_002', '사용자명', 'USER_NAME', 'TEXT', 2);

-- CRUD 설정
INSERT INTO TB_CRUD_CONFIG (SCREEN_ID, CRUD_TYPE, ENABLED_YN)
VALUES ('SCR_USER_001', 'R', 'Y');
```
