---
description: 전체 리뷰 (Code Reviewer + Domain Guardian + QA Expert) - PR 전 권장
argument-hint: 리뷰 대상 파일 또는 범위
---

# Full Review (PR Ready Check)

PR 올리기 전 전체 리뷰. 세 에이전트가 각자 관점에서 검토합니다.

## 대상

$ARGUMENTS

(없으면 `git diff`로 변경된 파일)

## 실행 에이전트

1. **Code Reviewer** - 컨벤션, 설계 일관성, 로깅/트랜잭션
2. **Domain Guardian** - 도메인 규칙, invariant 위반
3. **QA Expert** - 엣지 케이스, 테스트 누락 포인트

## 프로세스

1. 프로젝트 컨텍스트 확인
   - `CLAUDE.md`
   - `/docs/` 전체

2. 병렬로 세 에이전트 실행

3. 결과 통합 및 우선순위 정리

## 출력

```markdown
## Full Review Report

### 🔴 Must Fix (머지 차단)
[Code Reviewer, Domain Guardian의 Critical 이슈]

### 🟡 Should Fix (수정 권장)
[중요하지만 차단까지는 아닌 이슈]

### 🟢 Consider (개선 제안)
[하면 좋은 것들]

### ❓ Questions from QA
[QA Expert가 제기한 질문들 - 답변 필요]

### ✅ Good Points
[잘된 부분]

### Summary
| 에이전트 | 🔴 | 🟡 | 🟢 |
|---------|---|---|---|
| Code Reviewer | N | N | N |
| Domain Guardian | N | N | N |
| QA Expert | - | - | N questions |
```

## PR 가능 여부

- 🔴 Must Fix가 0개여야 PR 가능
- ❓ Questions에 답변 준비 필요
