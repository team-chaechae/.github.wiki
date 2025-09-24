## 1️⃣ 문제 발생 (Symptom)
- Spring Boot → FastAPI로 템플릿 생성 POST 요청 시 **422 Unprocessable Content**
- FastAPI 로그:
  - `Unsupported upgrade request.`
  - `Invalid HTTP request received.`
- Spring 예외:
  - `HttpClientErrorException$UnprocessableEntity: 422 ... "Field required"`

요컨대 **서버가 본문(body)을 못 읽었다고 판단**해 422를 반환했습니다.
