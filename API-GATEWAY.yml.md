# API-GATEWAY.yml file for the authentication service configuration.

```
server:
  port: 8090

eureka:
  client:
    register-with-eureka: true
    fetch-registry: true
    service-url:
      defaultZone: http://localhost:8761/eureka/
  instance:
    hostname: localhost

spring:
  data:
    mongodb:
      uri: your-mongo-db-uri
      repositories:
        enabled: true

logging:
  file:
    name: your/desired/loggging/location

springdoc:
  swagger-ui:
    path: /auth/swagger-ui.html
  api-docs:
    path: /auth/v3/api-docs
```