# 1. Using Common Collection APIs

## 1.1 Understanding Generic Types

## 1.2 Shortening Generics Code

## 1.3 Applying the Diamond Operator

## 1.4 Applying var

## 1.5 Methods

### 1.5.1 Adding Data
### 1.5.2 Removing Data
### 1.5.3 Counting Elements
### 1.5.4 Clearing the Collection
### 1.5.5 Checking Contents
### 1.5.6 Removing with Conditions

## 1.6 Iterating on a Collection

## 1.7 Determining Equality

# 2. Using the List Interface

## 2.1 Comparing List Implementations

## 2.2 Creating a List with a Factory

## 2.3 Creating a List with a Constructor

## 2.4 Working with List Methods

## 2.5 Searching a List

## 2.6 Converting from List to an Array

# 3. Using the Set Interface

## 3.1 Comparing Set Implementations

## 3.2 Working with Set Methods

# 4. Using the Queue and Deque Interfaces

## 4.1 Comparing Deque Implementations

## 4.2 Working with Queue and Deque Methods

# 5. Using the Map Interface

## 5.1 Comparing Map Implementations

## 5.2 Working with Map Methods

## 5.3 Calling Basic Methods

## 5.4 Iterating through a Map

## 5.5 Getting Values Safely

## 5.6 Replacing Values

## 5.7 Putting If Absent

## 5.8 Merging Data

# 6. Sorting Data

## 6.1 Creating a Comparable Class

## 6.2 Designing a compareTo() method

## 6.3 Casting the compareTo() Argument

## 6.4 Checking for null

## 6.5 Keeping compareTo() and equals() Consistent

## 6.6 Comparing Data with a Comparator

## 6.7 Comparing Comparable and Comparator

## 6.7 Comparing Multiple Fields

## 6.8 Sorting and Searching

## 6.9 Sorting a List

# 7. Sequenced Collections

## 7.1 SequencedCollection

## 7.2 SequencedSet

## 7.3 SequencedMap


---

||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

---

# 1. Using Common Collection APIs

## 1.1 Understanding Generic Types

## 1.2 Shortening Generics Code

## 1.3 Applying the Diamond Operator

## 1.4 Applying var

## 1.5 Methods

### 1.5.1 Adding Data
### 1.5.2 Removing Data
### 1.5.3 Counting Elements
### 1.5.4 Clearing the Collection
### 1.5.5 Checking Contents
### 1.5.6 Removing with Conditions

## 1.6 Iterating on a Collection

## 1.7 Determining Equality

# 2. Using the List Interface

## 2.1 Comparing List Implementations

<img width="887" height="676" alt="Captura de tela 2026-06-26 074022" src="https://github.com/user-attachments/assets/73af6bc1-2451-43cf-bb23-8d18c6a6fc9b" />

## 2.2 Creating a List with a Factory

When you create a List of type ArrayList or LinkedList, you know
the type. There are a few special methods where you get a List back but
don’t know the type. These methods let you create a List including data
in one line using a factory method. This is convenient, especially when
testing. Some of these methods return an immutable object. As we saw in
Chapter 6, “Class Design,” an immutable object cannot be changed or
modified. Table 9.1 summarizes these three methods to create a list.

**Factory methods to create a List**

Method | Description | Can add elements? | Can replace elements? | Can delete elements?
-- | -- | -- | -- | --
Arrays.asList(varargs) | Returns fixed-size list backed by an array | No | Yes | No
List.of(varargs) | Returns immutable list | No | No | No
List.copyOf(collection) | Returns immutable list with copy of original collection's values | No | No | No

Let’s take a look at an example of these three methods:

```java
16: String[] array = new String[] {"a", "b", "c"};
17: List<String> asList = Arrays.asList(array); // [a, b, c]
18: List<String> of = List.of(array); // [a, b, c]
19: List<String> copy = List.copyOf(asList); // [a, b, c]
20:
21: array[0] = "z";
22:
23: System.out.println(asList); // [z, b, c]
24: System.out.println(of); // [a, b, c]
25: System.out.println(copy); // [a, b, c]
26:
27: asList.set(0, "x");
28: System.out.println(Arrays.toString(array)); // [x, b, c]
```

