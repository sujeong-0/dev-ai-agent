# 에러 코드

## 형식

RFC 9457 Problem Details

```json
{
  "type": "https://api.example.com/errors/{error-code}",
  "title": "에러 제목",
  "status": 400,
  "detail": "상세 설명",
  "traceId": "추적 ID"
}
```

## 공통 에러

| type | status | title | 발생 상황 |
|------|--------|-------|----------|
| validation-failed | 400 | 유효성 검증 실패 | 요청 파라미터 오류 |
| unauthorized | 401 | 인증 필요 | 토큰 없음/만료 |
| forbidden | 403 | 권한 없음 | 접근 권한 부족 |
| not-found | 404 | 리소스 없음 | 존재하지 않는 리소스 |
| internal-error | 500 | 서버 오류 | 예기치 않은 오류 |

## 도메인별 에러

### [도메인]

| type | status | title | 발생 상황 |
|------|--------|-------|----------|
| | | | |
