# 커밋 메시지 규칙

## 형식

```
<type>: <subject>

<body>

<footer>
```

## Type

| Type | 설명 |
|-----|-----|
| feat | 새 기능 |
| fix | 버그 수정 |
| refactor | 리팩토링 (기능 변경 없음) |
| docs | 문서 |
| test | 테스트 |
| chore | 빌드, 설정 등 |

## Subject

- 50자 이내
- 명령문 형태 (Add, Fix, Update...)
- 마침표 없음

## 예시

```
feat: 주문 생성 API 추가

- POST /api/v1/orders 엔드포인트
- 재고 검증 로직 포함

Closes #123
```

## 금지

- `WIP`, `fix`, `update` 같은 모호한 메시지
- 여러 기능을 하나의 커밋에