Line 17 creates a List that is backed by an array. Line 21 changes the
array, and line 23 reflects that change. Lines 27 and 28 show the other
direction where changing the List updates the underlying array. Lines 18
and 19 each create an immutable List.

When run independently, the following shows both types are immutable
by throwing an exception when trying to set a value.

```java
of.set(0, "y"); // UnsupportedOperationException
copy.set(0, "y"); // UnsupportedOperationException
```

Similarly, each of the following lines throws an exception when adding or
removing a value:

```java
asList.add("z"); // UnsupportedOperationException
of.remove(0); // UnsupportedOperationException
copy.remove(0); // UnsupportedOperationException
```

## 2.3 Creating a List with a Constructor

## 2.4 Working with List Methods

## 2.5 Searching a List

## 2.6 Converting from List to an Array

# 3. Using the Set Interface

## 3.1 Comparing Set Implementations

<img width="907" height="598" alt="Captura de tela 2026-06-26 074747" src="https://github.com/user-attachments/assets/ae87d031-8be2-49e9-b415-05252843c3cb" />

## 3.2 Working with Set Methods

# 4. Using the Queue and Deque Interfaces

## 4.1 Comparing Deque Implementations

<img width="897" height="606" alt="Captura de tela 2026-06-26 075034" src="https://github.com/user-attachments/assets/b6d38f15-fa33-43d7-93a3-b29b9d402ee6" />

## 4.2 Working with Queue and Deque Methods

# 5. Using the Map Interface

## 5.1 Comparing Map Implementations

<img width="850" height="590" alt="Captura de tela 2026-06-26 080345" src="https://github.com/user-attachments/assets/f22416d8-b6c9-444e-8ed8-d1478ee4af48" />

## 5.2 Working with Map Methods

## 5.3 Calling Basic Methods

## 5.4 Iterating through a Map

## 5.5 Getting Values Safely

## 5.6 Replacing Values

## 5.7 Putting If Absent

## 5.8 Merging Data

# 6. Sorting Data

## 6.1 Creating a Comparable Class

## 6.2 Designing a compareTo() method

## 6.3 Casting the compareTo() Argument

## 6.4 Checking for null

## 6.5 Keeping compareTo() and equals() Consistent

## 6.6 Comparing Data with a Comparator

## 6.7 Comparing Comparable and Comparator

## 6.7 Comparing Multiple Fields

## 6.8 Sorting and Searching

## 6.9 Sorting a List

# 7. Sequenced Collections

New to Java 21 are sequenced collections, which includes the three
interfaces

   - SequencedCollection

   - SequencedSet

   - SequencedMap

A sequenced collection is a collection in which the encounter order is
well-defined. By encounter order, it means all of the elements can be read
in a repeatable way. While the elements of the collection may be sorted, it
is not required.

## 7.1 Working with SequencedCollection

Let’s start with the simplest example of a sequenced collection, one
you’ve been working with throughout this book. An ArrayList is a
SequencedCollection, as its first and last elements are well-defined, as
is the ordering of all elements in between.

Table includes various methods available on a
SequencedCollection.

**SequencedCollection Methods**
| Method | Description |
|---|---|
| addFirst(E e) | Adds element as the first element in the collection |
| addLast(E e) | Adds element as the last element in the collection |
| getFirst() | Retrieves the first element in the collection |
| getLast() | Retrieves the last element in the collection |
| removeFirst() | Removes the first element in the collection |
| removeLast() | Removes the last element in the collection |
| reversed() | Returns a reverse-ordered view of the collection |

For ArrayList, it should be pretty obvious how most of these methods
are implemented. For example, to add or retrieve the first element in the
list, you could call the add(0,e) and get(0), respectively. The purpose
of the SequencedCollection interface isn’t necessarily to add new
functionality, but to make it easier to work with related types. For
example, let’s say we have the following method that welcomes the next
visitor to the zoo:

