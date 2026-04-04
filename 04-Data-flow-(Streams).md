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

# Primitive Streams

# Advanced Stream Pipeline