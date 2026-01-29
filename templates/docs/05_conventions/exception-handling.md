# 예외 처리 규칙

초기에 안 잡으면 AI가 제각각 구현합니다.
예외를 던질지, 감쌀지, 어떻게 처리할지 명확히 정의합니다.

---

## 예외 계층 구조

```
RuntimeException
└── BusinessException (추상)
    ├── NotFoundException
    │   ├── UserNotFoundException
    │   ├── OrderNotFoundException
    │   └── ...
    ├── InvalidRequestException
    │   ├── InvalidOrderStateException
    │   └── ...
    └── ConflictException
        ├── DuplicateEmailException
        └── ...
```

---

## 예외 유형별 처리

### 던져야 하는 경우 (Throw)

| 상황 | 예외 타입 | HTTP Status |
|-----|----------|:-----------:|
| 리소스 없음 | `{Domain}NotFoundException` | 404 |
| 잘못된 요청 | `InvalidRequestException` | 400 |
| 비즈니스 규칙 위반 | `{Domain}{Rule}Exception` | 422 |
| 권한 없음 | `AccessDeniedException` | 403 |
| 중복/충돌 | `ConflictException` | 409 |

### 감싸야 하는 경우 (Wrap)

| 상황 | 원본 예외 | 변환 |
|-----|----------|-----|
| 외부 API 실패 | `RestClientException` | `ExternalServiceException` |
| DB 제약조건 위반 | `DataIntegrityViolationException` | `ConflictException` |

### 로깅 후 재던지기

```java
try {
    externalApi.call();
} catch (Exception e) {
    log.error("외부 API 호출 실패: {}", context, e);
    throw new ExternalServiceException("결제 서비스 연동 실패", e);
}
```

---

## 예외 클래스 작성 규칙

### 기본 구조

```java
public class OrderNotFoundException extends NotFoundException {

    public OrderNotFoundException() {
        super(ErrorCode.ORDER_NOT_FOUND);
    }

    public OrderNotFoundException(Long orderId) {
        super(ErrorCode.ORDER_NOT_FOUND,
              "주문 ID " + orderId + "를 찾을 수 없습니다.");
    }
}
```

### 네이밍

```
{Domain}{Situation}Exception

예:
- OrderNotFoundException
- InvalidOrderStateException
- DuplicateEmailException
```

### 위치

```
{도메인}/domain/exception/
├── OrderNotFoundException.java
└── InvalidOrderStateException.java
```

---

## 예외 처리 위치

### Controller (GlobalExceptionHandler)

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(NotFoundException.class)
    public ProblemDetail handleNotFound(NotFoundException e) {
        return ProblemDetail.forStatusAndDetail(
            HttpStatus.NOT_FOUND,
            e.getMessage()
        );
    }
}
```

### UseCase

```java
public Order findById(Long id) {
    return orderRepository.findById(id)
        .orElseThrow(() -> new OrderNotFoundException(id));
}
```

### Domain (Entity)

```java
public void complete() {
    if (this.status == OrderStatus.COMPLETED) {
        throw new InvalidOrderStateException("이미 완료된 주문입니다.");
    }
    this.status = OrderStatus.COMPLETED;
}
```

---

## 금지 패턴

### ❌ Catch & Ignore

```java
// 절대 금지
try {
    process();
} catch (Exception e) {
    // 아무것도 안 함
}
```

### ❌ Catch & Log Only (위험한 경우)

```java
// 데이터 변경 작업에서 금지
try {
    orderRepository.save(order);
} catch (Exception e) {
    log.error("저장 실패", e);
    // 계속 진행 ← 데이터 불일치 발생
}
```

### ❌ 범용 Exception 사용

```java
// 금지
throw new Exception("뭔가 잘못됨");
throw new RuntimeException("에러");

// 대신
throw new OrderNotFoundException(orderId);
throw new InvalidOrderStateException("상세 메시지");
```

### ❌ 예외로 흐름 제어

```java
// 금지: 예외를 if문처럼 사용
try {
    findById(id);
    throw new ConflictException("이미 존재");
} catch (NotFoundException e) {
    // 없으면 생성
    create(...);
}

// 대신
if (existsById(id)) {
    throw new ConflictException("이미 존재");
}
create(...);
```

---

## 예외 메시지 규칙

### 포함해야 할 정보

```java
// ✅ 좋음: 컨텍스트 포함
throw new OrderNotFoundException(
    "주문 ID " + orderId + "를 찾을 수 없습니다. 사용자: " + userId
);

// ❌ 나쁨: 정보 부족
throw new OrderNotFoundException("주문 없음");
```

### 민감 정보 제외

```java
// ❌ 금지: 비밀번호 노출
throw new AuthException("비밀번호 '" + password + "'가 틀렸습니다");

// ✅ 좋음
throw new AuthException("인증에 실패했습니다");
```

---

## 트랜잭션과 예외

### 롤백 대상

```java
// RuntimeException → 자동 롤백
// CheckedException → 롤백 안 됨 (명시 필요)

@Transactional(rollbackFor = CustomCheckedException.class)
```

### 트랜잭션 경계에서 예외 변환

```java
@Transactional
public void process() {
    try {
        // DB 작업
    } catch (DataIntegrityViolationException e) {
        // 트랜잭션 내부에서 변환
        throw new ConflictException("중복 데이터", e);
    }
}
```
