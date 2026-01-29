# 아키텍처 개요

## 시스템 구조

```mermaid
graph TB
    subgraph Presentation
        C[Controller]
    end

    subgraph Application
        U[UseCase]
        F[Facade]
    end

    subgraph Domain
        E[Entity]
        R[Repository Interface]
    end

    subgraph Infrastructure
        RI[Repository Impl]
        DB[(Database)]
    end

    C --> U
    C --> F
    F --> U
    U --> E
    U --> R
    RI -.implements.-> R
    RI --> DB
```

## 기술 스택

| 영역 | 기술 | 버전 |
|-----|-----|-----|
| Language | | |
| Framework | | |
| Database | | |
| Cache | | |

## 계층 구조

### Presentation (Infrastructure)
- Controller: HTTP 요청/응답 처리

### Application
- UseCase: 단일 비즈니스 로직
- Facade: 여러 UseCase 조합
- DTO: 데이터 전송 객체

### Domain
- Entity: 도메인 모델
- Repository Interface: 데이터 접근 추상화
- Value Object: 값 객체

### Infrastructure
- Repository Impl: 데이터 접근 구현
- External API Client: 외부 연동
