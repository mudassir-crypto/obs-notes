In Java, **Collections** are data structures used to store and manipulate groups of objects. Understanding their internal working is a common interview topic.

## 1. ArrayList

- **Internal structure:** Dynamic array (`Object[]`).
- Stores elements in contiguous memory.
- Fast random access using index (`O(1)`).
- Adding at the end is usually `O(1)`; if full, it creates a larger array (typically 1.5× the old size) and copies elements.
- Inserting or deleting in the middle requires shifting elements (`O(n)`).

## 2. LinkedList

Elements in linked list are not stored in sequence, they are scattered and connected through links (prev, next)
- **Internal structure:** Doubly linked list.
- Each node contains:
    - Data
    - Reference to previous node
    - Reference to next node
- Fast insertion/deletion if you already have the node (`O(1)`).
- Access by index is slow (`O(n)`).

## 3. HashMap

- **Internal structure:** Array of buckets.
- Uses the key's `hashCode()` to determine the bucket.
- If multiple keys map to the same bucket (collision):
    - Java 7: Linked list.
    - Java 8+: Converts to a Red-Black Tree when a bucket becomes large (typically 8+ entries), improving worst-case lookup.

- Average time complexity:
    - `put()`: `O(1)`
    - `get()`: `O(1)`
    - Worst case: `O(log n)` (tree bucket).

## 4. HashSet

- **Internal structure:** Uses a `HashMap`.
- Elements are stored as keys in the underlying `HashMap`.
- Duplicate values are not allowed because keys in a `HashMap` must be unique.
- Average `add()`, `remove()`, `contains()`: `O(1)`.

## 5. TreeMap

- **Internal structure:** Red-Black Tree (self-balancing binary search tree).
- Keys are always sorted.
- Operations (`put`, `get`, `remove`) take `O(log n)`.

## 6. TreeSet

- **Internal structure:** Uses a `TreeMap`.
- Elements are stored in sorted order.
- No duplicates.
- Operations take `O(log n)`.

## 7. PriorityQueue

- **Internal structure:** Binary Heap (Min Heap by default).
- Root always contains the highest-priority element (smallest by default).
- `offer()`: `O(log n)`
- `poll()`: `O(log n)`
- `peek()`: `O(1)`

## 8. ArrayDeque

- **Internal structure:** Resizable circular array.
- Faster than `Stack` and `LinkedList` for queue/stack operations.
- Add/remove from both ends in `O(1)` amortized time.

## Quick Interview Summary

|Collection|Internal Structure|Ordered|Sorted|Duplicate Allowed|
|---|---|---|---|---|
|ArrayList|Dynamic Array|Yes|No|Yes|
|LinkedList|Doubly Linked List|Yes|No|Yes|
|HashMap|Hash Table|No|No|Keys: No|
|HashSet|HashMap|No|No|No|
|TreeMap|Red-Black Tree|Yes|Yes (Keys)|Keys: No|
|TreeSet|TreeMap|Yes|Yes|No|
|PriorityQueue|Binary Heap|Priority Order|Yes (by priority)|Yes|
|ArrayDeque|Circular Array|Yes|No|Yes|



![[57.png]]

![[58.png]]

![[60.png]]

![[61.png]]

![[62.png]]

![[63.png]]

![[64.png]]

![[65.png]]
