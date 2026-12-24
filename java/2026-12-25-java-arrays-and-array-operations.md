# Java Arrays and Array Operations

> _2026-12-25_ | Category: **java**

Fixed-size, indexed collections of same type.

```java
int[] nums = {5, 3, 8, 1, 9};
String[] names = new String[3];

// Sort
Arrays.sort(nums); // {1, 3, 5, 8, 9}

// Binary search (array must be sorted)
int idx = Arrays.binarySearch(nums, 5); // 2

// Copy
int[] copy = Arrays.copyOf(nums, nums.length);

// 2D Array
int[][] matrix = {{1,2,3}, {4,5,6}};
System.out.println(matrix[1][2]); // 6

// Convert to List
List<Integer> list = Arrays.stream(nums).boxed().collect(Collectors.toList());
```

**Key Takeaway**: Arrays are fixed-size. Use `ArrayList` when you need dynamic sizing.
