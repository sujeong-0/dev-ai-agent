---
description: QA 검토 - 질문과 시나리오 발굴 (QA Expert)
argument-hint: 검토할 기능 또는 코드
---

# QA Review

QA Expert가 엣지 케이스, 실패 시나리오, 테스트 누락 포인트를 질문 형태로 발굴합니다.

## 대상

$ARGUMENTS

## 실행 에이전트

**QA Expert**

## 핵심

**테스트 코드 작성 ❌**
**질문과 시나리오 발굴 ✅**

## 프로세스

1. 대상 코드/기능 분석

2. 질문 카테고리별 검토
   - 엣지 케이스 (경계값, null, 특수문자 등)
   - 실패 시나리오 (외부 의존성, 동시성, 리소스)
   - 테스트 누락 포인트 (비즈니스 규칙, 상태 전이, 권한)

3. 우선순위별 정리

## 출력

```markdown
## QA Review: [기능명]

### 🔴 Critical Questions (반드시 답변)

1. **[질문]**
   - 예상 영향: [문제 시]

### 🟡 High Priority Questions

1. **[질문]**

### 🟢 Nice to Clarify

1. **[질문]**

### Suggested Test Scenarios

| 시나리오 | 입력 | 예상 결과 | 우선순위 |
|---------|-----|----------|---------|
```

## 사용 시점

- 기능 구현 완료 후
- PR 전 (`/full-review`에 포함)
- 테스트 코드 작성 전
