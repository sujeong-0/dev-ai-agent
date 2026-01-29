# DB 스키마

## ERD

```mermaid
erDiagram
    TB_USER ||--o{ TB_ORDER : places
```

## 테이블

### TB_USER

| 컬럼 | 타입 | Null | 기본값 | 설명 |
|-----|-----|:----:|-------|-----|
| ID | BIGINT | N | AUTO | PK |
| | | | | |

**인덱스:**
| 이름 | 컬럼 | 유형 |
|-----|-----|-----|
| | | |

---

### TB_ORDER

| 컬럼 | 타입 | Null | 기본값 | 설명 |
|-----|-----|:----:|-------|-----|
| ID | BIGINT | N | AUTO | PK |
| | | | | |

**FK:**
| 이름 | 컬럼 | 참조 |
|-----|-----|-----|
| | | |

---

## 공통 컬럼

모든 테이블에 포함:

| 컬럼 | 타입 | 설명 |
|-----|-----|-----|
| CREATED_AT | TIMESTAMP | 생성일시 |
| UPDATED_AT | TIMESTAMP | 수정일시 |
| CREATED_BY | VARCHAR | 생성자 |
| UPDATED_BY | VARCHAR | 수정자 |
