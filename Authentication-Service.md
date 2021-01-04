# Authentication service

Handles authentication and authorization part.

Swagger-ui at ```hhtp://localhost:8080/auth/swagger-ui.html``` 

Add the fillowing properties in AUTH-SERVICE.yml for config server

```
server.port = 8090
eureka.client.register-with-eureka=true
eureka.client.fetch-registry=true
eureka.client.service-url.defaultZone=http://localhost:8761/eureka/
eureka.instance.hostname=localhost

spring.data.mongodb.uri= your-mongodb-uri
spring.data.mongodb.repositories.enabled=true
jwt.secret= your-jwt-secret

logging.file.name= path/to/log/file.log

springdoc.swagger-ui.path= /auth/swagger-ui.html
springdoc.api-docs.path= /auth/v3/api-docs
```