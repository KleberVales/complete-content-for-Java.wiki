# Returning an Optional

### Creating an Optional

### Dealing with an Empty Optional

# Using Streams

### Understanding the Pipeline Flow

### Creating Stream Sources

- Creating Finite Streams
- Creating Infinite Streams

### Using Common Terminal Operations

- Counting
- Finding the Minimum and Maximum
- Finding a Value
- Matching
- Iterating
- Reducing
- Collecting

### Using Common Intermediate Operations

- Filtering
- Removing Duplicates
- Restricting by Position
- Mapping
- Using flatMap
- Sorting
- Taking a Peek
- Putting Together the Pipeline

# Working with Primitive Streams

### Creating Primitive Streams

### Mapping Streams

### Using Optional with Primitive Streams

### Summarizing Statistics

# Working with Advanced Stream Pipeline Concepts

### Linking Streams to the Underlying Data

### Chaining Optionals

### Collecting Results

### Using Basic Collectors

### Collecting into Maps

### Grouping, Partitioning, and Mapping

### Teeing Collectors

### Using a Spliterator


|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\
//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

# Returning an Optional

### Creating an Optional

### Dealing with an Empty Optional

# Using Streams

### Understanding the Pipeline Flow

### Creating Stream Sources

- Creating Finite Streams
- Creating Infinite Streams

### Using Common Terminal Operations

- Counting
- Finding the Minimum and Maximum
- Finding a Value
- Matching
- Iterating

public void forEach(Consumer<? super T> action)

- Reducing
- Collecting

### Using Common Intermediate Operations

- Filtering
- Removing Duplicates
- Restricting by Position
- Mapping
- Using flatMap
- Sorting
- Taking a Peek

public Stream<T> peek(Consumer<? super T> action)

- Putting Together the Pipeline

# Working with Primitive Streams

### Creating Primitive Streams

### Mapping Streams

### Using Optional with Primitive Streams

### Summarizing Statistics

# Working with Advanced Stream Pipeline Concepts

### Linking Streams to the Underlying Data

What do you think this outputs?

```java
25: var cats = new ArrayList<String>();
26: cats.add("Annie");
27: cats.add("Ripley");
28: var stream = cats.stream();
29: cats.add("KC");
30: System.out.println(stream.count());
```

The correct answer is 3. Lines 25–27 create a List with two elements.
Line 28 requests that a stream be created from that List. Remember that
streams are lazily evaluated. This means the stream isn’t created on line
28. An object is created that knows where to look for the data when it is
needed. On line 29, the List gets a new element. On line 30, the stream
pipeline sees three elements when it runs giving us that count.

### Chaining Optionals

By now, you are familiar with the benefits of chaining operations in a
stream pipeline. A few of the intermediate operations for streams are
available for Optional, as shown in Table.

**Advanced Optional instance methods**
| Method | When Optional is empty | When Optional contains value |
|---|---|---|
| filter(Predicate p) | Returns empty Optional | Returns Optional containing the element if it matches the Predicate, otherwise empty Optional |
| flatMap(Function f) | Returns empty Optional | Returns Optional with Function applied to the element. Return type of Function must inherit Optional. |
| map(Function f) | Returns empty Optional | Returns Optional with Function applied to the element |

Suppose you are given an Optional<Integer> and asked to print the
value, but only if it is a three-digit number. Without functional
programming, you could write the following:

```java
private static void threeDigit(Optional<Integer> optional) {
   if (optional.isPresent()) { // outer if
       var num = optional.get();
       var string = "" + num;
     
       if (string.length() == 3) // inner if
           System.out.println(string);
    }
}
```

This works, but it contains nested if statements. That’s extra complexity.
Let’s try this again with functional programming:

```java
private static void threeDigit(Optional<Integer> optional) {

   optional.map(n -> "" + n) // part 1
     .filter(s -> s.length() == 3) // part 2
        .ifPresent(System.out::println); // part 3
}
```

This is much shorter and more expressive. With lambdas, the exam is
fond of carving up a single statement and identifying the pieces with a
comment. We’ve done that here to show what happens with both the
functional programming and nonfunctional programming approaches.

Suppose that we are given an empty Optional. The first approach returns
false for the outer if statement. The second approach sees an empty
Optional and has both map() and filter() pass it through. Then
ifPresent() sees an empty Optional and doesn’t call the Consumer
parameter.

The next case is where we are given an Optional.of(4). The first
approach returns false for the inner if statement. The second approach
maps the number 4 to "4". The filter() then returns an empty
Optional since the filter doesn’t match, and ifPresent() doesn’t call
the Consumer parameter.

