# 도메인 모델

## 엔티티 관계도

```mermaid
erDiagram
    User ||--o{ Order : places
    Order ||--|{ OrderItem : contains
    OrderItem }o--|| Product : references
```

## 엔티티 목록

### User

| 필드 | 타입 | 설명 | 제약 |
|-----|-----|-----|-----|
| id | Long | PK | |
| | | | |

### Order

| 필드 | 타입 | 설명 | 제약 |
|-----|-----|-----|-----|
| id | Long | PK | |
| | | | |

## Value Objects

### [VO명]

| 필드 | 타입 | 설명 |
|-----|-----|-----|
| | | |

## Enum

### [Enum명]

| 값 | 설명 |
|---|-----|
| | |
