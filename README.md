# Dev Agents Plugin

개발 워크플로우를 위한 전문 에이전트 모음.

## 에이전트 (8개)

| # | 에이전트 | 역할 | 색상 |
|---|---------|------|------|
| 1 | **Legacy Expert** | ASP/VB/.NET 코드 분석 (변경 제안 ❌) | 🟡 |
| 2 | **Java Expert** | Spring idiom, 성능, 안정성 분석 (변경 제안 ❌) | 🔵 |
| 3 | **Meta Framework Expert** | 메타 기반 변환 판별, INSERT 생성 | 🩵 |
| 4 | **Project Architect** | 설계, 기술 선택, 모듈 구조 | 🟢 |
| 5 | **QA Expert** | 질문 중심, 엣지케이스/실패 시나리오 | 🟠 |
| 6 | **Code Reviewer** | 컨벤션, 설계 일관성, 로깅/트랜잭션 | 🔴 |
| 7 | **Domain Guardian** | invariant 감시, 도메인 붕괴 방지 | 🟣 |
| 8 | **Documentation Agent** | /docs 관리, 코드-문서 동기화 | ⚪ |

## 커맨드

### 리뷰

| 커맨드 | 실행 에이전트 | 용도 |
|--------|-------------|------|
| `/review` | Code Reviewer + Domain Guardian | 일반 코드 리뷰 |
| `/full-review` | + QA Expert | PR 전 전체 리뷰 |
| `/qa` | QA Expert | 질문/시나리오 발굴 |

### 설계

| 커맨드 | 실행 에이전트 | 용도 |
|--------|-------------|------|
| `/design` | Project Architect | 아키텍처 설계 |

### 마이그레이션

| 커맨드 | 실행 에이전트 | 용도 |
|--------|-------------|------|
| `/analyze-legacy` | Legacy Expert | 레거시 코드 분석 |
| `/meta-convert` | Meta Framework Expert | 메타 변환 판별 |

### 문서

| 커맨드 | 실행 에이전트 | 용도 |
|--------|-------------|------|
| `/docs-sync` | Documentation Agent | 문서 동기화 |
| `/docs-init` | Documentation Agent | /docs 구조 초기화 |

## 사용 시나리오

### 일반 개발

```
코드 작성 → /review → 수정 → /full-review → PR
```

### 마이그레이션 (일반)

```
/analyze-legacy → /design → 구현 → /review
```

### 마이그레이션 (메타 프레임워크)

```
/analyze-legacy → /meta-convert → 메타: INSERT / 코드: /design
```

### 문서 관리

```
/docs-init (최초) → 개발 → /docs-sync (주기적)
```

## /docs 표준 구조

```
/docs
├── 00_context/       # vision, glossary, decisions (ADR)
├── 01_architecture/  # overview, modules, data-flow
├── 02_domain/        # domain-model, invariants
├── 03_api/           # rest, error-codes
├── 04_db/            # schema, migration-policy
├── 05_conventions/   # coding, logging, commit
└── 06_ai/            # claude, agents, workflows, ai-changes
```

## 프로젝트별 설정

에이전트는 전역이지만, 프로젝트 규칙은 각 프로젝트에서:

1. `CLAUDE.md` - 프로젝트 규칙
2. `/docs/02_domain/invariants.md` - Domain Guardian 참조
3. `/docs/05_conventions/*.md` - Code Reviewer 참조
4. `/docs/01_architecture/meta-framework.md` - Meta Expert 참조

## 설치 위치

```
~/.claude/plugins/local/dev-agents/
```
