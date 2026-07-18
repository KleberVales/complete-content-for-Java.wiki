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

Most Collections have two constructors that you need to know for the
exam. The following shows them for LinkedList:

```java
var linked1 = new LinkedList<String>();
var linked2 = new LinkedList<String>(linked1);
```
The first says to create an empty LinkedList containing all the defaults.
The second tells Java that we want to make a copy of another
LinkedList. Granted, linked1 is empty in this example, so it isn’t
particularly interesting.

ArrayList has an extra constructor you need to know. We now show the
three constructors.
```java
var list1 = new ArrayList<String>();
var list2 = new ArrayList<String>(list1);
var list3 = new ArrayList<String>(10);
```
The first two are the common constructors you need to know for all
Collections. The final example says to create an ArrayList containing
a specific number of slots, but again not to assign any. You can think of
this as the size of the underlying array.

## 2.4 Working with List Methods

The methods in the List interface are for working with indexes. In
addition to the inherited Collection methods, you should also know the
methods in Table 9.2 for the exam.

**List methods**

Method | Description
-- | --
boolean add(E element) | Adds element to end (available on all Collection APIs).
void add(int index, E element) | Adds element at index and moves the rest toward the end.
E get(int index) | Returns element at index.
int indexOf(Object o) | Returns the index of the first matching element or -1 if not found.
int lastIndexOf(Object o) | Returns the index of the last matching element or -1 if not found.
E remove(int index) | Removes element at index and moves the rest toward the front.
default void replaceAll(UnaryOperator<E> op) | Replaces each element in the list with the result of the operator.
E set(int index, E e) | Replaces the element at index and returns the original. Throws IndexOutOfBoundsException if the index is invalid.
default void sort(Comparator<? super E> c) | Sorts the list. We cover this later in the chapter in the "Sorting Data" section.

The following statements demonstrate most of these methods for working
with a List:

```java
3: List<String> list = new ArrayList<>();
4: list.add("SD"); // [SD]
5: list.add(0, "NY"); // [NY,SD]
6: list.set(1, "FL"); // [NY,FL]
7: System.out.println(list.get(0)); // NY
8: list.remove("NY"); // [FL]
9: list.remove(0); // []
10: list.set(0, "?"); // IndexOutOfBoundsException
```
On line 3, list starts out empty. Line 4 adds an element to the end of the
list. Line 5 adds an element at index 0 that bumps the original index 0 to
index 1. Notice how the ArrayList is now automatically one larger. Line
6 replaces the element at index 1 with a new value.

Line 7 uses the get() method to print the element at a specific index.
Line 8 removes the element matching NY. Finally, line 9 removes the
element at index 0, and list is empty again.

Line 10 throws an IndexOutOfBoundsException because there are no
elements in the List. Since there are no elements to replace, even index 0
isn’t allowed. If line 10 were moved up between lines 4 and 5, the call
would succeed.

The output would be the same if you tried these examples with
LinkedList. Although the code would be less efficient, it wouldn’t be
noticeable until you had very large lists.

Now let’s take a look at the replaceAll() method. It uses a
UnaryOperator that takes one parameter and returns a value of the same
type.
```java
var numbers = Arrays.asList(1, 2, 3);
numbers.replaceAll(x -> x*2);
System.out.println(numbers); // [2, 4, 6]
```
This lambda doubles the value of each element in the list. The
replaceAll() method calls the lambda on each element of the list and
replaces the value at that index.


## 2.5 Searching a List

From Table 9.2, the List interface includes two methods for searching
for elements, indexOf() and lastIndexOf(). They work similarly to
the methods of the same name in the String class:

```java

var list = List.of("peacock", "chicken", "peacock", "turkey");
System.out.println(list.indexOf("peacock")); // 0
System.out.println(list.lastIndexOf("peacock")); // 2
System.out.println(list.indexOf("penguin")); // -1

```
Later in this chapter, we’ll show you how to perform a more efficient
search by first sorting the list and then using the
Collections.binarySearch() method.

