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



<br> <br> <br>

---

<br> <br> <br>




# Returning an Optional

## Creation Methods

```java

Optional.of(T value)
Optional.ofNullable(T value)
Optional.empty()

```

## Processing methods

```java

<U> Optional<U> map(Function<? super T, ? extends U> mapper);
<U> Optional<U> flatMap(Function<? super T, Optional<U>> mapper);
Optional<T> filter(Predicate<? super T> predicate);
Optional<T> or(Supplier<? extends Optional<? extends T>> supplier);

```

## Consumption (Terminal Operations)

```java

T get();
T orElse(T other);
T orElseGet(Supplier<? extends T> supplier);
T orElseThrow();
<X extends Throwable> T orElseThrow(Supplier<? extends X> exceptionSupplier) throws X;
void ifPresent(Consumer<? super T> action);
void ifPresentOrElse(Consumer<? super T> action, Runnable emptyAction);
Stream<T> stream();

```


# Streams

## Creation Methods

- empty
```java
static <T> Stream<T> empty()
```
- of
```java
static <T> Stream<T> of(T... values)
```
- stream
```java
default Stream<T> stream()
```

- parallel
```java
Stream<T> parallel()
```

- parallelStream
```java
default Stream<T> parallelStream()
```
- generate
```java
static <T> Stream<T> generate(Supplier<? extends T> supplier)
```

- iterate
```java
static <T> Stream<T> iterate(T seed, UnaryOperator<T> f)

static <T> Stream<T> iterate(T seed, Predicate<? super T> hasNext, UnaryOperator<T> next)
```

## Processing (Intermediate Operations)

- filter
```java
Stream<T> filter(Predicate<? super T> predicate)
```
- map
```java
Stream<R> map(Function<? super T, ? extends R> mapper)
```
- flatMap
```java
Stream<R> flatMap(Function<? super T, ? extends Stream<? extends R>> mapper)
```
- sorted
```java
Stream<T> sorted()

Stream<T> sorted(Comparator<? super T> comparator)
```
- distinct
```java
Stream<T> distinct()
```
- limit
```java
Stream<T> limit(long maxSize)
```
## Consumption (Terminal Operations)

- count
```java
long count()
```

- min and max
```java
Optional<T> min(Comparator<? super T> comparator)

Optional<T> max(Comparator<? super T> comparator)
```
- find
```java
Optional<T> findAny()

Optional<T> findFirst()
```
- Match
```java
boolean allMatch(Predicate<? super T> predicate)

boolean anyMatch(Predicate<? super T> predicate)

boolean noneMatch(Predicate<? super T> predicate)
```
- forEach
```java
void forEach(Consumer<? super T> action)
```
- Reducing
```java
public Optional<T> reduce(BinaryOperator<T> accumulator)

public T reduce(T identity, BinaryOperator<T> accumulator)

public <U> U reduce(U identity, BiFunction<U,? super T,U> accumulator, BinaryOperator<U> combiner)
```
- collect
```java
<R> R collect(Supplier<R> supplier, BiConsumer<R, ? super T> accumulator, BiConsumer<R, R> combiner)

<R, A> R collect(Collector<? super T, A, R> collector)
```

# Primitive Streams

## IntStream

### Creation Methods

```java

IntStream.of(1, 2, 3);
IntStream.empty();
IntStream.range(1, 5);        // 1 até 4
IntStream.rangeClosed(1, 5);  // 1 até 5
IntStream.generate(() -> 1);
IntStream.iterate(0, n -> n + 1);

```
### Processing (Intermediate Operations)

```java

IntStream filter(IntPredicate predicate)

IntStream map(IntUnaryOperator mapper)

<U> Stream<U> mapToObj(IntFunction<? extends U> mapper)

LongStream mapToLong(IntToLongFunction mapper)

DoubleStream mapToDouble(IntToDoubleFunction mapper)

IntStream flatMap(IntFunction<? extends IntStream> mapper)

IntStream distinct()

IntStream sorted()

IntStream limit(long maxSize)

IntStream skip(long n)

IntStream peek(IntConsumer action)

IntStream takeWhile(IntPredicate predicate)

IntStream dropWhile(IntPredicate predicate)

LongStream asLongStream()

DoubleStream asDoubleStream()

Stream<Integer> boxed()

```

