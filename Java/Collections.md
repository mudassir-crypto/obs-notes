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


![[66.png]]
![[68.png]]
![[67.png]]


![[69.png]]

![[70.png]]

```java
 for (Map.Entry<String, Integer> entry : map.entrySet()) {
    String key = entry.getKey();
    Integer value = entry.getValue();
    System.out.println(key + " => " + value);
}

map.entrySet().forEach(entry -> { 
  System.out.println(entry.getKey() + " => " + entry.getValue()); 
});
```

![[71.png]]

![[72.png]]

```java
// Movie class implements Comparable interface to define default sorting
class Movie implements Comparable<Movie> {
    private String name; 
    private double rating;
    private int year; 

    public Movie(String name, double rating, int year) {
        this.name = name;
        this.rating = rating;
        this.year = year;
    }

    // Implementation of the compareTo method for default sorting by year
    public int compareTo(Movie m) {
        // Sort movies in ascending order of year
        return this.year - m.year; 
    }

    public String getName() {
        return name;
    }

    public double getRating() {
        return rating;
    }

    public int getYear() {
        return year;
    }
}

public class Geeks {
    public static void main(String[] args) {
        // Create a list of movies
        ArrayList<Movie> l = new ArrayList<>();
        l.add(new Movie("Star Wars", 8.7, 1977));
        l.add(new Movie("Empire Strikes Back", 8.8, 1980));
        l.add(new Movie("Return of the Jedi", 8.4, 1983));

        // Sort movies using Comparable's compareTo method by year
        Collections.sort(l);

        // Display the sorted list of movies
        System.out.println("Movies after sorting by year:");
        for (Movie m : l) {
            System.out.println(m.getName() + " " + m.getRating() + " " + m.getYear());
        }
    }
}
```

```java

class Movie {
    private String name; 
    private double rating; 
    private int year;    

    public Movie(String name, double rating, int year) {
        this.name = name;
        this.rating = rating;
        this.year = year;
    }

    public String getN() { 
      return name; 
    } 
    public double getR() { 
      return rating; 
    } 
    public int getY() { 
      return year; 
    }    
}

// Comparator to sort movies by rating
class Rating implements Comparator<Movie> {
    public int compare(Movie m1, Movie m2) {
      
        // Sort by rating in descending order
        return Double.compare(m2.getR(), m1.getR());
    }
}

// Comparator to sort movies by name
class NameCompare implements Comparator<Movie> {
    public int compare(Movie m1, Movie m2) {
      
        // Sort by name in alphabetical order
        return m1.getN().compareTo(m2.getN()); 
    }
}

// Main class 
public class Geeks {
    public static void main(String[] args) {
      
        // Create a list of movies 
        ArrayList<Movie> m = new ArrayList<>();
        m.add(new Movie("Force Awakens", 8.3, 2015));
        m.add(new Movie("Star Wars", 8.7, 1977));
        m.add(new Movie("Empire Strikes Back", 8.8, 1980));

        // Sort movies by rating and display all
        Collections.sort(m, new Rating());
        System.out.println("Movies sorted by rating:");
        for (Movie m1 : m) {
            System.out.println(m1.getR() + " " + m1.getN() + " " + m1.getY());
        }

        // Sort movies by name and display all
        Collections.sort(m, new NameCompare());
        System.out.println("\nMovies sorted by name:");
        for (Movie m1 : m) {
            System.out.println(m1.getN() + " " + m1.getR() + " " + m1.getY());
        }
        
        Collections.sort(m, (m1, m2) -> {
            return Integer.compare(m1.getY(), m2.getY());
        });
        
        System.out.println("\nMovies sorted by year:");
        for (Movie m1 : m) {
            System.out.println(m1.getN() + " " + m1.getR() + " " + m1.getY());
        }      
    }
}
```