## 2.6 Converting from List to an Array

Since an array can be passed as a vararg, Table 9.1 covered how to
convert an array to a List. You should also know how to do the reverse.
Let’s start with turning a List into an array.

```java
13: List<String> list = new ArrayList<>();
14: list.add("hawk");
15: list.add("robin");
16: Object[] objectArray = list.toArray();
17: String[] stringArray = list.toArray(new String[0]);
18: list.clear();
19: System.out.println(objectArray.length); // 2
20: System.out.println(stringArray.length); // 2
```
Line 16 shows that a List knows how to convert itself to an array. The
only problem is that it defaults to an array of class Object. This isn’t
usually what you want. Line 17 specifies the type of the array and does
what we want. The advantage of specifying a size of 0 for the parameter
is that Java will create a new array of the proper size for the return value.
If you like, you can suggest a larger array to be used instead. If the List
fits in that array, it will be returned. Otherwise, a new array will be
created.

Also, notice that line 18 clears the original List. This does not affect
either array. The array is a newly created object with no relationship to
the original List. It is simply a copy.

# 3. Using the Set Interface

You use a Set when you don’t want to allow duplicate entries. For
example, you might want to keep track of the unique animals that you
want to see at the zoo. You aren’t concerned with the order in which you
see these animals, but there isn’t time to see them more than once. You
just want to make sure you see the ones that are important to you and
remove them from the set of outstanding animals to see after you see
them.

Figure shows how you can envision a Set. The main thing that all Set
implementations have in common is that they do not allow duplicates. We
look at each implementation that you need to know for the exam and how
to write code using Set.

<img width="718" height="500" alt="Captura de tela 2026-07-09 130214" src="https://github.com/user-attachments/assets/43aded0c-7dd4-4d35-a51b-3e256269cb54" />


## 3.1 Comparing Set Implementations

<img width="907" height="598" alt="Captura de tela 2026-06-26 074747" src="https://github.com/user-attachments/assets/ae87d031-8be2-49e9-b415-05252843c3cb" />

## 3.2 Working with Set Methods

Like a List, you can create an immutable Set in one line or make a copy
of an existing one.

```java
Set<Character> letters = Set.of('c', 'a', 't');
Set<Character> copy = Set.copyOf(letters);
```
Those are the only extra methods you need to know for the Set interface
for the exam! You do have to know how sets behave with respect to the
traditional Collection methods. You also have to know the differences
between the types of sets. Let’s start with HashSet.

```java
3: Set<Integer> set = new HashSet<>();
4: boolean b1 = set.add(66); // true
5: boolean b2 = set.add(10); // true
6: boolean b3 = set.add(66); // false
7: boolean b4 = set.add(8); // true
8: for (Integer value: set)
9: System.out.print(value + ","); // 66,8,10,
```

The add() methods should be straightforward. They return true unless
the Integer is already in the set. Line 6 returns false, because we
already have 66 in the set, and a set must preserve uniqueness. Line 8
prints the elements of the set in an arbitrary order. In this case, it happens
not to be sorted order or the order in which we added the elements.

Remember that the equals() method is used to determine equality. The
hashCode() method is used to know which bucket to look in so that Java
doesn’t have to look through the whole set to find out whether an object is
there. The best case is that hash codes are unique and Java has to call
equals() on only one object. The worst case is that all implementations
return the same hashCode() and Java has to call equals() on every
element of the set anyway.

Let’s replace line 3 with a LinkedHashSet and see how the output
changes.

```java
3: Set<Integer> set = new LinkedHashSet<>();
```

This time, the code prints the elements in the order they were inserted.

```bash
66,10,8,
```

Finally, we can use a TreeSet on line 3.
```java
3: Set<Integer> set = new TreeSet<>();
```
The elements are now printed out in their natural sorted order.
```bash
8,10,66,
```
Number wrapper types implement the Comparable interface in Java,
which is used for sorting. Later in the chapter, you learn how to create
your own Comparable objects.

