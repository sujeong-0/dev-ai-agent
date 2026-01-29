---
description: 아키텍처 설계 (Project Architect)
argument-hint: 설계할 기능 또는 요구사항
---

# Architecture Design

Project Architect가 기술 선택, 계층 분리, 모듈 구조를 설계합니다.

## 대상

$ARGUMENTS

## 실행 에이전트

**Project Architect**

## 프로세스

1. 프로젝트 컨텍스트 확인
   - `CLAUDE.md`
   - `/docs/00_context/decisions.md`
   - `/docs/01_architecture/`

2. 요구사항 분석

3. 설계 산출물 생성
   - 아키텍처 다이어그램 (Mermaid)
   - 컴포넌트 설계
   - 데이터 흐름
   - 기술 선택 근거

4. 사용자 승인 요청

## 출력

```markdown
## Architecture Design: [기능명]

### 1. 개요
[기능 설명]

### 2. 다이어그램
[Mermaid 다이어그램]

### 3. 컴포넌트 설계
[Controller, UseCase, Entity, Repository 등]

### 4. 기술 선택
| 영역 | 선택 | 대안 | 사유 |
|-----|-----|-----|-----|

### 5. 데이터 흐름
[시퀀스 다이어그램]

### 6. 체크리스트
- [ ] CLAUDE.md 준수
- [ ] 기존 패턴 일관성
- [ ] 테스트 용이성
```

## 다음 단계

설계 승인 후:
1. Documentation Agent에게 `/docs` 업데이트 요청
2. 구현 시작
