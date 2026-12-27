# Collections Framework: Methods & Hierarchy

> A visual map of Java collection interfaces, implementations, relationships, and methods to recall before an interview.

## Hierarchy at a glance

```text
Iterable<E>
└── Collection<E>
    ├── List<E>
    │   ├── ArrayList<E>
    │   └── LinkedList<E>
    ├── Set<E>
    │   ├── HashSet<E>
    │   ├── LinkedHashSet<E>
    │   └── TreeSet<E>
    └── Queue<E>
        ├── PriorityQueue<E>
        └── Deque<E>
            ├── ArrayDeque<E>
            └── LinkedList<E>

Map<K, V> is part of the Collections Framework, but it does not extend Collection<E>.
```

## Root interfaces

### `Iterable<E>`

Root interface that enables the enhanced `for` loop.

Key methods: `iterator()`, `forEach(action)`, `spliterator()`.

### `Collection<E>`

Root interface for groups of elements. `List`, `Set`, and `Queue` extend it.

Key methods: `add(e)`, `addAll(c)`, `remove(o)`, `removeAll(c)`, `retainAll(c)`, `contains(o)`, `containsAll(c)`, `size()`, `isEmpty()`, `clear()`, `iterator()`, `toArray()`.

## Interfaces and common implementations

### `List<E>`

Ordered collection; duplicates are allowed.

Key methods: `add(index, e)`, `get(index)`, `set(index, e)`, `remove(index)`, `indexOf(o)`, `lastIndexOf(o)`, `listIterator()`, `subList(from, to)`.

| Implementation | Main behavior | Additional or notable methods |
| --- | --- | --- |
| `ArrayList<E>` | Resizable array | `trimToSize()`, `ensureCapacity(n)`, `clone()` |
| `LinkedList<E>` | Doubly linked list; also implements `Deque` | `addFirst(e)`, `addLast(e)`, `removeFirst()`, `removeLast()`, `getFirst()`, `getLast()` |

### `Set<E>`

Stores unique elements; duplicates are not allowed.

Key methods: `add(e)`, `contains(o)`, `remove(o)`, `size()`, `isEmpty()`, `clear()`.

| Implementation | Ordering behavior | Additional or notable methods |
| --- | --- | --- |
| `HashSet<E>` | Hash-based; no iteration order guarantee | Inherits methods from `Set` |
| `LinkedHashSet<E>` | Preserves insertion order | Inherits methods from `Set` |
| `TreeSet<E>` | Keeps elements sorted | `first()`, `last()`, `headSet(e)`, `tailSet(e)`, `subSet(a, b)`, `higher(e)`, `lower(e)`, `ceiling(e)`, `floor(e)` |

### `Queue<E>` and `Deque<E>`

`Queue` represents elements waiting to be processed. `Deque` extends `Queue` and supports operations at both ends.

Queue methods: `offer(e)`, `poll()`, `peek()`, `element()`.

Deque methods: `addFirst(e)`, `addLast(e)`, `removeFirst()`, `removeLast()`, `getFirst()`, `getLast()`, `peekFirst()`, `peekLast()`.

| Implementation | Main behavior | Additional or notable methods |
| --- | --- | --- |
| `PriorityQueue<E>` | Priority-based ordering, using natural ordering or a `Comparator` | Inherits methods from `Queue` |
| `ArrayDeque<E>` | Resizable array deque; efficient at both ends | Inherits methods from `Deque` |
| `LinkedList<E>` | Doubly linked list that can also act as a deque | See the `List` methods above |

### `Map<K, V>`

Stores key-value pairs. Keys are unique. `Map` belongs to the Collections Framework but is not a subtype of `Collection`.

Key methods: `put(k, v)`, `get(k)`, `remove(k)`, `containsKey(k)`, `containsValue(v)`, `size()`, `isEmpty()`, `clear()`, `keySet()`, `values()`, `entrySet()`.

| Implementation | Ordering behavior | Additional or notable methods |
| --- | --- | --- |
| `HashMap<K, V>` | Hash-based; no iteration order guarantee | General-purpose map methods |
| `LinkedHashMap<K, V>` | Preserves insertion order | Predictable iteration |
| `TreeMap<K, V>` | Sorts by key | `firstKey()`, `lastKey()`, `headMap(k)`, `tailMap(k)`, `subMap(a, b)`, `higherKey(k)`, `lowerKey(k)`, `ceilingKey(k)`, `floorKey(k)` |

## Fast recall

- `List` keeps order and allows duplicates.
- `Set` stores unique elements.
- `Queue` provides processing-oriented operations.
- `Deque` supports both ends.
- `Map` associates unique keys with values.
- `Hash*` types do not promise iteration order.
- `LinkedHash*` types preserve insertion order.
- `Tree*` types keep elements or keys sorted.
- Classes implement interfaces and may add implementation-specific behavior.
- `Map` stands alongside `Collection`; it does not extend it.

## Useful helpers

| Type | Common helpers |
| --- | --- |
| `Collections` | `sort`, `reverse`, `shuffle`, synchronized wrappers |
| `Arrays` | `asList`, `sort`, `binarySearch` |
| `Comparator` | `compare`, `thenComparing` |
| `Optional` | `of`, `empty`, `isPresent`, `orElse` |

## Quick comparison

| Type | Order | Duplicates | Common classes |
| --- | --- | --- | --- |
| `List` | Yes | Yes | `ArrayList`, `LinkedList` |
| `Set` | Hash: none; LinkedHash: insertion; Tree: sorted | No | `HashSet`, `LinkedHashSet`, `TreeSet` |
| `Queue` | Depends on implementation | Usually yes | `PriorityQueue`, `ArrayDeque` |
| `Deque` | Both ends | Yes | `ArrayDeque`, `LinkedList` |
| `Map` | Hash / insertion / sorted keys | Unique keys | `HashMap`, `LinkedHashMap`, `TreeMap` |
