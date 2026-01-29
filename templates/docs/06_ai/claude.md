# AI 행동 지침

이 프로젝트에서 AI(Claude)가 따라야 할 규칙.

## 기본 원칙

1. `CLAUDE.md` 규칙 우선
2. `/docs` 문서 참조
3. 기존 코드 패턴 따름

## 코드 작성 시

### 필수 확인

- [ ] Entity에 @Setter 없음
- [ ] JPQL 사용 안 함
- [ ] boolean에 is/has 접두사 없음
- [ ] 적절한 패키지 위치

### 참조 문서

- `/docs/05_conventions/coding.md`
- `/docs/02_domain/invariants.md`

## 리뷰 시

### 사용 에이전트

- `/review`: 일반 리뷰
- `/full-review`: PR 전

### 체크포인트

- Domain Guardian의 invariant 체크
- Code Reviewer의 컨벤션 체크

## 설계 시

### 사용 에이전트

- `/design`: 아키텍처 설계

### 참조 문서

- `/docs/01_architecture/overview.md`
- `/docs/00_context/decisions.md`

## 문서화 시

### 사용 에이전트

- `/docs-sync`: 동기화
- `/docs-init`: 초기 설정

### 업데이트 대상

- 새 Entity → domain-model.md
- 새 API → rest.md
- 새 결정 → decisions.md
- AI 작업 → ai-changes.md
