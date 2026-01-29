# AI 워크플로우

## 일반 개발 워크플로우

```mermaid
graph LR
    A[요구사항] --> B[/design]
    B --> C[구현]
    C --> D[/review]
    D --> E{이슈?}
    E -->|Yes| C
    E -->|No| F[/full-review]
    F --> G{PR Ready?}
    G -->|Yes| H[PR]
    G -->|No| C
```

## 마이그레이션 워크플로우 (일반)

```mermaid
graph LR
    A[레거시 코드] --> B[/analyze-legacy]
    B --> C[/design]
    C --> D[구현]
    D --> E[/review]
    E --> F[PR]
```

## 마이그레이션 워크플로우 (메타 프레임워크)

```mermaid
graph LR
    A[레거시 코드] --> B[/analyze-legacy]
    B --> C[/meta-convert]
    C --> D{판별}
    D -->|메타| E[INSERT 생성]
    D -->|코드| F[/design]
    E --> G[DB 적용]
    F --> H[구현]
    G --> I[/review]
    H --> I
```

## 문서 관리 워크플로우

```mermaid
graph LR
    A[코드 변경] --> B[/docs-sync check]
    B --> C{불일치?}
    C -->|Yes| D[/docs-sync]
    C -->|No| E[완료]
    D --> E
```

## 신규 프로젝트 시작

```mermaid
graph LR
    A[프로젝트 생성] --> B[/docs-init]
    B --> C[CLAUDE.md 작성]
    C --> D[/design]
    D --> E[구현 시작]
```