# 4. Using the Queue and Deque Interfaces

You use a Queue when elements are added and removed in a specific
order. You can think of a queue as a line. For example, when you want to
enter a stadium and someone is waiting in line, you get in line behind that
person. And if you are British, you get in the queue behind that person,
making this really easy to remember! This is a FIFO (first-in, first-out)
queue.

A Deque (double-ended queue), often pronounced “deck” extends Queue
but is different from a regular queue in that you can insert and remove
elements from both the front (head) and back (tail). Think, “Dr. Woodie
Flowers, come right to the front! You are the only one who gets this
special treatment. Everyone else will have to start at the back of the line.”

You can envision a double-ended queue as shown in Figure 9.5.

<img width="732" height="82" alt="Captura de tela 2026-07-09 130638" src="https://github.com/user-attachments/assets/c20169f1-805f-4bb6-9837-ab74e955ff5f" />

Supposing we are using this as a FIFO queue. Rover is first, which means
he was first to arrive. Bella is last, which means she was last to arrive and
has the longest wait remaining. All queues have specific requirements for
adding and removing the next element. Beyond that, they each offer
different functionality. We look at the implementations you need to know
and the available methods.

## 4.1 Comparing Deque Implementations

<img width="897" height="606" alt="Captura de tela 2026-06-26 075034" src="https://github.com/user-attachments/assets/b6d38f15-fa33-43d7-93a3-b29b9d402ee6" />

## 4.2 Working with Queue and Deque Methods

The Queue interface contains six methods, shown in Table. There are
three capabilities, each with two versions of the methods: one that throws
an exception, and one that uses the return type to convey the same
information. We’ve bolded the ones that throw an exception when
something goes wrong, like trying to read from an empty Queue.

**Queue methods**

Functionality | Methods
-- | --
Add to back | boolean add(E e) boolean offer(E e)
Read from front | E element()  E peek()
Get and remove from front | E remove()E poll()

Let’s look at the following simple queue example:

```java
4: Queue<Integer> queue = new LinkedList<>();
5: queue.add(10);
6: queue.add(4);
7: System.out.println(queue.remove()); // 10
8: System.out.println(queue.peek()); // 4
```
Lines 5 and 6 add elements to the queue. Line 7 asks the first element
waiting the longest to come off the queue. Line 8 checks for the next entry
in the queue while leaving it in place.

Next, we move on to the Deque interface. Since the Deque interface
supports double-ended queues, it inherits all Queue methods and adds
more so that it is clear if we are working with the front or back of the
queue. Table 9.4 shows the methods when using it as a double-ended
queue.

**Deque methods**

Functionality | Methods
-- | --
Add to front | void addFirst(E e)   boolean offerFirst(E e)
Add to back | void addLast(E e)   boolean offerLast(E e)
Read from front | E getFirst()   E peekFirst()
Read from back | E getLast()  E peekLast()
Get and remove from front | E removeFirst()E pollFirst()
Get and remove from back | E removeLast()E pollLast()

Let’s try an example that works with both ends of the queue:
```java
Deque<Integer> deque = new LinkedList<>();
```
This is more complicated, so we use Figure 9.6 to show what the queue
looks like at each step of the code.

Lines 13 and 14 successfully add an element to the front and back of the
queue, respectively. Some queues are limited in size, which would cause
offering an element to the queue to fail. You won’t encounter a scenario
like that on the exam. Line 15 looks at the first element in the queue, but it
does not remove it. Lines 16 and 17 remove the elements from the queue,
one from each end. This results in an empty queue. Lines 18 and 19 try to
look at the first element of the queue, which results in null.

In addition to FIFO queues, there are LIFO (last-in, first-out) queues,
which are commonly referred to as stacks. Picture a stack of plates. You
always add to or remove from the top of the stack to avoid a mess.
Luckily, we can use the same double-ended queue implementations.
Different methods are used for clarity, as shown in Table.

