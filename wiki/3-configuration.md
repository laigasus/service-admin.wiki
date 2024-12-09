# 3. Configuration(설정)

Spring Cloud Gateway의 설정은 크게 두 가지 방식으로 수행할 수 있습니다. 첫째는 application.yml/properties 파일을 통한 설정이고, 둘째는 Java Configuration을 통한 프로그래밍 방식입니다. 아래는 각 설정 방식에 대한 기본적인 예시입니다:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: example_route
          uri: http://example.org
          predicates:
            - Path=/example/**
```