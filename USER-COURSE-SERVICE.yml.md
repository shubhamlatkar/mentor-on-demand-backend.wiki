# USER-COURSE-SERVICE.yml for user course service configurations

```
server:
  port: 8083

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
    name: your/desired/logging/location

springdoc:
  swagger-ui:
    path: /user-course/swagger-ui.html
  api-docs:
    path: /user-course/v3/api-docs

```