<img width="762" height="463" alt="Captura de tela 2026-07-09 131040" src="https://github.com/user-attachments/assets/d9835b18-fc34-4a68-87d1-4481a71dbde3" />

**Working with a Deque**

**Using a Deque as a stack**

Functionality | Methods
-- | --
Add to the front/top | void push(E e)
Remove from the front/top | E pop()
Get first element | E peek()

Let’s try another one using the Deque as a stack:
```java
Deque<Integer> stack = new ArrayDeque<>();
```
This time, Figure 9.7 shows what the stack looks like at each step of the
code. Lines 13 and 14 successfully put an element on the front/top of the
stack. The remaining code looks at the front as well.

<img width="737" height="430" alt="Captura de tela 2026-07-09 131312" src="https://github.com/user-attachments/assets/e5e22bdd-2863-4850-b5c0-3c246df039d7" />

When using a Deque, it is really important to determine if it is being used
as a FIFO queue, a LIFO stack, or a double-ended queue. To review, a
FIFO queue is like a line of people. You get on in the back and off in the
front. A LIFO stack is like a stack of plates. You put the plate on the top
and take it off the top. A double-ended queue uses both ends.

# 5. Using the Map Interface

You use a Map when you want to identify values by a key. For example,
when you use the contact list in your phone, you look up “George” rather
than looking through each phone number in turn.

You can envision a Map as shown in Figure. You don’t need to know
the names of the specific interfaces that the different maps implement, but
you do need to know that LinkedHashMap is ordered and TreeMap is
sorted.

<img width="701" height="311" alt="Captura de tela 2026-07-09 164329" src="https://github.com/user-attachments/assets/4a7d1213-57e2-44d7-aab0-d0d0eb573b5f" />


## 5.1 Comparing Map Implementations

<img width="850" height="590" alt="Captura de tela 2026-06-26 080345" src="https://github.com/user-attachments/assets/f22416d8-b6c9-444e-8ed8-d1478ee4af48" />

## 5.2 Working with Map Methods

Given that Map doesn’t extend Collection, more methods are specified
on the Map interface. Since there are both keys and values, we need
generic type parameters for both. The class uses K for key and V for value.
The methods you need to know for the exam are in Table 9.6. Some of the
method signatures are simplified to make them easier to understand.

**Map methods**

Method | Description
-- | --
void clear() | Removes all keys and values from the map.
boolean containsKey(Object key) | Returns whether the key is in the map.
boolean containsValue(Object value) | Returns whether the value is in the map.
Set<Map.Entry<K,V>> entrySet() | Returns a Set of key/value pairs.
void forEach(BiConsumer<K, V> action) | Loops through each key/value pair.
V get(Object key) | Returns the value mapped by the key or null if none is mapped.
V getOrDefault(Object key, V defaultValue) | Returns the value mapped by the key or the default value if none is mapped.
boolean isEmpty() | Returns whether the map is empty.
Set<K> keySet() | Returns a Set of all keys.
V merge(K key, V value, BiFunction<V, V, V> func) | Sets the value if the key is not set. Runs the function if the key is set to determine the new value. Removes the entry if the resulting value is null.
V put(K key, V value) | Adds or replaces a key/value pair. Returns the previous value or null.
V putIfAbsent(K key, V value) | Adds the value if the key is not present and returns null. Otherwise, returns the existing value.
V remove(Object key) | Removes and returns the value mapped to the key. Returns null if none.
V replace(K key, V value) | Replaces the value for the given key if the key is set. Returns the original value or null if none.
void replaceAll(BiFunction<K, V, V> func) | Replaces each value with the result of the function.
int size() | Returns the number of entries (key/value pairs) in the map.
Collection<V> values() | Returns a Collection of all values.

While Table 9.6 is a pretty long list of methods, don’t worry; many of the
names are straightforward. Also, many exist as a convenience. For
example, containsKey() can be replaced with a get() call that checks
if the result is null. Which one you use is up to you.

## 5.3 Calling Basic Methods

