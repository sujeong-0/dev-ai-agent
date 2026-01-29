---
description: /docs 표준 구조 초기화 (Documentation Agent)
argument-hint: (선택) 프로젝트 이름
---

# Initialize /docs Structure

새 프로젝트에 표준 /docs 구조를 생성합니다.

## 프로젝트

$ARGUMENTS

## 실행 에이전트

**Documentation Agent**

## 생성 구조

```
/docs
├── 00_context/
│   ├── vision.md          # 프로젝트 비전
│   ├── glossary.md        # 용어 정의
│   └── decisions.md       # ADR
│
├── 01_architecture/
│   ├── overview.md        # 아키텍처 개요
│   ├── modules.md         # 모듈 구조
│   └── data-flow.md       # 데이터 흐름
│
├── 02_domain/
│   ├── domain-model.md    # 도메인 모델
│   └── invariants.md      # 불변식
│
├── 03_api/
│   ├── rest.md            # REST API
│   └── error-codes.md     # 에러 코드
│
├── 04_db/
│   ├── schema.md          # DB 스키마
│   └── migration-policy.md
│
├── 05_conventions/
│   ├── coding.md          # 코딩 컨벤션
│   ├── logging.md         # 로깅 규칙
│   └── commit.md          # 커밋 규칙
│
└── 06_ai/
    ├── claude.md          # AI 지침
    ├── agents.md          # 에이전트 목록
    ├── workflows.md       # 워크플로우
    └── ai-changes.md      # AI 변경 이력
```

## 프로세스

1. 현재 프로젝트 분석
   - 기존 README.md
   - 기존 CLAUDE.md
   - 코드 구조

2. /docs 디렉토리 생성

3. 각 파일에 기본 템플릿 + 프로젝트 정보 반영

4. 사용자 확인 요청

## 옵션

### 메타 프레임워크 프로젝트

```
/docs-init --meta
```

추가 생성:
- `/docs/01_architecture/meta-framework.md`

### 마이그레이션 프로젝트

```
/docs-init --migration
```

추가 생성:
- `/docs/07_migration/legacy-mapping.md`
- `/docs/07_migration/progress.md`
