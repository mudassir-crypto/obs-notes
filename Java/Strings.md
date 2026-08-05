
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

### Problem Solving
##### 1. Reverse String
```java
String str = "Hello";
String reverse = new StringBuilder(str).reverse().toString();
System.out.println(reverse);
```

##### 2. Palindrome
```java
String str = "madam";

// one method => O(n)
String reverse = new StringBuilder(str).reverse().toString();
if (str.equals(reverse)) {
    System.out.println("Palindrome");
} else {
    System.out.println("Not Palindrome");
}

// 2nd method => O(log n)
boolean palindrome = true;
for (int i = 0; i < str.length() / 2; i++) {
    if(str.charAt(i) != str.charAt(str.length()-1-i)){
        palindrome = false;
        break; 
    }
}
System.out.println(palindrome);
```

##### 3. Count vowels and Consonants
```java
String str = "Hello";

int vowel = 0;
int consonants = 0;

for(Character ch: str.toCharArray()){
    if(Character.isLetter(ch)){
        if("aeiou".indexOf(ch) > -1){
          vowel++;
        } else {
          consonants++;
        }
    }
}
System.out.println("Vowels: " + vowel +"\nConsonants: " + consonants);
```

##### 4. Find Duplicate Characters
```java
 String str = "programming";

HashMap<Character, Integer> map = new HashMap<>();
for (char ch : str.toCharArray()) {
    map.put(ch, map.getOrDefault(ch, 0) + 1);
}

for (char ch : map.keySet()) {
    if (map.get(ch) > 1) {
        System.out.println(ch + ": " + map.get(ch));
    }
}
```

##### 5. Anagram
```java
String str1 = "listen";
String str2 = "silent";

char[] a = str1.toCharArray();
char[] b = str2.toCharArray();

Arrays.sort(a);
Arrays.sort(b);

System.out.println(Arrays.equals(a, b));
```

##### 6. Remove Duplicate Characters
```java
String str = "programming";

LinkedHashSet<Character> set = new LinkedHashSet<>();
for(char ch: str.toCharArray()){
	set.add(ch);
}
StringBuilder sb = new StringBuilder();
for(char ch: set){
    sb.append(ch);
}
System.out.println(sb);
```

##### 7. First Non-Repeating Character
```java
String str = "swiss";

HashMap<Character, Integer> map = new HashMap<>();
for (char ch : str.toCharArray()) {
    map.put(ch, map.getOrDefault(ch, 0) + 1);
}

for (char ch : map.keySet()) {
    if (map.get(ch) == 1) {
        System.out.println(ch);
        break;
    }
}
```