The final case is where we are given an Optional.of(123). The first
approach returns true for both if statements. The second approach maps
the number 123 to "123". The filter() then returns the same
Optional, and ifPresent() now does call the Consumer parameter.

Now suppose that we wanted to get an Optional<Integer> representing
the length of the String contained in another Optional. Easy enough:

```java
Optional<Integer> result = optional.map(String::length);
```

What if instead we had a helper method that takes a String and did the
logic of calculating something for us? It would return
Optional<Integer>, such as this:

```java

public static Optional<Integer> calculator(String text){
   // Calculation logic here
}

```
Using map to call it doesn’t work:

```java
Optional<Integer> result = optional
   .map(ChainingOptionals::calculator); // DOES NOT COMPILE
```

The problem is that calculator returns Optional<Integer>. The map()
method adds another Optional, giving us
Optional<Optional<Integer>>. Well, that’s no good. The solution is
to call flatMap(), instead:

```java
Optional<Integer> result = optional
  .flatMap(ChainingOptionals::calculator);
```

This one works because flatMap removes the unnecessary layer. In other
words, it flattens the result. Chaining calls to flatMap() is useful when
you want to transform one Optional type to another.

### Collecting Results

You’re almost finished learning about streams. The last topic builds on
what you’ve learned so far to group the results. Early in the chapter, you
saw the collect() terminal operation. There are many predefined
collectors, including those shown in Table. These collectors are
available via static methods on the Collectors class. We look at the
different types of collectors in the following sections. We left out the
generic types for simplicity.

**Examples of grouping/partitioning collectors**
| Collector | Description | Return value when passed to collect |
|---|---|---|
| averagingDouble(ToDoubleFunction f) | Calculates average for three core primitive types | Double |
| averagingInt(ToIntFunction f) | Calculates average for three core primitive types | Double |
| averagingLong(ToLongFunction f) | Calculates average for three core primitive types | Double |
| counting() | Counts number of elements | Long |
| filtering(Predicate p, Collector c) | Applies filter before calling downstream collector | R |
| groupingBy(Function f) | Creates map grouping by specified function with optional map type supplier and optional downstream collector of type D | Map<K, List<T>> |
| groupingBy(Function f, Collector dc) |  | Map<K, List<D>> |
| groupingBy(Function f, Supplier s, Collector dc) |  | Map<K, List<D>> |
| joining(CharSequence cs) | Creates single String using cs as delimiter between elements if one is specified | String |
| maxBy(Comparator c) | Finds largest elements | Optional<T> |
| minBy(Comparator c) | Finds smallest elements | Optional<T> |
| mapping(Function f, Collector dc) | Adds another level of collectors | Collector |
| partitioningBy(Predicate p) | Creates map grouping by specified predicate with optional further downstream collector | Map<Boolean, List<T>> |
| partitioningBy(Predicate p, Collector dc) | Creates map grouping by specified predicate with optional further downstream collector | Map<Boolean, List<T>> |
| summarizingDouble(ToDoubleFunction f) | Calculates average, min, max, etc. | DoubleSummaryStatistics |
| summarizingInt(ToIntFunction f) | Calculates average, min, max, etc. | IntSummaryStatistics |
| summarizingLong(ToLongFunction f) | Calculates average, min, max, etc. | LongSummaryStatistics |
| summingDouble(ToDoubleFunction f) | Calculates sum for our three core primitive types | Double |
| summingInt(ToIntFunction f) | Calculates sum for our three core primitive types | Integer |
| summingLong(ToLongFunction f) | Calculates sum for our three core primitive types | Long |
| teeing(Collector c1, Collector c2, BiFunction f) | Works with results of two collectors to create new type | R |
| toList() | Creates arbitrary type of list or set | List |
| toSet() | Creates arbitrary type of list or set | Set |
| toCollection(Supplier s) | Creates Collection of specified type | Collection |
| toMap(Function k, Function v) | Creates map using functions to map keys, values, optional merge function, and optional map type supplier | Map |
| toMap(Function k, Function v, BinaryOperator m) | Creates map using functions to map keys, values, optional merge function, and optional map type supplier | Map |
| toMap(Function k, Function v, BinaryOperator m, Supplier s) | Creates map using functions to map keys, values, optional merge function, and optional map type supplier | Map |

There is one more collector called reducing(). You don’t need

### Using Basic Collectors

### Collecting into Maps

### Grouping, Partitioning, and Mapping

### Teeing Collectors

### Using a Spliterator

---

Practice Set 1: 07, 14, 45, 52, 53, 57

Practice Set 2: 25, 30, 40, 46, 53, 57


