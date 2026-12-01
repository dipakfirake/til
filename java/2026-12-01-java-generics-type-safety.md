# Java Generics - Type Safety

> _2026-12-01_ | Category: **java**

Generics enable type-safe collections and methods.

```java
// Generic class
public class Box<T> {
    private T value;
    public Box(T value) { this.value = value; }
    public T getValue() { return value; }
}

Box<String> strBox = new Box<>("Hello");
Box<Integer> intBox = new Box<>(42);

// Generic method
public static <T extends Comparable<T>> T max(T a, T b) {
    return a.compareTo(b) > 0 ? a : b;
}

// Bounded wildcards
public double sum(List<? extends Number> nums) {
    return nums.stream().mapToDouble(Number::doubleValue).sum();
}
```

**PECS Rule**: Producer Extends, Consumer Super.
- Read from: `<? extends T>` — Producer
- Write to: `<? super T>` — Consumer
