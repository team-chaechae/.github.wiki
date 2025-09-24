## 📍 환경
###java
JDK '17'
Springboot '3.5.3'
FastAPI '0.116.1'
Uvicorn '0.35.0'
###

## 📍 **증상 요약**

<aside>

Spring Boot에서 FastAPI로 **POST** 요청을 보내는 과정에서 **422 Unprocessable Content**가 발생했고, <br> 
FastAPI 콘솔에는 `Unsupported upgrade request`, `Invalid HTTP request received`가 반복적으로 출력되는 문제가 발생함.

요청 본문이 비어 있거나 포맷이 잘못된 것처럼 보였지만, 동일 DTO/페이로드로도 **일관되게 실패**하는 것을 확인.  
**추가 인프라 변경 없이 원인 규명 → 설정 개선**으로 문제를 해결하고자 하였음.

</aside>

---

## 📍 **원인**

<aside>

- Spring의 `RestClient`는 **클래스패스에 있는 HTTP 클라이언트**를 자동 선택함.
- JDK 11+ 환경에서는 기본적으로 **JDK HttpClient(HTTP/2)** 가 선택함.
- FastAPI는 **HTTP/1.1**을 기대한다.

</aside>

### RestClient 내부 구현 선택 로직
```java
private ClientHttpRequestFactory initRequestFactory() {
    if (this.requestFactory != null) {
        return this.requestFactory;
    } else if (httpComponentsClientPresent) {
        return new HttpComponentsClientHttpRequestFactory();
    } else if (jettyClientPresent) {
        return new JettyClientHttpRequestFactory();
    } else if (reactorNettyClientPresent) {
        return new ReactorClientHttpRequestFactory();
    } else {
        // ↓ JDK HttpClient 존재 시 기본으로 선택됨
        return (ClientHttpRequestFactory)(jdkClientPresent ? new JdkClientHttpRequestFactory()
                                                           : new SimpleClientHttpRequestFactory());
    }
}

```
```Java
static {
    ClassLoader loader = DefaultRestClientBuilder.class.getClassLoader();
    httpComponentsClientPresent = ClassUtils.isPresent("org.apache.hc.client5.http.classic.HttpClient", loader);
    jettyClientPresent = ClassUtils.isPresent("org.eclipse.jetty.client.HttpClient", loader);
    reactorNettyClientPresent = ClassUtils.isPresent("reactor.netty.http.client.HttpClient", loader);
    jdkClientPresent = ClassUtils.isPresent("java.net.http.HttpClient", loader); // ← JDK 11+ 기본 제공
    ...
}
```
**DefaultRestClientBuilder**는 클래스 초기화 블록에서 **Apache HttpClient**와 **JDK**의 **java.net.http.HttpClient** 존재 여부를 감지해 각각 **httpComponentsClientPresent**, **jdkClientPresent** 플래그에 저장한다. 

이 플래그에 따라 내부적으로 선택되는 HTTP 클라이언트 팩토리가 달라지는 것을 확인할 수 있다. 

기존 프로젝트는 JDK 11+ 환경을 사용하므로 **java.net.http.HttpClient**가 기본 제공되고, 그 결과 **JdkClientHttpRequestFactory**가 선택된다.

### JdkClientHttpRequestFactory 상세

```java
public JdkClientHttpRequestFactory() {
        this(HttpClient.newHttpClient());
    }
```

<img width="706" height="475" alt="스크린샷 2025-09-25 오전 1 56 27" src="https://github.com/user-attachments/assets/5ed70ae6-7d4e-43b9-8799-d0f0dd87d0e0" />

문서에 따르면 JDK 내장 **HttpClient**는 기본값으로 **HTTP/2**를 우선 시도한다. <br> 
FastAPI(Uvicorn)가 HTTP/1.1을 기대하는 환경이라면 이 업그레이드 과정에서 요청이 거부되어 통신 실패로 이어질 수 있다.<br> 
따라서 해결책은 **HTTP/1.1로 고정된 클라이언트를 사용**하거나, JDK HttpClient를 HTTP/1.1로 강제 설정하는 것이라고 판단된다.<br> 

## 📍 HTTP/1.1로 고정된 클라이언트를 사용
### Apache HttpClient (HttpComponentsClientHttpRequestFactory) 내부
```java
public HttpComponentsClientHttpRequestFactory() {
    this.httpClient = HttpClients.createSystem();
}
```
```java
public static CloseableHttpClient createSystem() {
    return HttpClientBuilder.create().useSystemProperties().build();
}
```
```java
@Internal
protected Function<HttpContext, HttpClientContext> contextAdaptor() {
    return HttpClientContext::castOrCreate;
}

public CloseableHttpClient build() {
    HttpRequestExecutor requestExecCopy = this.requestExec;
    if (requestExecCopy == null) {
        requestExecCopy = new HttpRequestExecutor();
    }

    ....
```

