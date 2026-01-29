# REST API

## Base URL

```
/api/v1
```

## 인증

<!-- 인증 방식 설명 -->

## 엔드포인트

### [도메인]

#### 목록 조회

```
GET /api/v1/{resources}
```

**Query Parameters:**
| 파라미터 | 타입 | 필수 | 설명 |
|---------|-----|:----:|-----|
| | | | |

**Response:**
```json
{
  "content": [],
  "page": 0,
  "size": 20,
  "totalElements": 0
}
```

#### 단건 조회

```
GET /api/v1/{resources}/{id}
```

**Response:**
```json
{
}
```

#### 생성

```
POST /api/v1/{resources}
```

**Request:**
```json
{
}
```

**Response:** `201 Created`

#### 수정

```
PUT /api/v1/{resources}/{id}
```

#### 삭제

```
DELETE /api/v1/{resources}/{id}
```

**Response:** `204 No Content`

---

## 공통 응답

### 성공

도메인 객체 직접 반환 (Envelope 없음)

### 에러

RFC 9457 Problem Details

```json
{
  "type": "https://api.example.com/errors/not-found",
  "title": "리소스를 찾을 수 없습니다",
  "status": 404,
  "detail": "상세 메시지",
  "traceId": "abc123"
}
```
