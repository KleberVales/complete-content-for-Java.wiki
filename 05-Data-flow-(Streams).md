# 1. Returning an Optional

## 1.1 Creating an Optional
## 1.2 Dealing with an Empty Optional

# 2. Using Streams

## 2.1 Understanding the Pipeline Flow
## 2.2 Creating Stream Sources

### 2.2.1 Creating Finite Streams
### 2.2.2

## 2.3 Using Common Terminal Operations

### 2.3.1 Counting
### 2.3.2 Finding the Minimum and Maximum
### 2.3.3 Finding a Value
### 2.3.4 Matching
### 2.3.5 Iterating
### 2.3.6 Reducing
### 2.3.7 Collecting

## 2.4 Using Common Intermediate Operations

### 2.4.1 Filtering
### 2.4.2 Removing Duplicates
### 2.4.3 Restricting by Position
### 2.4.4 Mapping
### 2.4.5 Using flatMap
### 2.4.6 Sorting
### 2.4.7 Taking a Peek

## 2.5 Putting Together the Pipeline

# 3. Working with Primitive Streams

## 3.1 Creating Primitive Streams
## 3.2 Mapping Streams
## 3.3 Using Optional with Primitive Streams
## 3.4 Summarizing Statistics

# 4. Working with Advanced Stream Pipeline Concepts

## 4.1 Linking Streams to the Underlying Data
## 4.2 Chaining Optionals
## 4.3 Collecting Results
## 4.4 Using Basic Collectors
## 4.5 Collecting into Maps
## 4.6 Grouping, Partitioning, and Mapping
## 4.7 Teeing Collectors
## 4.8 Using a Spliterator




|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\
//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

# 1. Returning an Optional

Suppose that you are taking an introductory Java class and receive scores
of 90 and 100 on the first two exams. Now, we ask you what your average
is. An average is calculated by adding the scores and dividing by the
number of scores, so you have (90+100)/2. This gives 190/2, so you
answer with 95. Great!

Now suppose that you are taking your second class on Java, and it is the
first day of class. We ask you what your average is in this class that just
started. You haven’t taken any exams yet, so you don’t have anything to
average. It wouldn’t be accurate to say that your average is zero. That
sounds bad and isn’t true. There simply isn’t any data, so you don’t have
an average.

How do we express this “we don’t know” or “not applicable” answer in
Java? We use the Optional type. An Optional is created using a
factory. You can either request an empty Optional or pass a value for the
Optional to wrap. Think of an Optional as a box that might have
something in it or might instead be empty. Figure 10.1 shows both
options.

## 1.1 Creating an Optional

Here’s how to code our average method:

```java
10: public static Optional<Double> average(int… scores){
11:    if (scores.length == 0) return Optional.empty();
12:        int sum = 0;
13:    for (int score: scores) sum += score;
14:        return Optional.of((double) sum / scores.length);
15: }
```

<img width="758" height="267" alt="Captura de tela 2026-06-29 085207" src="https://github.com/user-attachments/assets/466c2401-5f26-43ae-ac0e-cad513da1b6c" />

Line 11 returns an empty Optional when we can’t calculate an average.
Lines 12 and 13 add up the scores. There is a functional programming
way of doing this math, but we will get to that later in the chapter. In fact,
the entire method could be written in one line, but that wouldn’t teach you
how Optional works! Line 14 creates an Optional to wrap the average.

Did you notice that we use a static method to create an Optional?
That’s because Optional relies on a factory pattern and does not expose
any public constructors.

Calling the method shows what is in our two boxes:

```java
System.out.println(average(90, 100)); // Optional[95.0]
System.out.println(average()); // Optional.empty
```

An Optional can take a generic type, making it easier to retrieve values
from it. You can see that one Optional<Double> contains a value and
the other is empty. Normally, we want to check whether a value is there
and/or get it out of the box. Here’s one way to do that:

```java
Optional<Double> opt = average(90, 100);
if (opt.isPresent())
   System.out.println(opt.get()); // 95.0
```

First we check whether the Optional contains a value. Then we print it
out. What if we didn’t do the check and the Optional was empty?

