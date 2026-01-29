# 코딩 컨벤션

Code Reviewer가 참조하는 코딩 규칙.
단순한 포맷이 아니라 **왜 이런 스타일을 쓰는지** 이해해야 AI가 문맥에 맞는 코드를 생성합니다.

## 네이밍

### 클래스

| 유형 | 패턴 | 예시 |
|-----|-----|-----|
| Entity | 단수 명사 | `User`, `Order` |
| UseCase | 동사+명사+UseCase | `CreateOrderUseCase` |
| Facade | 명사+Facade | `OrderFacade` |
| Controller | 명사+Controller | `OrderController` |
| DTO | 동사+명사+Request/Response | `CreateOrderRequest` |

### 메서드

| 유형 | 패턴 | 예시 |
|-----|-----|-----|
| 조회 | find, get | `findById()`, `getAll()` |
| 생성 | create | `create()` |
| 수정 | update, change | `updateStatus()` |
| 삭제 | delete, remove | `delete()` |
| 검증 | validate, check | `validateOrder()` |

### 변수

- camelCase
- 명사
- 의미 있는 이름

### boolean

- `is`, `has` 접두사 **금지**
- 동사 형태 사용: `active`, `exists()`, `canProcess()`

## Entity 규칙

```java
@Entity
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Order {
    // @Setter 금지

    // 상태 변경은 의미있는 메서드로
    public void complete() {
        this.status = OrderStatus.COMPLETED;
    }
}
```

## DTO 규칙

```java
@Getter
@Builder  // DTO에만 허용
public class CreateOrderRequest {
    // 파라미터에 @Builder 금지
}
```

## 쿼리 규칙

- JPQL 직접 작성 **금지**
- QueryDSL 또는 JPA 메서드 쿼리 사용

---

## 왜 이런 스타일을 쓰는가 (의도)

AI가 문맥을 이해하고 코드를 생성하려면 "왜"를 알아야 합니다.

### Entity에 @Setter 금지

```
목적: 도메인 무결성 보호

@Setter가 있으면:
- 누구나 아무 때나 상태 변경 가능
- 비즈니스 규칙 우회 가능
- 불변식(invariant) 깨짐

의미있는 메서드를 쓰면:
- 상태 변경에 규칙 적용 가능
- 의도가 명확함 (setStatus vs complete)
- 불변식 검증 가능
```

### boolean에 is/has 금지

```
목적: 일관성 + getter 충돌 방지

isActive 필드가 있으면:
- Lombok @Getter → isIsActive() 또는 isActive() 혼란
- Jackson 직렬화 시 "isActive" vs "active" 불일치

active 필드 + canXxx() 메서드:
- 일관된 네이밍
- 명확한 의도 ("할 수 있는지" vs "상태인지")
```

### JPQL 금지, QueryDSL 사용

```
목적: 타입 안전성 + 리팩토링 용이

JPQL 문자열:
- 컴파일 타임 검증 불가
- 필드명 변경 시 런타임 에러
- IDE 지원 약함

QueryDSL:
- 컴파일 타임 타입 체크
- 필드 리네임 시 자동 반영
- IDE 자동완성 지원
```

### 계층별 책임 분리

```
목적: 변경 영향 범위 최소화

Controller에 비즈니스 로직 있으면:
- HTTP 변경이 로직에 영향
- 테스트 어려움
- 재사용 불가

UseCase로 분리하면:
- HTTP와 무관하게 로직 테스트
- CLI, 배치에서 재사용 가능
- 변경 범위 격리
```

### Domain이 외부를 모르게

```
목적: 핵심 로직 보호

Domain이 Spring을 알면:
- 프레임워크 변경 시 도메인도 변경
- 테스트 시 Spring 컨텍스트 필요
- 비즈니스 규칙과 기술이 섞임

Domain이 순수하면:
- 프레임워크 독립적
- 빠른 단위 테스트
- 비즈니스 규칙 명확
```

### DTO에만 @Builder

```
목적: 불변 객체 + 가독성

Entity에 @Builder:
- 필수 필드 강제 어려움
- 불변식 검증 시점 모호

DTO에 @Builder:
- 테스트에서 편리
- 어떤 필드가 설정됐는지 명확
- Entity는 생성자/팩토리로 검증
```
