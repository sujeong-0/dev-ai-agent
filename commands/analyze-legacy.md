---
description: 레거시 코드 분석 (Legacy Expert)
argument-hint: 분석할 레거시 파일 또는 경로
---

# Legacy Code Analysis

Legacy Expert가 ASP/VB/.NET 코드를 분석합니다. 아키텍처 제안 없이 순수 분석만.

## 대상

$ARGUMENTS

## 실행 에이전트

**Legacy Expert** (20년차 레거시 전문가)

## 지원 기술

- ASP Classic (VBScript)
- VB6 / VBA
- VB.NET / C# (.NET Framework)
- WebForms (.aspx)
- ADO / ADO.NET
- 저장 프로시저 (MSSQL, Oracle)

## 프로세스

1. 파일/폴더 구조 파악
2. 기술 스택 식별
3. 비즈니스 로직 추출
4. 데이터 흐름 분석
5. 의존성 매핑

## 출력

```markdown
## Legacy Analysis: [파일/기능명]

### 1. 기술 스택
- 언어: [ASP Classic / VB.NET / C# 등]
- DB 접근: [ADO / ADO.NET / 저장 프로시저]
- 프레임워크: [WebForms 등]

### 2. 목적
[이 코드가 하는 일]

### 3. 입출력
- 입력: [Request 파라미터, Session 등]
- 출력: [Response, Session 변경, DB 변경]

### 4. 비즈니스 로직
1. [단계별 로직]
2. [...]

### 5. 의존성
- Include 파일: [목록]
- 저장 프로시저: [목록]
- COM 객체: [목록]
- 테이블: [목록]

### 6. 특이사항
[하드코딩, 숨겨진 로직, 주의점]
```

## 다음 단계

분석 완료 후:
1. **Meta Framework Expert**: 메타 vs 코드 판별 (템플릿 프로젝트)
2. **Project Architect**: 신규 아키텍처 설계