```java
Optional<Double> opt = average();
System.out.println(opt.get()); // NoSuchElementException
```
We’d get an exception since there is no value inside the Optional.

```bash
java.util.NoSuchElementException: No value present
```

When creating an Optional, it is common to want to use empty() when
the value is null. You can do this with an if statement or ternary
operator. We use the ternary operator (? :) to simplify the code, which
you saw in Chapter 2, “Operators.”

```java
Optional o = (value == null) ? Optional.empty() :
Optional.of(value);
```
If value is null, o is assigned the empty Optional. Otherwise, we wrap
the value. Since this is such a common pattern, Java provides a factory
method to do the same thing.

```java
Optional o = Optional.ofNullable(value);
```
That covers the static methods you need to know about Optional.
Table 10.1 summarizes most of the instance methods on Optional that
you need to know for the exam. There are a few others that involve
chaining. We cover those later in the chapter.

**Common Optional instance methods**
| Method | When Optional is empty | When Optional contains value |
|--------|-------------------------|------------------------------|
| get() | Throws exception | Returns value |
| ifPresent(Consumer c) | Does nothing | Calls Consumer with value |
| isPresent() | Returns false | Returns true |
| orElse(T other) | Returns other parameter | Returns value |
| orElseGet(Supplier s) | Returns result of calling Supplier | Returns value |
| orElseThrow() | Throws NoSuchElementException | Returns value |
| orElseThrow(Supplier s) | Throws exception created by calling Supplier | Returns value |

You’ve already seen get() and isPresent(). The other methods allow
you to write code that uses an Optional in one line without having to use
the ternary operator. This makes the code easier to read. Instead of using
an if statement, which we used when checking the average earlier, we
can specify a Consumer to be run when there is a value inside the
Optional. When there isn’t, the method simply skips running the
Consumer.

```java
Optional<Double> opt = average(90, 100);
opt.ifPresent(System.out::println);
```

Using ifPresent() better expresses our intent. We want something done
if a value is present. You can think of it as an if statement with no else.


## 1.2 Dealing with an Empty Optional

The remaining methods allow you to specify what to do if a value isn’t
present. There are a few choices. The first two allow you to specify a
return value either directly or using a Supplier.

```java
30: Optional<Double> opt = average();
31: System.out.println(opt.orElse(Double.NaN));
32: System.out.println(opt.orElseGet(() -> Math.random()));
```

This prints something like the following:

```bash
NaN
0.49775932295380165
```

Line 31 shows that you can return a specific value or variable. In our case,
we print the “not a number” value. Line 32 shows using a Supplier to
generate a value at runtime to return instead. I’m glad our professors
didn’t give us a random average, though!

Alternatively, we can have the code throw an exception if the Optional
is empty.

```java
30: Optional<Double> opt = average();
31: System.out.println(opt.orElseThrow());
```

This prints something like the following:

```java
Exception in thread "main"
java.util.NoSuchElementException:
   No value present
   at java.base/
java.util.Optional.orElseThrow(Optional.java:382)
```
Without specifying a Supplier for the exception, Java will throw a
NoSuchElementException. Alternatively, we can have the code throw a
custom exception if the Optional is empty. Remember that the stack
trace looks weird because the lambdas are generated rather than named
classes.

```java
30: Optional<Double> opt = average();
31: System.out.println(opt.orElseThrow(
32: () -> new IllegalStateException()));
```

This prints something like the following:

```bash
Exception in thread "main"
java.lang.IllegalStateException
   at optionals.Methods.lambda$orElse$1(Methods.java:31)
   at java.base/
java.util.Optional.orElseThrow(Optional.java:408)
```

Line 32 shows using a Supplier to create an exception that should be
thrown. Notice that we do not write throw new
IllegalStateException(). The orElseThrow() method takes care of
actually throwing the exception when we run it.

The two methods that take a Supplier have different names. Do you see
why this code does not compile?

```java
System.out.println(opt.orElseGet(
() -> new IllegalStateException())); // DOES NOT COMPILE
```
The opt variable is an Optional<Double>. This means the Supplier
must return a Double. Since this Supplier returns an exception, the type
does not match.

