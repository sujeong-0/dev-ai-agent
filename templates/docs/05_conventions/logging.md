# 로깅 규칙

Code Reviewer가 참조하는 로깅 컨벤션.

## 로깅 레벨

| 레벨 | 용도 | 예시 |
|-----|-----|-----|
| ERROR | 시스템 장애, 즉시 조치 필요 | DB 연결 실패, 필수 외부 API 실패 |
| WARN | 잠재적 문제, 모니터링 필요 | 재시도 발생, 임계치 근접 |
| INFO | 주요 비즈니스 이벤트 | 주문 생성, 결제 완료 |
| DEBUG | 개발/디버깅용 | 메서드 진입/종료, 중간 값 |

## 필수 로깅 위치

### API 진입

```java
@PostMapping
public Response create(@RequestBody Request request) {
    log.info("주문 생성 요청: userId={}", request.getUserId());
    // ...
    log.info("주문 생성 완료: orderId={}", order.getId());
}
```

### 외부 시스템 호출

```java
log.info("결제 API 호출: orderId={}, amount={}", orderId, amount);
PaymentResponse response = paymentClient.pay(request);
log.info("결제 API 응답: orderId={}, status={}", orderId, response.getStatus());
```

### 예외 발생

```java
catch (Exception e) {
    log.error("주문 처리 실패: orderId={}", orderId, e);
    throw e;
}
```

## 금지 사항

- 민감 정보 로깅 금지
  - 비밀번호, 토큰, 카드번호, 주민번호 등
- 대량 데이터 로깅 금지
  - 전체 리스트 출력 X

## 포맷

```
[레벨] [시간] [traceId] [클래스] - 메시지
```

## MDC 활용

```java
MDC.put("userId", userId);
MDC.put("orderId", orderId);
```
