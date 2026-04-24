# Error Code Matrix (Home)

## 공통 에러 응답 포맷

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| statusCode | string | `ErrorCode.code` 값 |
| message | string | `ErrorCode.message` 값 |
| data | object \| null | 에러 시 기본 `null` |

### 예시

```json
{
  "statusCode": "600-1",
  "message": "상품 정보가 없습니다.",
  "data": null
}
```

---

## 홈 API 에러코드 매트릭스

| API | HTTP | statusCode | message | 발생 조건 |
| --- | ---: | --- | --- | --- |
| `GET /api/main` | 404 | `600-1` | 상품 정보가 없습니다. | `productRepository.findTop4ByOrderByCreatedAtDesc()` 결과가 비어 있음 |

---

## 홈 서비스 내부 처리 기준

| 처리 지점 | HTTP | statusCode | message | 비고 |
| --- | ---: | --- | --- | --- |
| `HomeServiceImpl.getProducts()` | 404 | `600-1` | 상품 정보가 없습니다. | 추천 상품 섹션을 필수로 간주하고 `CustomException` 발생 |
| `HomeServiceImpl.getProductFlavorMap()` | 200 | - | - | 상품은 존재하지만 향미 노트가 없으면 상품별 `[]` 처리 |
| `HomeServiceImpl.getProductImageMap()` | 200 | - | - | 상품은 존재하지만 썸네일이 없으면 이미지 필드 `null` 처리 가능 |

---

## 필터/글로벌 fallback 매트릭스

| 처리 지점 | HTTP | statusCode | message | 비고 |
| --- | ---: | --- | --- | --- |
| `GlobalExceptionHandler` (`CustomException`) | 404 | `600-1` | 상품 정보가 없습니다. | 홈 추천 상품 없음 |

---

## 프론트 분기 권장 키

| 우선순위 | 기준 |
| --- | --- |
| 1 | `statusCode` (문자열 코드 기준 분기) |
| 2 | HTTP status (`404`/`500`) |
| 3 | `message`는 UI 표시용, 분기 기준으로는 비권장 |