The last example with Optional is really easy. What do you think this
does?

```java
Optional<Double> opt = average(90, 100);
System.out.println(opt.orElse(Double.NaN));
System.out.println(opt.orElseGet(() -> Math.random()));
System.out.println(opt.orElseThrow());
```
It prints out 95.0 three times. Since the value does exist, there is no need
to use the “or else” logic.

# 2. Using Streams

## 2.1 Understanding the Pipeline Flow
## 2.2 Creating Stream Sources

### 2.2.1 Creating Finite Streams
### 2.2.2

## 2.3 Using Common Terminal Operations

### 2.3.1 Counting
### 2.3.2 Finding the Minimum and Maximum
### 2.3.3 Finding a Value
### 2.3.4 Matching
### 2.3.5 Iterating
### 2.3.6 Reducing

The reduce() methods combine a stream into a single object. They are
(obviously) reductions, which means they process all elements. The three
method signatures are these:

```java

public T reduce(T identity, BinaryOperator<T> accumulator)
public Optional<T> reduce(BinaryOperator<T> accumulator)
public <U> U reduce(U identity, BiFunction<U,? super T,U> accumulator, 
BinaryOperator<U> combiner)

```

Let’s take them one at a time. The most common way of doing a
reduction is to start with an initial value and keep merging it with the next
value. Think about how you would concatenate an array of String
objects into a single String without functional programming. It might
look something like this:

```java
var array = new String[] { "w", "o", "l", "f" };
var result = "";
for (var s: array) result = result + s;
    System.out.println(result); // wolf
```

The identity is the initial value of the reduction, in this case an empty
String. The accumulator combines the current result with the current
value in the stream. With lambdas, we can do the same thing with a
stream and reduction:

```java
Stream<String> stream = Stream.of("w", "o", "l", "f");
String word = stream.reduce("", (s, c) -> s + c);
System.out.println(word); // wolf
```

Notice how we still have the empty String as the identity. We also still
concatenate the String objects to get the next value. We can even rewrite
this with a method reference:

```java
Stream<String> stream = Stream.of("w", "o", "l", "f");
String word = stream.reduce("", String::concat);
System.out.println(word); // wolf
```

Let’s try another one. Can you write a reduction to multiply all of the
Integer objects in a stream? Try it. Our solution is shown here:

```java
Stream<Integer> stream = Stream.of(3, 5, 6);
System.out.println(stream.reduce(1, (a, b) -> a*b)); // 90
```

We set the identity to 1 and the accumulator to multiplication. In many
cases, the identity isn’t really necessary, so Java lets us omit it. When you
don’t specify an identity, an Optional is returned because there might
not be any data. There are three choices for what is in the Optional:

- If the stream is empty, an empty Optional is returned.

- If the stream has one element, it is returned.

- If the stream has multiple elements, the accumulator is applied to combine them.

The following illustrates each of these scenarios:

```java

BinaryOperator<Integer> op = (a, b) -> a * b;
Stream<Integer> empty = Stream.empty();
Stream<Integer> oneElement = Stream.of(3);
Stream<Integer> threeElements = Stream.of(3, 5, 6);

empty.reduce(op).ifPresent(System.out::println);
// no output
oneElement.reduce(op).ifPresent(System.out::println);
// 3
threeElements.reduce(op).ifPresent(System.out::println);
// 90
```
Why are there two similar methods? Why not just always require the
identity? Java could have done that. However, sometimes it is nice to
differentiate the case where the stream is empty rather than the case where
there is a value that happens to match the identity being returned from the
calculation. The signature returning an Optional lets us differentiate
these cases. For example, we might return Optional.empty() when the
stream is empty and Optional.of(3) when there is a value.

The third method signature is used when we are dealing with different
types. It allows Java to create intermediate reductions and then combine
them at the end. Let’s take a look at an example that counts the number of
characters in each String:

```java
Stream<String> stream = Stream.of("w", "o", "l", "f!");
int length = stream.reduce(0, (i, s) -> i+s.length(), (a, b) -> a+b);
System.out.println(length); // 5
```

