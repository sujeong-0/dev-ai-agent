# 모듈 구조

## 패키지 구조

```
com.example.project/
├── {도메인}/
│   ├── domain/           # Entity, Repository(interface), VO
│   ├── application/
│   │   ├── usecase/      # 단일 유스케이스
│   │   ├── facade/       # 여러 UseCase 조합
│   │   └── dto/          # Request, Response
│   └── infrastructure/   # Controller, JpaRepository
└── common/               # Config, Exception, Response
```

## 도메인 목록

| 도메인 | 패키지 | 설명 |
|-------|-------|-----|
| | | |

## 의존성 관계

```mermaid
graph LR
    A[도메인A] --> C[Common]
    B[도메인B] --> C
    A -.-> B
```

## 모듈 간 통신

<!-- 도메인 간 어떻게 통신하는지 -->
<!-- 이벤트? 직접 호출? Facade? -->

---

## 디렉토리 책임 규칙

AI 코드 생성 시 구조 붕괴를 막는 가장 강력한 장치입니다.
**이 폴더에는 어떤 코드만 들어올 수 있는지** 명확히 정의합니다.

### domain/

| 허용 ✅ | 금지 ❌ |
|--------|--------|
| Entity | Controller |
| Value Object | DTO (Request/Response) |
| Repository Interface | JPA Repository 구현체 |
| Domain Service | Spring 어노테이션 (@Service 등) |
| Domain Event | 외부 라이브러리 의존 |
| Enum | Infrastructure 의존 |

**이 레이어가 몰라야 하는 것:**
- Spring Framework
- JPA/Hibernate 구현체
- HTTP/REST 개념
- 외부 시스템

### application/usecase/

| 허용 ✅ | 금지 ❌ |
|--------|--------|
| 비즈니스 로직 조합 | Entity 직접 생성 로직 |
| Repository 호출 | HTTP 관련 코드 |
| Domain Service 호출 | 직접 DB 접근 |
| 트랜잭션 관리 | 외부 API 직접 호출 |

**이 레이어가 몰라야 하는 것:**
- HTTP Request/Response
- Controller
- 외부 시스템 상세 구현

### application/dto/

| 허용 ✅ | 금지 ❌ |
|--------|--------|
| Request DTO | 비즈니스 로직 |
| Response DTO | Entity 상속/구현 |
| Validation 어노테이션 | Repository 의존 |

### infrastructure/

| 허용 ✅ | 금지 ❌ |
|--------|--------|
| Controller | 비즈니스 로직 |
| JPA Repository 구현체 | 도메인 규칙 |
| 외부 API Client | 직접 Entity 조작 |
| Config 클래스 | |

**이 레이어만 알아야 하는 것:**
- Spring Framework
- JPA/Hibernate
- HTTP/REST
- 외부 시스템 연동

### common/

| 허용 ✅ | 금지 ❌ |
|--------|--------|
| 공통 Config | 특정 도메인 로직 |
| 공통 Exception | 특정 도메인 Entity |
| 공통 Util | 비즈니스 규칙 |
| 공통 Response 형식 | |

---

## 의존성 방향 규칙

```
Infrastructure → Application → Domain ← (의존 방향)
      ↓               ↓            ↓
  외부 세계      비즈니스 로직    핵심 규칙

❌ Domain → Application (금지)
❌ Domain → Infrastructure (금지)
❌ Application → Infrastructure (금지, 인터페이스로 역전)
```

### 위반 예시

```java
// ❌ Domain이 Infrastructure를 알면 안 됨
public class Order {
    @Autowired  // 금지!
    private EmailService emailService;
}

// ❌ Application이 Controller를 알면 안 됨
public class CreateOrderUseCase {
    private HttpServletRequest request;  // 금지!
}
```
