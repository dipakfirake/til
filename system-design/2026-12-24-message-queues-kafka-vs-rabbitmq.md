# Message Queues - Kafka vs RabbitMQ

> _2026-12-24_ | Category: **system-design**

Async communication between services.

| Feature | Kafka | RabbitMQ |
|:---|:---|:---|
| Model | Distributed log | Message broker |
| Throughput | Millions/sec | Thousands/sec |
| Retention | Days/weeks | Until consumed |
| Ordering | Per partition | Per queue |
| Best for | Event streaming | Task queues |

### When to Use Queues
- Decouple services (order → email, inventory, analytics)
- Handle traffic spikes (buffer requests)
- Retry failed operations
- Event-driven architecture

### Kafka Producer (Spring Boot)
```java
@Service
public class OrderEventProducer {
    @Autowired KafkaTemplate<String, OrderEvent> kafka;
    
    public void publish(OrderEvent event) {
        kafka.send("order-events", event.getOrderId(), event);
    }
}
```

**Key Takeaway**: Kafka for event streaming and log aggregation. RabbitMQ for task queues and RPC patterns.