The first parameter (0) is the value for the initializer. If we had an empty
stream, this would be the answer. The second parameter is the accumulator.
Unlike the accumulators you saw previously, this one handles mixed data
types. In this example, the first argument, i, is an Integer, while the
second argument, s, is a String. It adds the length of the current String
to our running total. The third parameter is called the combiner, which
combines any intermediate totals. In this case, a and b are both Integer
values.

The three-argument reduce() operation is useful when working with
parallel streams because it allows the stream to be decomposed and
reassembled by separate threads. For example, if we needed to count the
length of four 100-character strings, the first two values and the last two
values could be computed independently. The intermediate result (200 +
200) would then be combined into the final value.

### 2.3.7 Collecting

## 2.4 Using Common Intermediate Operations

### 2.4.1 Filtering
### 2.4.2 Removing Duplicates
### 2.4.3 Restricting by Position
### 2.4.4 Mapping
### 2.4.5 Using flatMap
### 2.4.6 Sorting
### 2.4.7 Taking a Peek

## 2.5 Putting Together the Pipeline

# 3. Working with Primitive Streams

## 3.1 Creating Primitive Streams
## 3.2 Mapping Streams
## 3.3 Using Optional with Primitive Streams
## 3.4 Summarizing Statistics

# 4. Working with Advanced Stream Pipeline Concepts

## 4.1 Linking Streams to the Underlying Data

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

## 4.2 Chaining Optionals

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

## 4.3 Collecting Results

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


## 4.4 Using Basic Collectors

Luckily, many of these collectors work the same way. Let’s look at an
example:

```java
var ohMy = Stream.of("lions", "tigers", "bears");
String result = ohMy.collect(Collectors.joining(", "));
System.out.println(result); // lions, tigers, bears
```

Notice how the predefined collectors are in the Collectors class rather
than the Collector interface. This is a common theme, which you saw
with Collection versus Collections. In fact, you see this pattern
again in Chapter 14 when working with Paths and Path and other related
types.

We pass the predefined joining() collector to the collect() method.
All elements of the stream are then merged into a String with the
specified delimiter between each element. It is important to pass the
Collector to the collect method. It exists to help collect elements. A
Collector doesn’t do anything on its own.

Let’s try another one. What is the average length of the three animal
names?

```java
var ohMy = Stream.of("lions", "tigers", "bears");
Double result = ohMy.collect(Collectors.averagingInt(String::length));
System.out.println(result); // 5.333333333333333
```

The pattern is the same. We pass a collector to collect(), and it
performs the average for us. This time, we needed to pass a function to
tell the collector what to average. We used a method reference, which
returns an int upon execution. With primitive streams, the result of an
average was always a double, regardless of what type is being averaged.
For collectors, it is a Double since those need an Object.

Often, you’ll find yourself interacting with code that was written without
streams. This means that it will expect a Collection type rather than a
Stream type. No problem. You can still express yourself using a Stream
and then convert to a Collection at the end. For example:

```java
var ohMy = Stream.of("lions", "tigers", "bears");
TreeSet<String> result = ohMy
   .filter(s -> s.startsWith("t"))
   .collect(Collectors.toCollection(TreeSet::new));
System.out.println(result); // [tigers]
```

This time we have all three parts of the stream pipeline. Stream.of() is
the source for the stream. The intermediate operation is filter().
Finally, the terminal operation is collect(), which creates a TreeSet. If
we didn’t care which implementation of Set we got, we could have
written Collectors.toSet(), instead.

At this point, you should be able to use all of the Collectors in Table except groupingBy(), mapping(), partitioningBy(),
toMap(), and teeing().

## 4.5 Collecting into Maps

Code using Collectors involving maps can get quite long. We will
build it up slowly. Make sure that you understand each example before
going on to the next one. Let’s start with a straightforward example to
create a map from a stream:

```java
var ohMy = Stream.of("lions", "tigers", "bears");
Map<String, Integer> map = ohMy.collect(
   Collectors.toMap(s -> s, String::length));
System.out.println(map); // {lions=5, bears=5, tigers=6}
```

