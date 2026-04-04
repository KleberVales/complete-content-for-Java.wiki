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

```java

static <T> Stream<T> empty()

static <T> Stream<T> of(T... values)

default Stream<T> stream()

default Stream<T> parallelStream()

static <T> Stream<T> generate(Supplier<? extends T> supplier)

static <T> Stream<T> iterate(T seed, UnaryOperator<T> f)

static <T> Stream<T> iterate(T seed, Predicate<? super T> hasNext, UnaryOperator<T> next)

```

## Processing (Intermediate Operations)

```java

Stream<T> filter(Predicate<? super T> predicate)

Stream<R> map(Function<? super T, ? extends R> mapper)

Stream<R> flatMap(Function<? super T, ? extends Stream<? extends R>> mapper)

Stream<T> sorted()

Stream<T> sorted(Comparator<? super T> comparator)

Stream<T> distinct()

Stream<T> limit(long maxSize)

```

## Consumption (Terminal Operations)

```java

long count()

Optional<T> min(Comparator<? super T> comparator)
Optional<T> max(Comparator<? super T> comparator)

Optional<T> findAny()
Optional<T> findFirst()

boolean allMatch(Predicate<? super T> predicate)
boolean anyMatch(Predicate<? super T> predicate)
boolean noneMatch(Predicate<? super T> predicate)

void forEach(Consumer<? super T> action)

T reduce(T identity, BinaryOperator<T> accumulator)
Optional<T> reduce(BinaryOperator<T> accumulator)

<R> R collect(Supplier<R> supplier, BiConsumer<R, ? super T> accumulator, BiConsumer<R, R> combiner)
<R, A> R collect(Collector<? super T, A, R> collector)


```

# Primitive Streams

## IntStream

### Creation Methods

### Processing (Intermediate Operations)

### Consumption (Terminal Operations)

## LongStream

### Creation Methods

### Processing (Intermediate Operations)

### Consumption (Terminal Operations)

## DoubleStream

### Creation Methods

### Processing (Intermediate Operations)

### Consumption (Terminal Operations)

# Advanced Stream Pipeline
