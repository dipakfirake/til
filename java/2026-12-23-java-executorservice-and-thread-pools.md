# Java ExecutorService and Thread Pools

> _2026-12-23_ | Category: **java**

Manage thread lifecycles with ExecutorService.

```java
// Fixed thread pool
ExecutorService executor = Executors.newFixedThreadPool(4);

// Submit tasks
Future<String> future = executor.submit(() -> {
    Thread.sleep(1000);
    return "Result from thread: " + Thread.currentThread().getName();
});

// Get result (blocks until complete)
String result = future.get(5, TimeUnit.SECONDS);

// Submit multiple tasks
List<Callable<Integer>> tasks = List.of(
    () -> compute(1), () -> compute(2), () -> compute(3)
);
List<Future<Integer>> results = executor.invokeAll(tasks);

// Always shutdown
executor.shutdown();
executor.awaitTermination(10, TimeUnit.SECONDS);
```

**Key Takeaway**: Never create threads manually in production. Use ExecutorService with bounded thread pools.
