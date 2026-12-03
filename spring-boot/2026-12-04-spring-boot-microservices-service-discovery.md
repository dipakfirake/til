# Spring Boot Microservices - Service Discovery

> _2026-12-04_ | Category: **spring-boot**

Register and discover services dynamically.

```yaml
# Eureka Server
@EnableEurekaServer
@SpringBootApplication
public class DiscoveryServer {}

# application.yml (Eureka Server)
server.port: 8761
eureka.client.register-with-eureka: false
eureka.client.fetch-registry: false
```

```yaml
# Client service
@EnableDiscoveryClient
@SpringBootApplication
public class OrderService {}

# application.yml (Client)
spring.application.name: order-service
eureka.client.service-url.defaultZone: http://localhost:8761/eureka/
```

```java
// Call another service by name (no hardcoded URL!)
@FeignClient(name = "user-service")
public interface UserClient {
    @GetMapping("/api/users/{id}")
    UserResponse getUser(@PathVariable Long id);
}

// Usage
UserResponse user = userClient.getUser(123);
// Eureka resolves "user-service" → http://192.168.1.5:8081
```

**Key Takeaway**: Service Discovery eliminates hardcoded URLs. Services register themselves and discover others by name.