When creating a map, you need to specify two functions. The first
function tells the collector how to create the key. In our example, we use
the provided String as the key. The second function tells the collector
how to create the value. In our example, we use the length of the String
as the value.

Now we want to do the reverse and map the length of the animal name to
the name itself. Our first incorrect attempt is shown here:

```java
var ohMy = Stream.of("lions", "tigers", "bears");
Map<Integer, String> map =
ohMy.collect(Collectors.toMap(
   String::length,
   k -> k)); // BAD
```

Running this gives an exception similar to the following:

```java
Exception in thread "main"
java.lang.IllegalStateException:
   Duplicate key 5 (attempted merging values lions and
bears)
```

What’s wrong? Two of the animal names are the same length. We didn’t
tell Java what to do. Should the collector choose the first one it
encounters? The last one it encounters? Concatenate the two? Since the
collector has no idea what to do, it “solves” the problem by throwing an
exception and making it our problem. How thoughtful. Let’s suppose that
our requirement is to create a comma-separated String with the animal
names. We could write this:

```java
var ohMy = Stream.of("lions", "tigers", "bears");
Map<Integer, String> map =
ohMy.collect(Collectors.toMap(
   String::length,
   k -> k,
   (s1, s2) -> s1 + "," + s2));
System.out.println(map); // {5=lions,bears,
6=tigers}
System.out.println(map.getClass()); // class
java.util.HashMap
```
It so happens that the Map returned is a HashMap. This behavior is not
guaranteed. Suppose that we want to mandate that the code return a
TreeMap instead. No problem. We would just add a constructor reference
as a parameter:

```java
var ohMy = Stream.of("lions", "tigers", "bears");
TreeMap<Integer, String> map =
ohMy.collect(Collectors.toMap(
   String::length,
   k -> k,
   (s1, s2) -> s1 + "," + s2,
TreeMap::new));
System.out.println(map); // {5=lions,bears,
6=tigers}
System.out.println(map.getClass()); // class
java.util.TreeMap
```

This time we get the type that we specified. With us so far? This code is
long but not particularly complicated. We did promise you that the code
would be long!

## 4.6 Grouping, Partitioning, and Mapping

Great job getting this far. The exam creators like asking about
groupingBy() and partitioningBy(), so make sure you understand
these sections very well. Now suppose that we want to get groups of
names by their length. We can do that by saying that we want to group by
length.

```java
var ohMy = Stream.of("lions", "tigers", "bears");
Map<Integer, List<String>> map = ohMy.collect(
   Collectors.groupingBy(String::length));
System.out.println(map); // {5=[lions, bears], 6=[tigers]}
```

The groupingBy() collector tells collect() that it should group all of
the elements of the stream into a Map. The function determines the keys in
the Map. Each value in the Map is a List of all entries that match that key.

Suppose that we don’t want a List as the value in the map and prefer a
Set instead. No problem. There’s another method signature that lets us
pass a downstream collector. This is a second collector that does something
special with the values.

```java
var ohMy = Stream.of("lions", "tigers", "bears");
Map<Integer, Set<String>> map = ohMy.collect(
   Collectors.groupingBy(
      String::length,
      Collectors.toSet()));
System.out.println(map); // {5=[lions, bears], 6=[tigers]}
```

We can even change the type of Map returned through yet another
parameter.

```java
var ohMy = Stream.of("lions", "tigers", "bears");
TreeMap<Integer, Set<String>> map = ohMy.collect(
   Collectors.groupingBy(
      String::length,
      TreeMap::new,
Collectors.toSet()));
System.out.println(map); // {5=[lions, bears], 6=[tigers]}
```

This is very flexible. What if we want to change the type of Map returned
but leave the type of values alone as a List? There isn’t a method for this
specifically because it is easy enough to write with the existing ones.

```java
var ohMy = Stream.of("lions", "tigers", "bears");
TreeMap<Integer, List<String>> map = ohMy.collect(
   Collectors.groupingBy(
      String::length,
      TreeMap::new,
      Collectors.toList()));
System.out.println(map);
```

Partitioning is a special case of grouping. With partitioning, there are only
two possible groups: true and false. Partitioning is like splitting a list into
two parts.

