# 🧑‍💻 코드 컨벤션 가이드라인

## ✅ 기본 스타일 규칙

### 🐫 함수명 / 변수명은 **카멜케이스(CamelCase)** 사용

```java
int userId;
String userNickname;
void sendRequestToServer() { ... }
```

---

### 💬 **주석은 해당 구문의 들여쓰기에 맞춰 작성**

```java
public void process() {
    // 적절한 위치에 주석 작성
    String name = "ChatGPT";
}
```

---

### ➕ **연산자 사이에는 공백 추가**

```java
a+b*c    // ❌ Bad
a + b * c // ✅ Good
```

---

### 📚 **콤마 뒤에는 반드시 공백 삽입**

```java
int[] nums = {1,2,3};    // ❌
int[] nums = {1, 2, 3};  // ✅
```

---

## ✅ 변수명 컨벤션

### 🧠 **1년 뒤에 봐도 이해할 수 있도록 명확한 이름 사용**

```java
int count = 5;                 // ✅
int c = 5;                     // ❌ 의미 불명확
```

---

### 🔤 Boolean 변수는 `is` + 형용사 (긍정형) 으로 작성

```java
boolean isDeleted;    // ✅
boolean isNotReady;   // ❌ → isReady 로 표현
```

---

### 🧱 Entity 객체에는 **Entity 접미사 권장**

```java
UserEntity user;      // ✅
User user;            // ❌ (도메인 모델과 혼동될 수 있음)
```

---

### ➕ 변수명에 의미를 추가할 땐 전치사 사용 (for, by, of, with)

```java
TempEntity tempEntityForSave;
TempEntity tempEntityByFilter;
TempEntity tempEntityOfUser;
TempEntity tempEntityWithStatus;
```

---

### 📦 복수형 대신 **List, Map, Set 등의 타입명 명시**

```java
List<UserEntity> userEntityList;                // ✅
List<TempEntity> tempEntityListByFiltering;     // ✅
```

---

### 🧾 제네릭 타입은 변수명에 포함, 타입이 명확한 경우 생략 가능

```java
Page<OrderEntity> orderEntityPage;          // ✅ 명시
String storeName;                           // ✅ 명확
String maxCountStr = "99";                  // ✅ 명확하지 않으면 접미사 추가
```

---

### 🔁 제네릭 안에 제네릭이 있을 경우 **내부 → 외부 순서로 명명**

```java
List<Map<String, Object>> jsonMapList;
List<List<String>> stringListList;
```

---

## ✅ 쿼리 메서드 컨벤션 (JPA / QueryDSL)

### 🔄 쿼리 실행 순서 기준으로 메서드 구성

```
(from) → join → where → select → order by → limit
```

---

### 🔍 일반적인 조건 검색은 JPA 쿼리 메서드 사용

```java
Optional<UserEntity> findByEmailAndDeletedAtIsNullOrderByIdDesc(String email);
```

---

### 🔗 Fetch Join 이 필요할 경우 JPQL 사용

```java
@Query("SELECT o FROM OrderEntity o WHERE o.id = :orderId AND o.deletedAt IS NULL ORDER BY o.createdAt DESC")
List<OrderEntity> findOrderListFetchJoinUserByIdAndDeletedAtIsNullOrderByCreatedAtDesc(@Param("orderId") Long orderId);
```

---

### 🧠 복잡하거나 동적인 쿼리는 QueryDSL 사용

```java
public List<OrderEntity> findOrderListByUserIdAndDeletedAtIsNullWithConditions(Long userId, String status, String sort)
```

---

### ✅ QueryDSL에서는 BooleanExpression 을 사용하여 조건 구성

```java
private BooleanExpression statusEq(String status) {
    return hasText(status) ? order.status.eq(status) : null;
}
```

> 접미사 규칙:
> - `Eq`: equal
> - `Like`: like

---

### 📏 QueryDSL 정렬 조건은 OrderSpecifier 사용

```java
private OrderSpecifier<?> orderSpecifier(String sort) {
    return switch (SortType.fromString(sort)) {
        case OLDEST -> order.createdAt.asc();
        case PRICE_HIGH -> new OrderSpecifier<>(Order.DESC, getOrderPriceSumByOrderIdQuery());
        default -> order.createdAt.desc();
    };
}
```

---

## ☑️ 코드 작성 체크리스트

```markdown
* [ ] 🐫 함수명, 변수명은 카멜케이스로 작성했는가?
* [ ] 💬 주석 들여쓰기가 적절하게 이루어졌는가?
* [ ] ➕ 연산자/콤마 뒤에 공백이 있는가?
* [ ] 📦 변수명은 명확하고 일관성 있는가?
* [ ] 🧱 Entity 접미사를 사용했는가?
* [ ] 🔍 쿼리 메서드는 규칙에 맞게 작성되었는가?
* [ ] 📏 동적 쿼리는 BooleanExpression 및 OrderSpecifier를 적절히 사용했는가?
```