Let’s start by comparing the behavior of each of the Map classes. Consider
the following method:

```java
void addElementsAndPrint(Map<String, String> map) {

   map.put("koala", "bamboo");
   map.put("lion", "meat");
   map.put("giraffe", "leaf");
   String food = map.get("koala"); // bamboo

   for (String key: map.keySet())
      System.out.print(key + ",");
   }
```

Here we use the put() method to add key/value pairs to the map and
get() to get a value given a key. We also use the keySet() method to
get all the keys. We can then apply this method to each of our three Map
classes.

```java
addElementsAndPrint(new HashMap<>()); // koala,giraffe,lion,
addElementsAndPrint(new LinkedHashMap<>()); // koala,lion,giraffe,
addElementsAndPrint(new TreeMap<>()); // giraffe,koala,lion,
```
Like we saw with the Set classes, HashMap prints the elements in an
arbitrary ordering using the hashCode() of the key. LinkedHashMap
prints the elements in the order in which they were inserted. Finally,
TreeMap prints the elements based on the order of the keys.
Using our HashMap instance, we can try some boolean checks.

```java
System.out.println(map.containsKey("lion")); // true
System.out.println(map.containsValue("lion")); // false
System.out.println(map.size()); // 3
map.clear();
System.out.println(map.size()); // 0
System.out.println(map.isEmpty()); // true
```

The first two lines show that keys and values are checked separately. We
can see that there are three key/value pairs in our map. Then we clear out
the contents of the map and see that there are zero elements and it is
empty.

Do you see why this doesn’t compile?
```java
System.out.println(map.contains("lion")); // DOES NOT COMPILE
```
It doesn’t compile because the contains() method is on the
Collection interface but not the Map interface.

In the following sections, we show Map methods you might not be as
familiar with.

## 5.4 Iterating through a Map

You saw the forEach() method earlier in the chapter. Note that it works
a little differently on a Map. This time, the lambda used by the forEach()
method has two parameters: the key and the value. Let’s look at an
example, shown here:
```java
Map<Integer, Character> map = new HashMap<>();
map.put(1, 'a');
map.put(2, 'b');
map.put(3, 'c');
map.forEach((k, v) -> System.out.println(v));
```
The lambda has both the key and value as the parameters. It happens to
print out the value but could do anything with the key and/or value.
Interestingly, since we don’t care about the key, this particular code could
have been written with the values() method and a method reference
instead.

```java
map.values().forEach(System.out::println);
```
Another way of iterating over the data in a map is using entrySet(),
which returns a set of Map.Entry<K, V> objects. If this type seems a
little strange, don’t worry! This is just a fancy way of storing the key/
value pair in an object. It provides methods to retrieve the key and value
of each pair.

```java
map.entrySet().forEach(e ->
System.out.println(e.getKey() + " " + e.getValue()));
```
In this case, each element e is of type Map.Entry<Integer,
Character>.

## 5.5 Getting Values Safely

The get() method returns null if the requested key is not in the map.
Sometimes you prefer to have a different value returned. Luckily, the
getOrDefault() method makes this easy. Let’s compare the two
methods.

```java
3: Map<Character, String> map = new HashMap<>();
4: map.put('x', "spot");
5: System.out.println("X marks the " + map.get('x'));
6: System.out.println("X marks the " +
map.getOrDefault('x', ""));
7: System.out.println("Y marks the " + map.get('y'));
8: System.out.println("Y marks the " +
map.getOrDefault('y', ""));
```

This code prints the following:
```bash
X marks the spot
X marks the spot
Y marks the null
Y marks the
```

As you can see, lines 5 and 6 have the same output because get() and
getOrDefault() behave the same way when the key is present. They
return the value mapped by that key. Lines 7 and 8 give different output,
showing that get() returns null when the key is not present. By
contrast, getOrDefault() returns the empty string we passed as a
parameter.

## 5.6 Replacing Values

