# 4. Usage(실행법)

Spring Cloud Gateway의 실행은 다음과 같은 단계로 이루어집니다. 먼저, 애플리케이션을 시작하면 설정된 라우팅 규칙에 따라 요청을 처리하기 시작합니다. Gateway 서버는 들어오는 모든 요청을 인터셉트하여 설정된 predicates와 filters를 기반으로 적절한 서비스로 라우팅합니다.

```java
@SpringBootApplication
public class GatewayApplication {
    public static void main(String[] args) {
        SpringApplication.run(GatewayApplication.class, args);
    }
}
```