# Using Common Collection APIs

### Understanding Generic Types

### Shortening Generics Code

### Applying the Diamond Operator

### Applying var

### Methods

- Adding Data
- Removing Data
- Counting Elements
- Clearing the Collection
- Checking Contents
- Removing with Conditions

### Iterating on a Collection

### Determining Equality

# Using the List Interface

### Comparing List Implementations

### Creating a List with a Factory

### Creating a List with a Constructor

### Working with List Methods

### Searching a List

### Converting from List to an Array

# Using the Set Interface

### Comparing Set Implementations

### Working with Set Methods

# Using the Queue and Deque Interfaces

### Comparing Deque Implementations

### Working with Queue and Deque Methods

# Using the Map Interface

### Comparing Map Implementations

### Working with Map Methods

### Calling Basic Methods

### Iterating through a Map

### Getting Values Safely

### Replacing Values

### Putting If Absent

### Merging Data

# Sorting Data

### Creating a Comparable Class

### Designing a compareTo() method

### Casting the compareTo() Argument

### Checking for null

### Keeping compareTo() and equals() Consistent

### Comparing Data with a Comparator

### Comparing Comparable and Comparator

### Comparing Multiple Fields

### Sorting and Searching

### Sorting a List

# Sequenced Collections

### SequencedCollection

### SequencedSet

### SequencedMap


<br> <br> <br>

||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||


# Using Common Collection APIs

### Understanding Generic Types

### Shortening Generics Code

### Applying the Diamond Operator

### Applying var

### Methods

- Adding Data
- Removing Data
- Counting Elements
- Clearing the Collection
- Checking Contents
- Removing with Conditions

### Iterating on a Collection

### Determining Equality

# Using the List Interface

### Comparing List Implementations

### Creating a List with a Factory

### Creating a List with a Constructor

### Working with List Methods

### Searching a List

### Converting from List to an Array

# Using the Set Interface

### Comparing Set Implementations

### Working with Set Methods

# Using the Queue and Deque Interfaces

### Comparing Deque Implementations

### Working with Queue and Deque Methods

# Using the Map Interface

<img width="882" height="647" alt="Captura de tela 2026-06-18 072923" src="https://github.com/user-attachments/assets/4f7a60d2-dee9-4ef1-bbd5-88dd95719ab9" />


### Comparing Map Implementations

**Map**\
Order: Map is an interface, and the ordering depends on the implementation.\
Null: Yes, but it depends on the implementation.\
Priority: key-value contract

- Main methods:
   - Adding / Updating
      - map.put(key, value)        // adds or replaces
      - map.putIfAbsent(key, value) // only adds if key doesn't exist
      - map.putAll(otherMap)       // copies all entries from another map
   - Retrieving
      - map.get(key)                        // returns value or null
      - map.getOrDefault(key, defaultValue) // returns value or default if not found
   - Removing
      - map.remove(key)          // removes by key
      - map.remove(key, value)   // removes only if key maps to that value
      - map.clear()              // removes all entries
   - Checking
      - map.containsKey(key)     // true if key exists
      - map.containsValue(value) // true if value exists (O(n))
      - map.isEmpty()            // true if no entries
      - map.size()               // number of entries
   - Iterating
      - map.keySet()             // Set of all keys
      - map.values()             // Collection of all values
      - map.entrySet()           // Set of Map.Entry (key + value pairs)
   - Useful utility methods (Java 8+)
      - map.forEach((k, v) -> System.out.println(k + "=" + v));
      - map.compute(key, (k, v) -> v == null ? 1 : v + 1);     // compute new value
      - map.merge(key, 1, Integer::sum);                         // merge with existing
      - map.replaceAll((k, v) -> v * 2);                         // update all values

**HashMap**\
Order: No order\
Null: one null key, many null values\
Priority: Performance — specifically O(1) lookup.
The entire internal design (array + hashcode → index) exists for one purpose: find any element instantly without scanning the collection.

- Main methods: none

- Class structure
   1. The main array
      ```java
         public class HashMap<K,V> extends AbstractMap<K,V> {
    
            Node<K,V>[] table;      // the main array — starts null, initialized on first put
            int size;               // number of key-value pairs
            int threshold;          // size limit before resize (capacity * loadFactor)
            float loadFactor;       // default 0.75
            int modCount;           // counts structural modifications (for iterators)
         }
       ```
   2. Node — basic linked list bucket
      ```java
      static class Node<K,V> implements Map.Entry<K,V> {
         final int hash;      // cached hashcode of key
         final K key;
         V value;
         Node<K,V> next;      // pointer to next node (collision chain)
      }
      ```
      Used when a bucket has fewer than 8 nodes.
   3. TreeNode — red-black tree node (Java 8+)
      ```java
         static final class TreeNode<K,V> extends LinkedHashMap.Entry<K,V> {
            TreeNode<K,V> parent;
            TreeNode<K,V> left;
            TreeNode<K,V> right;
            TreeNode<K,V> prev;
            boolean red;
         }
       ```
       Used when a bucket grows beyond 8 nodes — replaces the linked list for O(log n) performance.

- Operation
   - get
      - Calculates the hash of the key
      - Finds the bucket index
      - Searches inside the bucket
         - if multiple nodes (collision) → walks the chain -> compares keys


**SequencedMap**\
Order: Yes, but it depends on the implementation.\
Null: Yes, but it depends on the implementation.\
Priority: define a contract for maps that have a meaningful order

- Main methods
   - Map.Entry<K,V> firstEntry();
   - Map.Entry<K,V> lastEntry();
   - Map.Entry<K,V> pollFirstEntry();  // removes and returns first
   - Map.Entry<K,V> pollLastEntry();   // removes and returns last
   - V putFirst(K k, V v);
   - V putLast(K k, V v);
   - SequencedMap<K,V> reversed();     // reversed view of the map

**LinkedHashMap**\
Order: keeps insertion order\
Null: one null key, many null value\
Priority: Speed + insertion order — that is the exact balance it strikes.

- Main methods: none

**TreeMap**\
Order: natural order\
Null: value only\
Priority: Sorted keys — that is the single defining priority of TreeMap.\
Internally uses a red-black tree — a self-balancing binary search tree. Every put keeps the tree balanced so keys are always in sorted order

### Working with Map Methods

### Calling Basic Methods

### Iterating through a Map

### Getting Values Safely

### Replacing Values

### Putting If Absent

### Merging Data

# Sorting Data

### Creating a Comparable Class

### Designing a compareTo() method

### Casting the compareTo() Argument

### Checking for null

### Keeping compareTo() and equals() Consistent

### Comparing Data with a Comparator

### Comparing Comparable and Comparator

### Comparing Multiple Fields

### Sorting and Searching

### Sorting a List

# Sequenced Collections

### SequencedCollection

### SequencedSet

### SequencedMap


