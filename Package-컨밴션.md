## ☑️ 패키지 컨벤션

```java
com.example.myapp
├── application                     // 애플리케이션 서비스 계층
│   ├── global                       // 공통 기능 및 글로벌 핸들링
│   │   ├── exception
│   │   │   ├── ErrorCode.java
│   │   │   ├── AuthorityException.java
│   │   │   ├── DuplicateException.java
│   │   │   └── BadRequestException.java
│   │   └── handler
│   │       └── GlobalExceptionHandler.java
│   ├── service
│   │   └── OrderService.java        // 애플리케이션 서비스, 도메인 서비스 호출
│   ├── dto
│   │   ├── OrderDTO.java            // 내부 로직용 DTO
│   │   └── ResDTO.java              // 공통 응답 DTO
│   └── external
│       ├── dto
│       │   ├── ExternalOrderDTO.java // 외부 서비스 연동용 DTO
│       │   └── ExternalProductDTO.java
├── domain                          // 도메인 계층
│   ├── model
│   │   ├── constraint
│   │   │   ├── Constant.java
│   │   │   └── Enum.java
│   │   ├── Order.java            
│   │   └── ValueObject.java         // 불변 객체(Value Object)
│   ├── repository
│   │   └── OrderRepository.java     // 도메인 레벨의 리포지토리 인터페이스
│   └── service
│       └── OrderDomainService.java  // 복잡한 비즈니스 규칙 구현
├── infrastructure                  // 인프라스트럭처 계층
│   ├── repository
│   │   ├── JpaOrderRepository.java  // JPA 기반 리포지토리 구현체
│   │   └── OrderRepositoryImpl.java // 커스텀 리포지토리 구현체
│   ├── config
│   │   └── DatabaseConfig.java      // 데이터베이스 설정
│   └── messaging
│       └── KafkaMessageProducer.java // Kafka 메시지 전송 기능
└── presentation                    // 프레젠테이션 계층
    ├── controller
    │   ├── external
    │   │   └── ExternalOrderController.java // 외부 API 요청 처리 컨트롤러
    │   └── OrderController.java            // 내부 요청 처리 컨트롤러
    └── request
        ├── external
        │   └── ExternalProductDTO.java     // 외부 요청용 DTO
        └── OrderRequest.java               // 내부 요청용 DTO

```