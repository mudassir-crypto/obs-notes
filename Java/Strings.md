
String is a sequence of characters.
#### Why is String immutable?
- Security (used in class loading, file paths, URLs)
- Thread-safe
- String pool optimization
- Hashcode caching for better performance

#### What is the String Constant Pool (SCP)?
The String Constant Pool is a special memory area inside the heap where Java stores string literals to avoid creating duplicate objects.
```java
String s1 = "Java";
String s2 = "Java";
```
Only **one object** is created, and both variables refer to it

#### Difference between `String s = "Java"` and `new String("Java")`
```java
String s1 = "Java";
String s2 = new String("Java");
```
- `"Java"` uses the String Pool.
- `new String("Java")` always creates a new object in the heap.

#### Difference between `==` and `.equals()`

```java
String a = "Java";
String b = "Java";
String c = new String("Java");
```
- `a == b` → `true` (same reference)
- `a == c` → `false` (different objects)
- `a.equals(c)` → `true` (same content)

#### What is `intern()`?
`intern()` returns the reference from the String Pool.
```
String s = new String("Java");
String s1 = s.intern();
```

#### Difference between String, StringBuilder, and StringBuffer

|String|StringBuilder|StringBuffer|
|---|---|---|
|Immutable|Mutable|Mutable|
|Thread-safe|No|Yes|
|Slow for modifications|Fast|Slower than StringBuilder|

#### Why is String preferred as a HashMap key?
Because it is immutable, its hashcode never changes after creation, making retrieval reliable.

#### How is `hashCode()` calculated for String?
It is calculated based on the characters and cached after the first computation because Strings are immutable.

#### Common String methods
- `length()`
- `charAt()`
- `substring()`
- `contains()`
- `indexOf()`
- `replace()`
- `split()`
- `trim()`
- `toUpperCase()`
- `toLowerCase()`
- `isEmpty()`
- `isBlank()`

#### How do StringBuilder and StringBuffer work internally?
Both use a **resizable character array** internally. When capacity is exceeded, a larger array is created and the contents are copied.

#### Difference between `isEmpty()` and `isBlank()`

```
"".isEmpty();      // true
"   ".isEmpty();   // false

"".isBlank();      // true
"   ".isBlank();   // true
```