```java
public void welcomeNext(SequencedCollection<String> visitors) {
   System.out.println("Welcome to the Zoo! " + visitors.getFirst());
   visitors.removeFirst();
}
```

We can now apply various sequenced collections to this method:

```java
var visitArrayList = new ArrayList<String>(List.of("Huey", "Dewey", "Louie"));
var visitLinkedList = new LinkedList<String>(List.of("Moe", "Larry", "Shemp"));
var visitTreeSet = new TreeSet<String>(Set.of("Alvin", "Simon", "Theodore"));

welcomeNext(visitArrayList); // Welcome to the Zoo! Huey
welcomeNext(visitLinkedList); // Welcome to the Zoo! Moe
welcomeNext(visitTreeSet); // Welcome to the Zoo! Alvin
```

Sequenced collections grant us the ability to work with lots of different
types that all have a well-defined encounter order. Using some of the
other methods from Table 9.11, we can even rearrange the elements.

```java
public void moveToEnd(SequencedCollection<String> visitors) {
    visitors.addLast(visitors.removeFirst());
} 
```

What happens if we call this new method on another group of collections?

```java

var visitArrayList = new ArrayList<String>( List.of("Bluey", "Bingo", "Socks"));
var visitLinkedList = new LinkedList<String>(List.of("Garfield", "Odie"));
var visitTreeSet = new TreeSet<String>(Set.of("Tom", "Jerry"));

moveToEnd(visitArrayList);
welcomeNext(visitArrayList); // Welcome to the Zoo! Bingo
moveToEnd(visitLinkedList);
welcomeNext(visitLinkedList); // Welcome to the Zoo! Odie
moveToEnd(visitTreeSet); // java.lang.UnsupportedOperationException
welcomeNext(visitTreeSet);

```

Uh-oh, why didn’t the last example work? Just because a method
implements SequencedCollection doesn’t mean the class supports all
of the methods in Table. In this example, the addLast() call fails at
runtime because you can’t insert an item at the end of a sorted structure.
Doing so could violate the comparator within the TreeSet.

A SequencedSet is a subtype of SequencedCollection; therefore, it
inherits all its methods. It only applies to SequencedCollection classes
that also implement Set, such as LinkedHashSet and TreeSet.





## 7.2 SequencedSet

## 7.3 Working with SequencedMap

As you can probably guess, a SequencedMap is a Map with a defined
encounter order. We define common methods in Table.

**Common SequencedMap Methods**
| Method | Description |
|---|---|
| firstEntry() | Retrieves the first key/value pair in the map |
| lastEntry() | Retrieves the last key/value pair in the map |
| pollFirstEntry() | Removes and retrieves the first key/value pair in the map |
| pollLastEntry() | Removes and retrieves the last key/value pair in the map |
| putFirst(K k, V v) | Adds the key/value pair as the first element in the map |
| putLast(K k, V v) | Adds the key/value pair as the last element in the map |
| reversed() | Returns a reverse-ordered view of the map |

Let’s define a method for working with SequencedMap.

```java
public void welcomeNext(SequencedMap<String, String> visitors) {
   System.out.println("Welcome to the Zoo! " +
       visitors.pollFirstEntry());
}
```

What do you think the following snippet prints?

```java
var visitHashMap = new HashMap<String,String>(Map.of("1", "Yakko", "2", "Wakko", "3", "Dot"));
welcomeNext(visitHashMap);
```

Trick question! It actually doesn’t compile. Like we explained with
HashSet earlier, a HashMap does not have an ordering, so it cannot be
used as a SequencedMap. What about this example?

```java
var visitTreeMap = new TreeMap<String,String>( Map.of("Pink", "Blossom", "Green", "Buttercup",
"Blue", "Bubbles"));
welcomeNext(visitTreeMap);
```

If you guessed Welcome to the Zoo! Blue=Bubbles, then you were
paying attention when we covered TreeMap. A TreeMap sorts things by
the natural order of its keys, not the order in which they were added to the
map. Since Blue is the first key in sorted order, it is the first pair printed.




