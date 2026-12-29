# Java Streams API

> _2026-12-30_ | Category: **java**

Streams process collections declaratively.

```java
List<Employee> employees = getEmployees();

// Filter, map, collect
List<String> seniorDevNames = employees.stream()
    .filter(e -> e.getSalary() > 80000)
    .filter(e -> e.getDept().equals("Engineering"))
    .map(Employee::getName)
    .sorted()
    .collect(Collectors.toList());

// Reduce
int totalSalary = employees.stream()
    .mapToInt(Employee::getSalary)
    .sum();

// Grouping
Map<String, List<Employee>> byDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::getDept));

// Parallel processing
long count = employees.parallelStream()
    .filter(e -> e.getAge() > 30)
    .count();
```

**Key Takeaway**: Streams are lazy — intermediate operations don't execute until a terminal operation (collect, forEach, reduce) is called.
