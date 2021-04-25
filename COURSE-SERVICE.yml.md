# COURSE-SERVICE.yml for the course service configurations

```
server:
  port: 8081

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
      uri: your-mongo-uri
  repositories:
    enabled: true

logging:
  file:
    name: your/desired/logging/location

springdoc:
  swagger-ui:
    path: /course/swagger-ui.html
  api-docs:
    path: /course/v3/api-docs
```