# Java Basics Quick Memorise

12 topics. Green boxes help you remember; amber boxes warn you about interview traps.

[Intro](#intro) [JDK/JVM](#jvm) [Structure](#structure) [Variables](#types) [Casting](#cast) [Operators](#ops) [Control flow](#flow) [Arrays](#arrays) [Methods](#methods) [Constructors](#cons) [Static](#static) [Keywords](#keywords)

## 1. Java introduction and ecosystem

Java is a high-level, class-based, object-oriented language. Code is compiled once to bytecode and runs on any machine with a JVM (*Write Once, Run Anywhere*).

- **History:** James Gosling, Sun Microsystems, released 1995; now owned by Oracle.
- **Features:** platform independent, automatic garbage collection, strongly typed, multithreaded, secure, robust.
- **Editions:** SE (core), EE, now Jakarta EE (enterprise), ME (small devices).
- **Tools:** Maven and Gradle (build), Spring (backend), JUnit (testing), IntelliJ and Eclipse (IDEs).
- **LTS versions:** 8, 11, 17, 21, 25.

**Trap:** Java is not 100% object-oriented because it has primitive types.

### Test yourself

What runs bytecode?

The JVM

Is Java purely object-oriented?

No, it has primitives

Name the newest version in the LTS list.

25

## 2. JDK, JRE and JVM architecture

**JDK** = JRE + tools (javac, jar, javadoc, jdb)

**JRE** = JVM + core libraries

**JVM** = loads, verifies and runs bytecode

**Execution:** `.java` → javac → `.class` → class loader → bytecode verifier → interpreter + JIT → machine code.

| JVM memory | Holds | Scope |
| --- | --- | --- |
| Heap | Objects, arrays | Shared |
| Method area (Metaspace in HotSpot) | Class metadata | Shared |
| Stack | Method frames, local variables | Per thread |
| PC register | Current instruction | Per thread |
| Native method stack | Native calls | Per thread |

- **Class loaders:** Bootstrap → Platform → Application. A child asks its parent first.
- **JIT** compiles frequently run (“hot”) code to native code.
- **GC** frees unreachable objects.

**Remember:** Bytecode is portable; the JVM is platform dependent.

### Test yourself

Where do objects live?

Heap

What does JIT do?

Compiles hot code to native code

Which loader is asked first?

Bootstrap

## 3. Java program structure

```
package com.demo;              // 1. package
import java.util.List;         // 2. imports
public class Main {            // 3. class
  public static void main(String[] args) {
    System.out.println("Hi");
  }
}
```

- **public:** accessible to the JVM. **static:** no object needed. **void:** returns nothing. **args:** command-line input.
- A file can have only one public top-level class, and the file name must match it.
- `java.lang` is imported automatically.
- Java 25 also allows a short form: `void main() { IO.println("Hi"); }`

**Order:** P-I-C: Package, Import, Class.

### Test yourself

Which package is auto-imported?

java.lang

Why is main static?

So it can run without an object (classic form)

How many public top-level classes per file?

One at most

## 4. Variables and data types

| Type | Size | Field default |
| --- | --- | --- |
| byte, short | 1, 2 bytes | 0 |
| int, long | 4, 8 bytes | 0, 0L |
| float, double | 4, 8 bytes | 0.0f, 0.0 |
| char | 2 bytes | '\\u0000' |
| boolean | JVM dependent | false |
| Reference (String, array) | JVM dependent | null |

- **Local:** inside a method, no default, must be assigned before use.
- **Instance:** one copy per object. **Static:** one copy per class.
- `var x = 10;` (Java 10+) works only for local variables; the type is still fixed.

```
long big = 100L;  float f = 2.5f;
```

### Test yourself

Default value of an int field?

0

Size of char?

2 bytes

Do local variables get defaults?

No

## 5. Type conversion and casting

**Widening (automatic):** byte → short → int → long → float → double. `char` → int.

```
double d = 10;          // 10.0
int i = (int) 9.9;      // 9, decimal cut off
byte b = (byte) 130;    // -126, overflow
int n = Integer.parseInt("42");
String s = String.valueOf(42);
```

- **Narrowing** is manual and may lose data.
- **Promotion:** byte, short and char become int in arithmetic.
- **Boxing:** int → Integer. **Unboxing:** Integer → int (null gives NullPointerException).

**Trap:** `byte c = a + b;` with byte variables fails to compile, but `a += b;` works.

### Test yourself

(int) 9.9 gives?

9

(byte) 130 gives?

-126

byte + byte gives which type?

int

## 6. Operators

| Group | Operators |
| --- | --- |
| Arithmetic | + - * / % |
| Relational | == != > \< >= \<=, instanceof |
| Logical | && \|\| ! |
| Bitwise, shift | & \| ^ \~ \<\< >> >>> |
| Assignment, unary | = += -= ++ -- |
| Ternary | cond ? a : b |

- `5/2` is 2; `5/2.0` is 2.5.
- `x++` uses then adds; `++x` adds then uses.
- `&&` and `||` short-circuit.
- **Precedence:** unary → * / % → + - → shift → relational → equality → & ^ | → && || → ternary → assignment.

**Trap:** `==` compares references for objects; use `equals()` for content.

### Test yourself

5/2 gives?

2

int x

5; int y=x++; what is y?=5, and x becomes 6

What compares String content?

equals()

## 7. Control flow

Initialize: int i = 0

Check: i \< 3 (false means exit)

Run body

Update: i++, then check again

- **Decide:** if, else if, else, switch.
- **Repeat:** for (count known), while (condition first), do-while (runs at least once), for-each (arrays, collections).
- **Jump:** break (exit), continue (next round), return (leave method).

```
String r = switch (day) {   // Java 14+
  case 6, 7 -> "Weekend";
  default -> "Weekday";
};
for (int x : nums) System.out.println(x);
```

**Trap:** The old `case:` style falls through without `break`. The arrow style does not.

### Test yourself

Which loop runs at least once?

do-while

What does continue do?

Skips to the next round

Do arrow cases fall through?

No

## 8. Arrays and varargs

```
int[] a = new int[3];        // {0,0,0}
int[] b = {5, 2, 8};
int[][] m = new int[2][];    // jagged
Arrays.sort(b);              // {2,5,8}
static int sum(int... n) { /* n is int[] */ }
sum();  sum(1, 2, 3);
```

- Fixed size, index starts at 0, stored on the heap.
- Arrays use `length`; Strings use `length()`.
- Varargs: only one per method, and it must be last.

**Trap:** A wrong index throws ArrayIndexOutOfBoundsException.

### Test yourself

First index?

0

Inside a method, int... is what?

int\[\]

Where must varargs be?

Last parameter

## 9. Methods

Caller passes a copy of the value

New frame is pushed on the stack

Body runs and returns

Frame is removed

```
modifier returnType name(params) { body }
```

|  | Overloading | Overriding |
| --- | --- | --- |
| Where | Same class or subclass | Subclass |
| Parameters | Must differ | Must be same |
| Chosen at | Compile time | Runtime |

- Signature = name + parameter types. Return type alone cannot overload.
- Java is always **pass by value**. For objects, the reference value is copied.
- Recursion needs a base case, else StackOverflowError.

```
static int add(int a, int b) { return a + b; }
static double add(double a, double b) { return a + b; }  // overload
```

### Test yourself

Can return type alone overload?

No

Pass by value or reference?

Always by value

When is overriding resolved?

Runtime

## 10. Constructors and initialization

```
class User {
  String name; int age;
  User() { this("Guest", 0); }          // chaining
  User(String name, int age) {
    this.name = name; this.age = age;
  }
}
```

- Same name as the class, no return type; can be overloaded, not inherited or overridden.
- A default constructor is added only if you write none.
- `this()` calls this class; `super()` calls the parent. Before Java 25 it had to be the first statement.

Parent static → Child static (once)

Parent fields/blocks → Parent constructor

Child fields/blocks → Child constructor

### Test yourself

Does a constructor have a return type?

No

When is the default constructor added?

When you write no constructor

What calls the parent constructor?

super()

## 11. Static and instance members

|  | Static | Instance |
| --- | --- | --- |
| Belongs to | Class | Object |
| Access | ClassName.x | obj.x |
| Can use this/super | No | Yes |

```
class Student {
  static int count;          // shared
  String name;               // per object
  Student() { count++; }
}
```

- A static method cannot directly use instance members.
- Static methods are hidden, not overridden.
- A static block runs once, when the class is initialized.

### Test yourself

Can static methods use this?

No

How many copies of a static field?

One per class (per class loader)

Are static methods overridden?

No, they are hidden

## 12. Java keywords and modifiers

| Access | Class | Package | Subclass elsewhere | Everywhere |
| --- | --- | --- | --- | --- |
| private | ✓ | ✗ | ✗ | ✗ |
| default | ✓ | ✓ | ✗ | ✗ |
| protected | ✓ | ✓ | ✓ | ✗ |
| public | ✓ | ✓ | ✓ | ✓ |

- **final:** variable cannot be reassigned, method cannot be overridden, class cannot be extended.
- **abstract:** incomplete class or method.
- **synchronized:** one thread at a time per lock.
- **volatile:** changes are visible to all threads; not atomic for x++.
- **transient:** field skipped in serialization.
- **native:** implemented outside Java.
- `goto` and `const` are reserved but unused. `true`, `false`, `null` are literals, not keywords.

**Trap:** A final reference cannot point elsewhere, but its object can still change.

### Test yourself

Can a final class be extended?

No

Is volatile x++ atomic?

No

Which fields does serialization skip?

transient and static