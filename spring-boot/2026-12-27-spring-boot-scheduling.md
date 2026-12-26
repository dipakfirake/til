# Spring Boot Scheduling

> _2026-12-27_ | Category: **spring-boot**

Run tasks on a schedule.

```java
@EnableScheduling
@SpringBootApplication
public class App {}

@Component
public class ScheduledTasks {
    @Scheduled(fixedRate = 60000)  // every 60 seconds
    public void checkExpiredSessions() {
        sessionService.removeExpired();
    }
    
    @Scheduled(cron = "0 0 9 * * MON-FRI")  // 9 AM weekdays
    public void sendDailyReport() {
        reportService.generateAndEmail();
    }
    
    @Scheduled(fixedDelay = 30000)  // 30s after LAST completion
    public void syncExternalData() {
        externalApi.sync();
    }
    
    @Scheduled(initialDelay = 5000, fixedRate = 60000)
    public void warmCache() {
        cacheService.warmUp();
    }
}
```

**Cron format**: `second minute hour day month weekday`
Example: `0 30 14 * * *` = 2:30 PM daily