Suppose that we are making a sign to put outside each animal’s exhibit.
We have two sizes of signs. One can accommodate names with five or
fewer characters. The other is needed for longer names. We can partition
the list according to which sign we need.

```java
var ohMy = Stream.of("lions", "tigers", "bears");
Map<Boolean, List<String>> map = ohMy.collect(
   Collectors.partitioningBy(s -> s.length() <= 5));
System.out.println(map); // {false=[tigers], true=[lions, bears]}
```

Here we pass a Predicate with the logic for which group each animal
name belongs in. Now suppose that we’ve figured out how to use a
different font, and seven characters can now fit on the smaller sign. No
worries. We just change the Predicate.

```java
var ohMy = Stream.of("lions", "tigers", "bears");
Map<Boolean, List<String>> map = ohMy.collect(
   Collectors.partitioningBy(s -> s.length() <= 7));
System.out.println(map); // {false=[], true=[lions,tigers, bears]}
```

Notice that there are still two keys in the map—one for each boolean
value. It so happens that one of the values is an empty list, but it is still
there. As with groupingBy(), we can change the type of List to
something else.

```java
var ohMy = Stream.of("lions", "tigers", "bears");
Map<Boolean, Set<String>> map = ohMy.collect(
   Collectors.partitioningBy(
      s -> s.length() <= 7,
      Collectors.toSet()));
System.out.println(map); // {false=[], true=[lions,tigers, bears]}
```

Unlike groupingBy(), we cannot change the type of Map that is returned.
However, there are only two keys in the map, so does it really matter
which Map type we use?

Instead of using the downstream collector to specify the type, we can use
any of the collectors that we’ve already shown. For example, we can
group by the length of the animal name to see how many of each length
we have.

```java
var ohMy = Stream.of("lions", "tigers", "bears");
Map<Integer, Long> map = ohMy.collect(
   Collectors.groupingBy(
      String::length,
      Collectors.counting()));
System.out.println(map); // {5=2, 6=1}
```

Finally, there is a mapping() collector that lets us go down a level and
add another collector. Suppose that we wanted to get the first letter of the
first animal alphabetically of each length. Why? Perhaps for random
sampling. The examples on this part of the exam are fairly contrived as
well. We’d write the following:

```java
var ohMy = Stream.of("lions", "tigers", "bears");
Map<Integer, Optional<Character>> map = ohMy.collect(
   Collectors.groupingBy(
      String::length,
      Collectors.mapping(
          s -> s.charAt(0),
          Collectors.minBy((a, b) -> a - b))));
System.out.println(map); // {5=Optional[b],6=Optional[t]}
```

We aren’t going to tell you that this code is easy to read. We will tell you
that it is the most complicated thing you need to understand for the exam.
Comparing it to the previous example, you can see that we replaced
counting() with mapping(). It so happens that mapping() takes two
parameters: the function for the value and how to group it further.

You might see collectors used with a static import to make the code
shorter. The exam might even use var for the return value and less
indentation than we used. This means you might see something like this:

```java
var ohMy = Stream.of("lions", "tigers", "bears");
var map = ohMy.collect(groupingBy(String::length,
    mapping(s -> s.charAt(0), minBy((a, b) -> a - b))));
System.out.println(map); // {5=Optional[b],6=Optional[t]}
```

The code does the same thing as in the previous example. This means it is
important to recognize the collector names because you might not have
the Collectors class name to call your attention to it.

## 4.7 Teeing Collectors

Suppose you want to return two things. As we’ve learned, this is
problematic with streams because you only get one pass. The summary
statistics are good when you want those operations. Luckily, you can use
teeing() to return multiple values of your own.

First, define the return type. We use a record here:

```java
record Separations(String spaceSeparated, String commaSeparated) {}
```

Now we write the stream. As you read, pay attention to the number of
Collectors:

```java
var list = List.of("x", "y", "z");
Separations result = list.stream()
   .collect(Collectors.teeing(
       Collectors.joining(" "),
       Collectors.joining(","),
(s, c) -> new Separations(s, c)));
System.out.println(result);
```

