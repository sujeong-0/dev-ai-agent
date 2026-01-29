---
description: 메타 프레임워크 변환 판별 및 메타데이터 생성 (Meta Framework Expert)
argument-hint: 변환할 레거시 기능 또는 분석 결과
---

# Meta Framework Conversion

Meta Framework Expert가 레거시 기능을 분석하여 메타데이터로 처리 가능한지 판별하고, 가능한 경우 INSERT 문을 생성합니다.

## 대상

$ARGUMENTS

## 실행 에이전트

**Meta Framework Expert**

## 전제 조건

1. `/docs/01_architecture/meta-framework.md` 파일 필요 (프로젝트별 메타 구조)
2. Legacy Expert 분석 결과 참조 권장

## 프로세스

1. 프로젝트 메타 구조 확인
   - `/docs/01_architecture/meta-framework.md`

2. 기능별 판별
   - 단순 CRUD → 메타
   - 복잡 로직 → 코드
   - 하이브리드 → 메타 + 코드

3. 메타 가능 항목 → INSERT 문 생성

4. 코드 필요 항목 → Project Architect에게 전달

## 출력

```markdown
## Meta Conversion: [기능명]

### 1. 판별 결과

| 항목 | 메타 | 코드 | 사유 |
|-----|:----:|:----:|-----|
| 목록 조회 | ✅ | | 단순 SELECT |
| 상세 조회 | ✅ | | 단순 SELECT |
| 등록 | ✅ | | 단순 INSERT |
| 수정 | | ✅ | 상태 변경 로직 |
| 삭제 | ✅ | | 단순 DELETE |

### 2. 메타데이터 (메타 가능 항목)

```sql
-- 화면 정의
INSERT INTO TB_SCREEN (...)
VALUES (...);

-- 필드 정의
INSERT INTO TB_FIELD (...)
VALUES (...);
```

### 3. 코드 개발 필요

| 기능 | 사유 | 복잡도 |
|-----|-----|-------|
| 상태 변경 | 워크플로우 로직 | 중 |

→ Project Architect에게 설계 요청
```

## 다음 단계

1. 메타데이터 → DB 적용
2. 코드 필요 항목 → `/design` 명령으로 설계
