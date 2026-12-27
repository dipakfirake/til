# Spring Boot Application Properties Guide

> _2026-12-28_ | Category: **spring-boot**

Common configuration reference.

```yaml
# Server
server:
  port: 8080
  servlet.context-path: /api
  compression.enabled: true

# Database
spring:
  datasource:
    url: jdbc:mysql://${DB_HOST:localhost}:3306/myapp
    username: ${DB_USER:root}
    password: ${DB_PASS:secret}
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 30000
  
  # JPA
  jpa:
    hibernate.ddl-auto: validate  # never 'create' in prod!
    show-sql: false
    properties.hibernate:
      format_sql: true
      default_batch_fetch_size: 16
  
  # Jackson
  jackson:
    serialization.write-dates-as-timestamps: false
    default-property-inclusion: non_null
    time-zone: Asia/Kolkata

# Custom
app:
  version: 1.0.0
  feature-flags:
    new-checkout: true
```

**Key Takeaway**: Use `${ENV_VAR:default}` syntax for environment-specific values. Never commit secrets — use env vars or vaults.
