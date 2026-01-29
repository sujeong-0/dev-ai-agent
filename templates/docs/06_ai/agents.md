# 사용 가능한 에이전트

## 에이전트 목록

| 에이전트 | 역할 | 호출 방법 |
|---------|------|----------|
| Legacy Expert | ASP/VB/.NET 분석 | `/analyze-legacy` |
| Java Expert | Spring 코드 분석 | (직접 호출) |
| Meta Framework Expert | 메타 변환 판별 | `/meta-convert` |
| Project Architect | 아키텍처 설계 | `/design` |
| QA Expert | 질문/시나리오 발굴 | `/qa` |
| Code Reviewer | 코드 리뷰 | `/review` |
| Domain Guardian | 도메인 규칙 감시 | `/review` |
| Documentation Agent | 문서 관리 | `/docs-sync` |

## 커맨드

### 리뷰

```
/review [대상]       # Code Reviewer + Domain Guardian
/full-review [대상]  # + QA Expert
/qa [대상]           # QA Expert만
```

### 설계

```
/design [기능]       # Project Architect
```

### 마이그레이션

```
/analyze-legacy [파일]  # Legacy Expert
/meta-convert [기능]    # Meta Framework Expert
```

### 문서

```
/docs-init           # /docs 구조 생성
/docs-sync [영역]    # 문서 동기화
```

## 워크플로우

### 일반 개발

```
개발 → /review → 수정 → /full-review → PR
```

### 마이그레이션

```
/analyze-legacy → /meta-convert or /design → 구현 → /review
```
