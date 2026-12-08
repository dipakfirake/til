# Spring Boot AOP - Aspect Oriented Programming

> _2026-12-08_ | Category: **spring-boot**

Handle cross-cutting concerns without polluting business logic.

```java
@Aspect
@Component
public class LoggingAspect {
    @Around("execution(* com.app.service.*.*(..))")
    public Object logTime(ProceedingJoinPoint jp) throws Throwable {
        long start = System.currentTimeMillis();
        Object result = jp.proceed();
        long ms = System.currentTimeMillis() - start;
        log.info("{}.{} took {}ms", jp.getSignature().getDeclaringTypeName(),
            jp.getSignature().getName(), ms);
        return result;
    }
    
    @Before("@annotation(Auditable)")
    public void audit(JoinPoint jp) {
        log.info("AUDIT: {} called by {}", jp.getSignature().getName(),
            SecurityContextHolder.getContext().getAuthentication().getName());
    }
}
```

**Key Takeaway**: AOP handles logging, security, metrics without modifying business code. Spring uses AOP internally for `@Transactional`, `@Cacheable`.
