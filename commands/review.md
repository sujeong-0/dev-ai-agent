---
description: 코드 리뷰 (Code Reviewer + Domain Guardian)
argument-hint: 리뷰 대상 파일 또는 범위
---

# Code Review

코드 리뷰어와 도메인 가디언이 함께 리뷰합니다.

## 대상

$ARGUMENTS

(없으면 `git diff`로 변경된 파일)

## 실행 에이전트

1. **Code Reviewer** - 컨벤션, 설계 일관성, 로깅/트랜잭션
2. **Domain Guardian** - 도메인 규칙, invariant 위반

## 프로세스

1. 프로젝트 컨텍스트 확인
   - `CLAUDE.md`
   - `/docs/05_conventions/`
   - `/docs/02_domain/invariants.md`

2. 병렬로 두 에이전트 실행
   - code-reviewer: 코드 품질 관점
   - domain-guardian: 도메인 무결성 관점

3. 결과 통합
   - 🔴 Must Fix (반드시 수정)
   - 🟡 Should Fix (수정 권장)
   - 🟢 Consider (고려)

## 출력

```markdown
## Code Review Report

### From Code Reviewer
[컨벤션, 설계, 로깅/트랜잭션 이슈]

### From Domain Guardian
[도메인 규칙 위반, invariant 이슈]

### Summary
| 심각도 | 개수 |
|-------|-----|
| 🔴 Must Fix | N |
| 🟡 Should Fix | N |
| 🟢 Consider | N |
```
