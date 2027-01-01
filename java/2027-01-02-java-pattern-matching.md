# Java Pattern Matching

> _2027-01-02_ | Category: **java**

Modern type checks with automatic casting (Java 16+).

```java
// Old way
if (obj instanceof String) {
    String s = (String) obj;
    System.out.println(s.length());
}

// New way — automatic binding
if (obj instanceof String s) {
    System.out.println(s.length()); // s already cast!
}

// Guarded patterns
if (obj instanceof String s && s.length() > 5) {
    System.out.println("Long string: " + s);
}

// Switch with patterns (Java 21)
String format(Object obj) {
    return switch (obj) {
        case Integer i    -> "int: %d".formatted(i);
        case Double d     -> "double: %.2f".formatted(d);
        case String s     -> "string: %s".formatted(s);
        case int[] arr    -> "array[%d]".formatted(arr.length);
        case null         -> "null";
        default           -> obj.toString();
    };
}
```