When executed, the code prints the following:

```bash
Separations[spaceSeparated=x y z, commaSeparated=x,y,z]
```

There are three Collectors in this code. Two of them are for joining()
and produce the values we want to return. The third is teeing(), which
combines the results into the single object we want to return. This way,
Java is happy because only one object is returned, and we are happy
because we don’t have to go through the stream twice.

## 4.8 Using a Spliterator

Suppose you buy a bag of food so two children can feed the animals at the
petting zoo. To avoid arguments, you have come prepared with an extra
empty bag. You take roughly half the food out of the main bag and put it
into the bag you brought from home. The original bag still exists with the
other half of the food.

A Spliterator provides this level of control over processing. It starts
with a Collection or a stream—that is your bag of food. You call
trySplit() to take some food out of the bag. The rest of the food stays
in the original Spliterator object.

The characteristics of a Spliterator depend on the underlying data
source. A Collection data source is a basic Spliterator. By contrast,
when using a Stream data source, the Spliterator can be parallel or
even infinite. The Stream itself is executed lazily rather than when the
Spliterator is created.

Implementing your own Spliterator can get complicated and is
conveniently not on the exam. You do need to know how to work with
some of the common methods declared on this interface. The simplified
methods you need to know are in Table.

**Spliterator methods**
| Method | Description |
|---|---|
| Spliterator<T> trySplit() | Returns Spliterator containing ideally half of the data, which is removed from the current Spliterator. This method can be called multiple times and will eventually return null when data is no longer splittable. |
| void forEachRemaining(Consumer<T> c) | Processes remaining elements in Spliterator. |
| boolean tryAdvance(Consumer<T> c) | Processes a single element from Spliterator if any remain. Returns whether element was processed. |

Now let’s look at an example where we divide the bag into three:

```java
12: var stream = List.of("bird-", "bunny-", "cat-", "dog-", "fish-", "lamb-",
13: "mouse-");
14: Spliterator<String> originalBagOfFood = stream.spliterator();
15: Spliterator<String> emmasBag = originalBagOfFood.trySplit();
16: emmasBag.forEachRemaining(System.out::print); //bird-bunny-cat-
17:
18: Spliterator<String> jillsBag = originalBagOfFood.trySplit();
19: jillsBag.tryAdvance(System.out::print); //
dog-
20: jillsBag.forEachRemaining(System.out::print); //fish-
21:
22:originalBagOfFood.forEachRemaining(System.out::print); // lamb-mouse-

```

On lines 12 and 13, we define a List. Lines 14 and 15 create two
Spliterator references. The first is the original bag, which contains all
seven elements. The second is our split of the original bag, putting
roughly half of the elements at the front into Emma’s bag. We then print
the three contents of Emma’s bag on line 16.

Our original bag of food now contains four elements. We create a new
Spliterator on line 18 and put the first two elements into Jill’s bag. We
use tryAdvance() on line 19 to output a single element, and then line 20
prints all remaining elements (just one left!).

We started with seven elements, removed three, and then removed two
more. This leaves us with two elements in the original bag created on line
14. These two items are output on line 22.

Now let’s try an example with a Stream. This is a complicated way to
print out 123:

```java
var originalBag = Stream.iterate(1, n -> ++n)
   .spliterator();
Spliterator<Integer> newBag = originalBag.trySplit();
newBag.tryAdvance(System.out::print); // 1
newBag.tryAdvance(System.out::print); // 2
newBag.tryAdvance(System.out::print); // 3
```

You might have noticed that this is an infinite stream. No problem! The
Spliterator recognizes that the stream is infinite and doesn’t attempt to
give you half. Instead, newBag contains a large number of elements. We
get the first three since we call tryAdvance() three times. It would be a
bad idea to call forEachRemaining() on an infinite stream!

Note that a Spliterator can have a number of characteristics such as
CONCURRENT, ORDERED, SIZED, and SORTED. You will only see a
straightforward Spliterator on the exam. For example, our infinite
stream was not SIZED.

---

Practice Set 1: 07, 14, 45, 52, 53, 57

Practice Set 2: 25, 30, 40, 46, 53, 57


