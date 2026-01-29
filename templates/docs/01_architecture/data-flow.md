# 데이터 흐름

## 요청 처리 흐름

```mermaid
sequenceDiagram
    Client->>Controller: HTTP Request
    Controller->>UseCase: execute(request)
    UseCase->>Repository: find/save
    Repository->>DB: Query
    DB-->>Repository: Result
    Repository-->>UseCase: Entity
    UseCase-->>Controller: Response DTO
    Controller-->>Client: HTTP Response
```

## 주요 흐름

### [기능명]

```mermaid
sequenceDiagram
    participant C as Client
    participant Ctrl as Controller
    participant UC as UseCase
    participant Repo as Repository
    participant DB as Database

    C->>Ctrl: POST /api/v1/...
    Ctrl->>UC: execute()
    UC->>Repo: save()
    Repo->>DB: INSERT
    DB-->>Repo: OK
    Repo-->>UC: Entity
    UC-->>Ctrl: Response
    Ctrl-->>C: 201 Created
```

## 외부 연동

<!-- 외부 시스템과의 데이터 흐름 -->
