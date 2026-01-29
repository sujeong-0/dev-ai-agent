# 테스트 기준선

AI 코드 품질의 하한선을 결정합니다.
테스트 없는 코드의 허용 여부, 필수 테스트 범위를 정의합니다.

---

## 테스트 필수 여부

### 반드시 테스트 필요 ✅

| 대상 | 테스트 유형 | 사유 |
|-----|-----------|-----|
| Domain Entity | Unit Test | 비즈니스 규칙 검증 |
| UseCase | Unit Test | 핵심 로직 검증 |
| Repository (커스텀 쿼리) | Integration Test | 쿼리 정확성 |
| API Endpoint | Integration Test | 계약 검증 |
| 상태 전이 로직 | Unit Test | 모든 전이 경로 |
| 금액/수량 계산 | Unit Test | 정확성 필수 |

### 테스트 생략 가능 ⚠️

| 대상 | 조건 | 사유 |
|-----|-----|-----|
| 단순 CRUD Controller | 표준 패턴일 때 | 프레임워크가 검증 |
| DTO | Lombok 사용 시 | Getter/Builder 자동생성 |
| Config 클래스 | 설정만 있을 때 | 로직 없음 |

### 절대 생략 금지 🔴

| 대상 | 사유 |
|-----|-----|
| 결제/정산 로직 | 금전 관련 |
| 인증/인가 로직 | 보안 관련 |
| 도메인 불변식 검증 | 데이터 정합성 |

---

## 테스트 커버리지 기준

### 목표

| 영역 | 최소 커버리지 | 권장 커버리지 |
|-----|:-----------:|:-----------:|
| Domain | 80% | 90% |
| Application (UseCase) | 70% | 80% |
| Infrastructure | 50% | 60% |
| 전체 | 60% | 70% |

### 측정 제외

- Config 클래스
- DTO (Lombok 생성)
- Main 클래스

---

## 테스트 작성 규칙

### 네이밍

```java
// 패턴: [메서드명]_[시나리오]_[기대결과]
void createOrder_withValidInput_returnsOrder()
void createOrder_withZeroQuantity_throwsException()
void complete_whenAlreadyCompleted_throwsException()
```

### 구조 (Given-When-Then)

```java
@Test
void createOrder_withValidInput_returnsOrder() {
    // Given
    User user = createTestUser();
    Product product = createTestProduct();

    // When
    Order order = orderService.create(user, product, 1);

    // Then
    assertThat(order.getStatus()).isEqualTo(OrderStatus.CREATED);
    assertThat(order.getUser()).isEqualTo(user);
}
```

### 테스트 격리

```java
// ✅ 좋음: 각 테스트가 독립적
@BeforeEach
void setUp() {
    // 테스트마다 새로운 상태
}

// ❌ 나쁨: 테스트 간 상태 공유
static Order sharedOrder;  // 금지
```

---

## 테스트 유형별 가이드

### Unit Test

```java
// Mock 사용
@ExtendWith(MockitoExtension.class)
class CreateOrderUseCaseTest {
    @Mock OrderRepository orderRepository;
    @InjectMocks CreateOrderUseCase useCase;
}
```

### Integration Test

```java
// 실제 DB 사용
@SpringBootTest
@Transactional
class OrderRepositoryTest {
    @Autowired OrderRepository orderRepository;
}
```

### API Test

```java
@WebMvcTest(OrderController.class)
class OrderControllerTest {
    @Autowired MockMvc mockMvc;
    @MockBean CreateOrderUseCase useCase;
}
```

---

## 필수 테스트 시나리오

### 모든 Entity

- [ ] 생성 성공
- [ ] 생성 실패 (필수값 누락)
- [ ] 불변식 위반 시 예외

### 모든 UseCase

- [ ] 정상 케이스
- [ ] 입력 검증 실패
- [ ] 비즈니스 규칙 위반
- [ ] 리소스 없음 (404)

### 상태 전이

- [ ] 모든 허용된 전이
- [ ] 금지된 전이 시 예외

---

## AI 코드와 테스트

### AI가 코드 생성 시

1. **테스트 먼저 요청** 또는 **코드와 함께 테스트 요청**
2. 테스트 없는 코드는 리뷰에서 🔴 Must Fix

### 테스트 검증 질문 (QA Expert)

- 이 테스트가 실제 버그를 잡을 수 있나?
- 경계값은 테스트했나?
- 실패 케이스는 충분한가?
