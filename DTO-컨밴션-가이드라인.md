# 📦 DTO 네이밍 & 설계 컨벤션

## ✅ DTO 네이밍 규칙

### 📥 요청 DTO (Request DTO)

- 형식: **[행위][도메인]ReqDTO**
- 행위는 `Get`, `Search`, `Create`, `Update`, `Delete` 등 동사 기반
- 목적과 대상이 명확하도록 표현

```java
public class GetOrderReqDTO {}              // 주문 단건 조회
public class SearchOrderReqDTO {}           // 주문 목록 검색
public class CreateOrderReqDTO {}           // 주문 생성
public class UpdateOrderReqDTO {}           // 주문 수정
public class DeleteOrderReqDTO {}           // 주문 삭제
public class GetOrderByUserIdReqDTO {}      // 사용자 기준 주문 조회
```

---

### 📤 응답 DTO (Response DTO)

- 형식: **[도메인][행위]ResDTO**
- 반환되는 도메인 중심으로 명명, 결과 설명이 되도록 구성

```java
public class OrderGetResDTO {}              // 주문 단건 반환
public class OrderSearchResDTO {}           // 주문 목록 반환
public class OrderCreateResDTO {}           // 주문 생성 결과
public class OrderUpdateResDTO {}           // 주문 수정 결과
public class OrderDeleteResDTO {}           // 주문 삭제 결과
public class OrderGetByUserIdResDTO {}      // 사용자 기준 주문 결과
```

---

### 👤 역할이 분리되는 경우

- 형식: **[권한][행위][도메인]ReqDTO / ResDTO**

```java
public class AdminGetOrderReqDTO {}
public class AdminOrderSearchResDTO {}
public class CustomerOrderGetResDTO {}
```

---

## ✅ 공통 응답 Wrapper DTO

### 📦 ResDTO (공통 응답 포맷)

```java
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class ResDTO<T> {
    private Integer code;
    private String message;
    private T data;
}
```

---

### 📦 Controller 응답 예시 (GET, POST)

```java
return new ResponseEntity<>(
    ResDTO.<ResOrderGetByIdDTO>builder()
        .code(HttpStatus.OK.value())
        .message("주문 조회에 성공했습니다.")
        .data(ResOrderGetByIdDTO.of(orderEntity))
        .build(),
    HttpStatus.OK
);
```

---

### 🛠 PUT / DELETE 응답 예시

- 별도 DTO 없이 `ResDTO<Void>` 혹은 `ResDTO.builder()`만 사용

```java
return new ResponseEntity<>(
    ResDTO.builder()
        .code(HttpStatus.OK.value())
        .message("주문 수정에 성공했습니다.")
        .build(),
    HttpStatus.OK
);
```

---

## ✅ DTO 구조 설계 규칙

### 🧱 Static Inner Class 구조

- 중첩된 도메인 데이터를 표현할 때 **정적 내부 클래스** 사용
- 여러 응답 DTO에서 **동일한 구조 재사용 가능**

```java
public class ResOrderGetByIdDTO {
    private Order order;

    public static class Order {
        private Long orderId;
        private String status;
        private List<OrderLine> orderLineList;

        public static class OrderLine {
            private Long productId;
            private int count;
        }
    }
}
```

> ✔ 구조 깊이에 따라 2~3단계 정도까지만 허용, 그 이상은 DTO 분리 고려

---

### 📄 List DTO 네이밍 규칙

- 리스트를 반환하는 경우 `Table` 접미사 사용

```java
public class ResOrderTableDTO {
    private List<Order> orderList;
}
```

---

### 📄 Page DTO 네이밍 규칙

- 페이징이 필요한 경우 `PagedModel<T>` 또는 별도 `PageWrapper` 상속
- `PageImpl` 직접 상속은 지양 (불필요한 필드 출력 가능)

```java
public class ResOrderGetByUserIdDTO {
    private OrderPage orderPage;

    public static class OrderPage extends PagedModel<OrderPage.Order> {
        ...
    }
}
```

---

## ☑️ DTO 작성 체크리스트

```markdown
* [ ] 📥 요청 DTO는 [행위][도메인]ReqDTO 형식을 따랐는가?
* [ ] 📤 응답 DTO는 [도메인][행위]ResDTO 형식을 따랐는가?
* [ ] 👤 역할이 명확한 경우 [권한][행위][도메인]으로 구성했는가?
* [ ] 📦 공통 응답 포맷(ResDTO<T>)을 일관되게 사용했는가?
* [ ] 🧱 중첩 구조에는 static inner class를 적절히 사용했는가?
* [ ] 📄 리스트는 Table 접미사를, 페이지는 Page 또는 PagedModel을 사용했는가?
```