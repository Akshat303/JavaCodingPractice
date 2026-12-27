# Java Strings: Complete Guide

> Recall immutability, the String pool, creation styles, common methods, and when to use `StringBuilder`.

## What is a `String`?

A `String` is an immutable sequence of UTF-16 code units. Once created, its contents do not change. Operations such as `replace` return a new string.

```java
String text = "Hello";
String updated = text.concat(" Java");
// text is still "Hello"
```

## Creating strings

### String literal

```java
String a = "Java";
```

A literal can reuse an interned value from the String pool.

### Constructor

```java
String b = new String("Java");
```

The constructor explicitly creates a distinct `String` object. Avoid it unless a separate object is needed.

## Popular methods

| Method | What it does | When it helps | Example |
| --- | --- | --- | --- |
| `length()` | Returns the number of UTF-16 code units | Find string length | `text.length()` |
| `charAt(index)` | Returns the `char` at an index | Read one character | `text.charAt(0)` |
| `substring(begin)` | Returns text from `begin` to the end | Extract a suffix | `text.substring(3)` |
| `substring(begin, end)` | Returns from `begin` inclusive to `end` exclusive | Extract a range | `text.substring(1, 4)` |
| `equals(other)` | Compares contents, case-sensitive | Compare string values | `a.equals(b)` |
| `equalsIgnoreCase(other)` | Compares contents ignoring case | Compare without case sensitivity | `a.equalsIgnoreCase(b)` |
| `compareTo(other)` | Lexicographically compares strings | Sort or order text | `a.compareTo(b)` |
| `contains(sequence)` | Checks whether text contains a sequence | Search for a substring | `text.contains("Java")` |
| `startsWith(prefix)` | Checks the beginning of a string | Validate a prefix | `text.startsWith("Hi")` |
| `endsWith(suffix)` | Checks the end of a string | Validate an extension or suffix | `file.endsWith(".txt")` |
| `indexOf(value)` | Returns the first matching index, or `-1` | Find the first occurrence | `text.indexOf('a')` |
| `lastIndexOf(value)` | Returns the last matching index, or `-1` | Find the last occurrence | `text.lastIndexOf('a')` |
| `replace(old, new)` | Replaces matching characters or sequences | Create changed text | `text.replace('a', 'o')` |
| `replaceAll(regex, replacement)` | Replaces regex matches | Transform pattern matches | `text.replaceAll("\\s+", " ")` |
| `toUpperCase()` | Returns an uppercase string | Normalize or display text | `text.toUpperCase()` |
| `toLowerCase()` | Returns a lowercase string | Case-insensitive normalization | `text.toLowerCase()` |
| `trim()` | Removes leading and trailing characters up to `U+0020` | Clean basic surrounding whitespace | `text.trim()` |
| `strip()` | Removes Unicode whitespace from both ends (Java 11+) | Unicode-aware whitespace cleanup | `text.strip()` |
| `split(regex)` | Splits text using a regular expression | Parse delimited text | `text.split(",")` |
| `isEmpty()` | Checks whether length is zero | Validate empty input | `text.isEmpty()` |
| `isBlank()` | Checks empty or whitespace-only text (Java 11+) | Validate blank input | `text.isBlank()` |
| `toCharArray()` | Copies characters into a `char` array | Process characters | `text.toCharArray()` |
| `String.valueOf(value)` | Converts a value to a string | Convert primitives and objects | `String.valueOf(42)` |
| `String.format(format, ...)` | Creates formatted text | Build readable output | `String.format("%s: %d", name, age)` |

## Key points to remember

- `String` is immutable.
- Use `equals()` to compare contents; `==` compares references.
- String literals may be stored in the String pool.
- Most string transformations return a new `String`.
- Use `StringBuilder` for repeated changes in a loop.
- Use `equalsIgnoreCase()` only when case should not matter.

## When to use each type

- Use `String` to store and pass text, names, messages, and input.
- Use its methods to compare, search, or process textual information.
- Use `String.format()` to format readable output.
- Use `StringBuilder` when building text repeatedly.
- Use `StringBuffer` when a synchronized mutable string is specifically needed.
