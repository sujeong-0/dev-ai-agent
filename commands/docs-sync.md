---
description: 문서 동기화 및 관리 (Documentation Agent)
argument-hint: 동기화할 영역 또는 작업 내용
---

# Documentation Sync

Documentation Agent가 /docs 구조를 관리하고 코드와 동기화합니다.

## 대상

$ARGUMENTS

## 실행 에이전트

**Documentation Agent**

## 작업 유형

### 1. 동기화 체크

```
/docs-sync check
```

코드와 문서 간 불일치 검사:
- 새 Entity → domain-model.md 누락?
- 새 API → rest.md 누락?
- 삭제된 기능 → 문서에 남아있음?

### 2. 특정 영역 업데이트

```
/docs-sync api          # API 문서 업데이트
/docs-sync domain       # 도메인 문서 업데이트
/docs-sync conventions  # 컨벤션 문서 업데이트
```

### 3. 결정 기록

```
/docs-sync decision "QueryDSL 도입"
```

decisions.md에 ADR 추가

### 4. AI 변경 기록

```
/docs-sync ai-change "주문 도메인 설계"
```

ai-changes.md에 변경 이력 추가

## 프로세스

1. 현재 /docs 구조 확인
2. 코드베이스 스캔
3. 불일치 항목 식별
4. 업데이트 제안 또는 직접 수정

## 출력

```markdown
## Documentation Sync Report

### 불일치 항목

| 항목 | 문서 | 코드 | 조치 |
|-----|-----|-----|-----|
| PaymentEntity | ❌ | ✅ | 추가 필요 |
| LegacyAPI | ✅ | ❌ | 삭제 필요 |

### 업데이트 내용

1. `/docs/02_domain/domain-model.md`
   - Payment 엔티티 추가

2. `/docs/03_api/rest.md`
   - Legacy API 섹션 삭제

### 신규 생성

- `/docs/02_domain/invariants.md` (없었음)
```

## /docs 초기 설정

새 프로젝트에서:

```
/docs-init
```

표준 /docs 구조 생성