### Consumption (Terminal Operations)

```java

long count()

OptionalInt min()
OptionalInt max()

OptionalInt findAny()
OptionalInt findFirst()

boolean allMatch(IntPredicate predicate)
boolean anyMatch(IntPredicate predicate)
boolean noneMatch(IntPredicate predicate)

void forEach(IntConsumer action)
void forEachOrdered(IntConsumer action)

int sum()

OptionalDouble average()

<R> R collect(Supplier<R> supplier, ObjIntConsumer<R> accumulator, BiConsumer<R, R> combiner)

int[] toArray()

IntSummaryStatistics summaryStatistics()

```

## LongStream

### Creation Methods

```java

LongStream.of(1L, 2L);
LongStream.range(1, 5);
LongStream.rangeClosed(1, 5);

```

### Processing (Intermediate Operations)

```java

LongStream filter(LongPredicate predicate)

LongStream map(LongUnaryOperator mapper)

<U> Stream<U> mapToObj(LongFunction<? extends U> mapper)

IntStream mapToInt(LongToIntFunction mapper)

DoubleStream mapToDouble(LongToDoubleFunction mapper)

LongStream flatMap(LongFunction<? extends LongStream> mapper)

LongStream distinct()

LongStream sorted()

LongStream limit(long maxSize)

LongStream skip(long n)

LongStream peek(LongConsumer action)

LongStream takeWhile(LongPredicate predicate)

LongStream dropWhile(LongPredicate predicate)

DoubleStream asDoubleStream()

Stream<Long> boxed()

```

### Consumption (Terminal Operations)

```java

long count()

OptionalLong min()
OptionalLong max()

OptionalLong findAny()
OptionalLong findFirst()

boolean allMatch(LongPredicate predicate)
boolean anyMatch(LongPredicate predicate)
boolean noneMatch(LongPredicate predicate)

void forEach(LongConsumer action)
void forEachOrdered(LongConsumer action)

long sum()

OptionalDouble average()

long reduce(long identity, LongBinaryOperator op)
OptionalLong reduce(LongBinaryOperator op)

<R> R collect(Supplier<R> supplier, ObjLongConsumer<R> accumulator, BiConsumer<R, R> combiner)

long[] toArray()

LongSummaryStatistics summaryStatistics()

```

## DoubleStream

### Creation Methods

```java

DoubleStream.of(1.0, 2.5);
DoubleStream.generate(Math::random);

```

### Processing (Intermediate Operations)

```java

DoubleStream filter(DoublePredicate predicate)

DoubleStream map(DoubleUnaryOperator mapper)

<U> Stream<U> mapToObj(DoubleFunction<? extends U> mapper)

IntStream mapToInt(DoubleToIntFunction mapper)

LongStream mapToLong(DoubleToLongFunction mapper)

DoubleStream flatMap(DoubleFunction<? extends DoubleStream> mapper)

DoubleStream distinct()

DoubleStream sorted()

DoubleStream limit(long maxSize)

DoubleStream skip(long n)

DoubleStream peek(DoubleConsumer action)

DoubleStream takeWhile(DoublePredicate predicate)

DoubleStream dropWhile(DoublePredicate predicate)

Stream<Double> boxed()

```

### Consumption (Terminal Operations)

```java

long count()

OptionalDouble min()
OptionalDouble max()

OptionalDouble findAny()
OptionalDouble findFirst()

boolean allMatch(DoublePredicate predicate)
boolean anyMatch(DoublePredicate predicate)
boolean noneMatch(DoublePredicate predicate)

void forEach(DoubleConsumer action)
void forEachOrdered(DoubleConsumer action)

double sum()

OptionalDouble average()

double reduce(double identity, DoubleBinaryOperator op)
OptionalDouble reduce(DoubleBinaryOperator op)

<R> R collect(Supplier<R> supplier, ObjDoubleConsumer<R> accumulator, BiConsumer<R, R> combiner)

double[] toArray()

DoubleSummaryStatistics summaryStatistics()

```

# Advanced Stream Pipeline

Font - intermediario - terminal

## Collectors

### Collectors.toMap()

### groupingBy()

### partitioningBy()

### counting()

### mapping()

### teeing()

## Spliterator