HttpClientBuilder.build() 내부를 보면, 요청 실행을 담당하는 **HttpRequestExecutor**가 생성된다.

```java
public HttpRequestExecutor() {
    this((Http1Config)Http1Config.DEFAULT, (ConnectionReuseStrategy)null, (Http1StreamListener)null);
}
```
```java
public class Http1Config {
    public static final Http1Config DEFAULT = (new Builder()).build();
    ....
```
```java
Builder() {
    this.version = HttpVersion.HTTP_1_1; <--초기값 !!
    this.bufferSize = 8192;
    this.chunkSizeHint = -1;
    this.waitForContinueTimeout = Http1Config.INIT_WAIT_FOR_CONTINUE;
    this.maxLineLength = -1;
    this.maxHeaderCount = -1;
    this.maxEmptyLineCount = 10;
    this.initialWindowSize = 65535;
}
```
Http1Config.DEFAULT의 Builder 초기값을 보면 version = HttpVersion.HTTP_1_1로 되어있는 것을 볼 수 있다.<br> 
즉, 별도 HTTP/2 설정이 없으면 **Apache HttpClient는 HTTP/1.1을 기본으로 사용**된다는 것이다.

## 📍 **해결**
### Apache HttpClient5 의존성 추가
```java
implementation("org.apache.httpcomponents.client5:httpclient5:5.5")
```
### Apache HttpClient5 빈 등록
```java
@Configuration
public class HttpClientConfig {

    @Bean
    public HttpClient httpClient() {
        return HttpClients.custom()
                .setConnectionReuseStrategy(DefaultConnectionReuseStrategy.INSTANCE)
                .setKeepAliveStrategy(new DefaultConnectionKeepAliveStrategy())
                .setConnectionBackoffStrategy(new DefaultBackoffStrategy())
                .evictExpiredConnections()
                .build();
    }

}
```
### RestClient에 Apache 팩토리 적용
```java
@Configuration
public class HttpClientConfig {

    @Bean
    public HttpClient httpClient() {
        return HttpClients.custom()
                .setConnectionReuseStrategy(DefaultConnectionReuseStrategy.INSTANCE)
                .setKeepAliveStrategy(new DefaultConnectionKeepAliveStrategy())
                .setConnectionBackoffStrategy(new DefaultBackoffStrategy())
                .evictExpiredConnections()
                .build();
    }

}
```

### 서비스 코드는 의존 주입만 사용 (비즈니스 로직 변경 없음)
```java
### Java
@Service
@RequiredArgsConstructor
public class ChatbotServiceImpl implements ChatbotService {

    @Value("${chatbot.base-url.fast-api}")
    private String baseUrl;

    private final RestClient restClient;

    public ResChatbotPostAnswerDTO ask(ReqChatbotPostQuestionDTO dto) {
        URI uri = UriComponentsBuilder
                .fromUriString(baseUrl)
                .path("/rag/ask")
                .encode()
                .build()
                .toUri();

        return restClient.post()
                .uri(uri)
                .contentType(MediaType.APPLICATION_JSON)
                .body(dto)
                .retrieve()
                .body(ResChatbotPostAnswerDTO.class);
    }
}
```

## 📍 **검증 결과**

<aside>

- **동일 DTO/페이로드**로 재요청 시 **정상 200 응답**  
- FastAPI 콘솔에서 `Unsupported upgrade request`, `Invalid HTTP request received` 로그 **해결**  
<img width="531" height="78" alt="스크린샷 2025-09-25 오전 2 12 14" src="https://github.com/user-attachments/assets/6f867f64-ff68-4e24-ab61-257452d5ebbc" />

</aside>

## 📍 **결론**

- 의존성/환경에 의해 선택된 HTTP 클라이언트의 **기본 프로토콜(HTTP/2 vs HTTP/1.1) 차이** 가 원인이었으며, **Apache HttpClient5 적용** 으로 문제를 해결하였음.
- Spring `RestClient`는 **클래스패스 기반 자동 선택**이므로, **의존성 추가/제거만으로도 런타임 HTTP 스택이 바뀔 수 있음**
- **JDK HttpClient는 기본적으로 HTTP/2 선택**, Apache HttpClient5는 **HTTP/1.1 기본** → **상대 서버 및 프록시에 따라 맞출 필요성이 있음.**  