These methods are similar to the List version, except a key is involved:
```java
21: Map<Integer, Integer> map = new HashMap<>();
22: map.put(1, 2);
23: map.put(2, 4);
24: Integer original = map.replace(2, 10); // 4
25: System.out.println(map); // {1=2, 2=10}
26: map.replaceAll((k, v) -> k + v);
27: System.out.println(map); // {1=3, 2=12}
```
Line 24 replaces the value for key 2 and returns the original value. Line
26 calls a function and sets the value of each element of the map to the
result of that function. In our case, we added the key and value together.
Note that replace() and replaceAll() do not modify the Map if it
does not contain the key. Contrast this with put(), which will always
attempt to set a value.

## 5.7 Putting If Absent

The putIfAbsent() method sets a value in the map but skips it if the
value is already set to a non-null value.
```java
Map<String, String> favorites = new HashMap<>();
favorites.put("Jenny", "Bus Tour");
favorites.put("Tom", null);
favorites.putIfAbsent("Jenny", "Tram");
favorites.putIfAbsent("Sam", "Tram");
favorites.putIfAbsent("Tom", "Tram");
System.out.println(favorites); // {Tom=Tram, Jenny=Bus Tour, Sam=Tram}
```
As you can see, Jenny’s value is not updated because one was already
present. Sam wasn’t there at all, so he was added. Tom was present as a
key but had a null value. Therefore, he was updated as well.

## 5.8 Merging Data

The merge() method adds logic of what to choose. Suppose we want to
choose the ride with the longest name. We can write code to express this
by passing a mapping function to the merge() method.
```java
11: BiFunction<String, String, String> mapper = (v1, v2)
12: -> v1.length()> v2.length() ? v1: v2;
13:
14: Map<String, String> favorites = new HashMap<>();
15: favorites.put("Jenny", "Bus Tour");
16: favorites.put("Tom", "Tram");
17:
18: String jenny = favorites.merge("Jenny", "Skyride", mapper);
19: String tom = favorites.merge("Tom", "Skyride", mapper);
20:
21: System.out.println(favorites); // {Tom=Skyride, Jenny=Bus Tour}
22: System.out.println(jenny); // Bus Tour
23: System.out.println(tom); // Skyride
```

The code on lines 11 and 12 takes two parameters and returns a value.
Our implementation returns the one with the longest name. Line 18 calls
this mapping function, and it sees that Bus Tour is longer than Skyride,
so it leaves the value as Bus Tour. Line 19 calls this mapping function
again. This time, Tram is shorter than Skyride, so the map is updated.
Line 21 prints out the new map contents. Lines 22 and 23 show that the
result is returned from merge().

The merge() method also has logic for what happens if null values or
missing keys are involved. In this case, it doesn’t call the BiFunction at
all, and it simply uses the new value.

```java
BiFunction<String, String, String> mapper = (v1, v2) -> v1.length()> v2.length() ? v1 : v2;
Map<String, String> favorites = new HashMap<>();
favorites.put("Sam", null);
favorites.merge("Tom", "Skyride", mapper);
favorites.merge("Sam", "Skyride", mapper);
System.out.println(favorites); // {Tom=Skyride, Sam=Skyride}
```
Notice that the mapping function isn’t called. If it were, we’d have a
NullPointerException. The mapping function is used only when there
are two actual values to decide between.

The final thing to know about merge() is what happens when the
mapping function is called and returns null. The key is removed from the
map when this happens.

```java
BiFunction<String, String, String> mapper = (v1, v2) -> null;
Map<String, String> favorites = new HashMap<>();
favorites.put("Jenny", "Bus Tour");
favorites.put("Tom", "Bus Tour");
favorites.merge("Jenny", "Skyride", mapper);
favorites.merge("Sam", "Skyride", mapper);
System.out.println(favorites); // {Tom=Bus Tour, Sam=Skyride}
```
Tom was left alone since there was no merge() call for that key. Sam
was added since that key was not in the original list. Jenny was removed
because the mapping function returned null.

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




