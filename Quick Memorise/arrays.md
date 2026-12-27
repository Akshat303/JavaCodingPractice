# Java Arrays: Complete Guide

> Review array types, declarations, key methods, and when arrays are the right choice.

## What is an array?

An array is a fixed-length object that stores indexed values of one component type. Indexing starts at zero. The array length is available through its `length` field and cannot change after the array is created.

```java
int[] scores = {10, 20, 30, 40, 50};
int first = scores[0];  // 10
scores[1] = 25;
int count = scores.length;
```

Accessing an invalid index throws `ArrayIndexOutOfBoundsException`.

## Types of arrays

| Kind | Example | Notes |
| --- | --- | --- |
| Single-dimensional | `int[]`, `String[]` | One indexed sequence |
| Multi-dimensional | `int[][]` | An array whose elements are arrays |
| Jagged | `int[][] rows = {{1}, {2, 3}};` | Nested arrays can have different lengths |
| Array of objects | `Student[]`, `Employee[]` | Stores object references of one component type |

## Declaration and initialization

```java
// Declare a reference
int[] numbers;

// Allocate five elements; int elements default to 0
numbers = new int[5];

// Declare and initialize in one statement
int[] scores = {10, 20, 30, 40, 50};

// Read and update values
int first = scores[0];
scores[1] = 25;

// A multidimensional array can have rows of different lengths
int[][] grid = {{1, 2}, {3, 4, 5}};
```

More shapes:

```java
int[] nums = {1, 2, 3};
int[][] grid = {{1, 2}, {3, 4}};
int[][] rows = {{1}, {2, 3}}; // jagged
Student[] team = new Student[3];
```

Each nested array in a multidimensional array is a separate object. A variable that refers to an array holds a reference to that array object.

## Important methods in `java.util.Arrays`

| Method | What it does | When it helps | Example |
| --- | --- | --- | --- |
| `Arrays.toString(array)` | Creates a readable one-dimensional representation | Print values while debugging | `Arrays.toString(nums)` |
| `Arrays.sort(array)` | Sorts elements in natural order | Prepare ordered output or data for binary search | `Arrays.sort(nums)` |
| `Arrays.binarySearch(array, key)` | Searches a sorted array | Fast lookup in sorted data, about `O(log n)` | `Arrays.binarySearch(nums, 30)` |
| `Arrays.copyOf(array, length)` | Copies and resizes an array | Create an independent array copy | `int[] copy = Arrays.copyOf(nums, 8)` |
| `Arrays.equals(a, b)` | Compares array contents | Check for matching lengths and values | `Arrays.equals(a, b)` |
| `Arrays.fill(array, value)` | Fills every element with a value | Initialize or reset an array | `Arrays.fill(nums, 0)` |
| `Arrays.asList(array)` | Returns a fixed-size list backed by an object array | Bridge an object array and `List` APIs | `Arrays.asList(names)` |
| `Arrays.deepToString(array)` | Formats nested array contents | Inspect multidimensional arrays | `Arrays.deepToString(matrix)` |
| `Arrays.stream(array)` | Creates a stream over array values | Use Stream operations | `Arrays.stream(nums).sum()` |

## Key points to remember

- Array length is fixed after creation.
- An array stores values of one component type.
- Indexes start at zero.
- Indexed access is `O(1)`.
- Use `java.util.Arrays` for common utilities.
- Invalid indexes throw `ArrayIndexOutOfBoundsException`.
- `Arrays.asList` returns a fixed-size list; it does not provide a resizable `ArrayList`.

## When to use an array

- The number of elements is known and fixed.
- You want fast indexed access.
- You need compact storage for values of the same component type.
- Choose `ArrayList` when the collection needs to grow or shrink frequently.
