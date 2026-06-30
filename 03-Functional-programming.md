# 1. Writing Simple Lambdas

## 1.1 Looking at a Lambda Example

## 1.2 Learning Lambda Syntax

# 2. Coding Functional Interfaces

## 2.1 Defining a Functional Interface
- parameter type
- method: compose, andThen;

## 2.2 Adding Object Methods

# 3 Using Method References

## 3.1 Calling static Methods

## 3.2 Calling Instance Methods on a Particular Object

## 3.3 Calling Instance Methods on a Parameter

## 3.4 Calling Constructors

# 4. Built-in Functional Interfaces

## 4.1 Implementing Supplier

## 4.2 Implementing Consumer and BiConsumer

## 4.3 Implementing Predicate and BiPredicate

## 4.4 Implementing Function and BiFunction

## 4.5 Implementing UnaryOperator and BinaryOperator

## 4.6 Checking Functional Interfaces

## 4.7 Using Convenience Methods on Functional Interfaces

## 4.8 Learning the Functional Interfaces for Primitives

### 4.8.1 Functional Interfaces for boolean
### 4.8.2 Functional Interfaces for double, int, and long

# 5. Variables in Lambdas

## 5.1 Listing Parameters

## 5.2 Using Local Variables Inside a Lambda Body

## 5.3 Referencing Variables from the Lambda Body

---

|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

---

# 1. Writing Simple Lambdas

## 1.1 Looking at a Lambda Example

## 1.2 Learning Lambda Syntax

# 2. Coding Functional Interfaces

## 2.1 Defining a Functional Interface
- parameter type
- method: compose, andThen;

## 2.2 Adding Object Methods

# 3 Using Method References

Method references are another way to make the code easier to read, such as
simply mentioning the name of the method. Like lambdas, it takes time to
get used to the new syntax. In this section, we show the syntax along with
the four types of method references. We also mix in lambdas with method
references.

Suppose we are coding a duckling that is trying to learn how to quack.
First we have a functional interface:

```java
public interface LearnToSpeak {
   void speak(String sound);
}
```

Next, we discover that our duckling is lucky. There is a helper class that
the duckling can work with. We’ve omitted the details of teaching the
duckling how to quack and left the part that calls the functional interface:

```java
public class DuckHelper {
   public static void teacher(String name, LearnToSpeak learner) {
   // Exercise patience (omitted)
       learner.speak(name);
   }
}
```

Finally, it is time to put it all together and meet our little Duckling. This
code implements the functional interface using a lambda:

```java
public class Duckling {
   public static void makeSound(String sound) {
      LearnToSpeak learner = s -> System.out.println(s);
      DuckHelper.teacher(sound, learner);
   }
}
```

Not bad. There’s a bit of redundancy, though. The lambda declares one
parameter named s. However, it does nothing other than pass that
parameter to another method. A method reference lets us remove that
redundancy and instead write this:

```java
LearnToSpeak learner = System.out::println;
```

The :: operator tells Java to call the println() method later. It will take
a little while to get used to the syntax. Once you do, you may find your
code is shorter and less distracting without writing as many lambdas.

A method reference and a lambda behave the same way at runtime. You
can pretend the compiler turns your method references into lambdas for
you.

There are four formats for method references.

- static methods

- Instance methods on a particular object

- Instance methods on a parameter to be determined at runtime

- Constructors

Let’s take a brief look at each of these in turn. In each example, we show
the method reference and its lambda equivalent. For now, we create a
separate functional interface for each example. In the next section, we
introduce built-in functional interfaces so you don’t have to keep writing
your own.

## 3.1 Calling static Methods

For this first example, we use a functional interface that converts a
double to a long:

```java
interface Converter {
   long round(double num);
}
```
We can implement this interface with the round() method in Math. Here
we assign a method reference and a lambda to this functional interface:

```java
14: Converter methodRef = Math::round;
15: Converter lambda = x -> Math.round(x);
16:
17: System.out.println(methodRef.round(100.1)); // 100
```

On line 14, we reference a method with one parameter, and Java knows
that it’s like a lambda with one parameter. Additionally, Java knows to
pass that parameter to the method.

Wait a minute. You might be aware that the round() method is
overloaded—it can take a double or a float. How does Java know that
we want to call the version with a double? With both lambdas and
method references, Java infers information from the context. In this case,
we said that we were declaring a Converter, which has a method taking
a double parameter. Java looks for a method that matches that
description. If it can’t find it or finds multiple matches, then the compiler
will report an error. The latter is sometimes called an ambiguous type error.

## 3.2 Calling Instance Methods on a Particular Object

For this example, our functional interface checks if a String starts with a
specified value.

```java
interface StringStart {
   boolean beginningCheck(String prefix);
}
```

Conveniently, the String class has a startsWith() method that takes
one parameter and returns a boolean. Let’s look at how to use method
references with this code:

```java
18: var str = "Zoo";
19: StringStart methodRef = str::startsWith;
20: StringStart lambda = s -> str.startsWith(s);
21:
22: System.out.println(methodRef.beginningCheck("A")); // false
```

Line 19 shows that we want to call str.startsWith() and pass a single
parameter to be supplied at runtime. This would be a nice way of filtering
the data in a list.

A method reference doesn’t have to take any parameters. In this example,
we create a functional interface with a method that doesn’t take any
parameters but returns a value:

```java
interface StringChecker {
boolean check();
}
```

We implement it by checking if the String is empty.

```java
18: var str = "";
19: StringChecker methodRef = str::isEmpty;
20: StringChecker lambda = () -> str.isEmpty();
21:
22: System.out.print(methodRef.check()); // true
´´´

Since the method on String is an instance method, we call the method
reference on an instance of the String class.

While all method references can be turned into lambdas, the opposite is
not always true. For example, consider this code:

```java
var str = "";
StringChecker lambda = () -> str.startsWith("Zoo");
```

How might we write this as a method reference? You might try one of the
following:

```java
StringChecker methodReference = str::startsWith; // DOES NOT COMPILE
StringChecker methodReference = str::startsWith("Zoo"); // DOES NOT COMPILE
```

Neither of these works! While we can pass the str as part of the method
reference, there’s no way to pass the "Zoo" parameter with it. Therefore,
it is not possible to write this lambda as a method reference.

## 3.3 Calling Instance Methods on a Parameter

This time, we are going to call the same instance method that doesn’t take
any parameters. The trick is that we will do so without knowing the
instance in advance. We need a different functional interface this time
since it needs to know about the String.

```java
interface StringParameterChecker {
   boolean check(String text);
}
```

We can implement this functional interface as follows:

```java
23: StringParameterChecker methodRef = String::isEmpty;
24: StringParameterChecker lambda = s -> s.isEmpty();
25:
26: System.out.println(methodRef.check("Zoo")); // false
```

Line 23 says the method that we want to call is declared in String. It
looks like a static method, but it isn’t. Instead, Java knows that
isEmpty() is an instance method that does not take any parameters. Java
uses the parameter supplied at runtime as the instance on which the
method is called.

Compare lines 23 and 24 with lines 19 and 20 of our instance example.
They look similar, although one references a local variable named str,
while the other only references the functional interface parameters.

You can even combine the two types of instance method references.
Again, we need a new functional interface that takes two parameters.

```java
interface StringTwoParameterChecker {
    boolean check(String text, String prefix);
}
```

Pay attention to the parameter order when reading the implementation.

```java
26: StringTwoParameterChecker methodRef = String::startsWith;
27: StringTwoParameterChecker lambda = (s, p) -> s.startsWith(p);
28:
29: System.out.println(methodRef.check("Zoo", "A")); // false
```

Since the functional interface takes two parameters, Java has to figure out
what they represent. The first one will always be the instance of the object
for instance methods. Any others are to be method parameters.

Remember that line 26 may look like a static method, but it is really a
method reference declaring that the instance of the object will be specified
later. Line 27 shows some of the power of a method reference. We were
able to replace two lambda parameters this time.

## 3.4 Calling Constructors

A constructor reference is a special type of method reference that uses new
instead of a method and instantiates an object. For this example, our
functional interface will not take any parameters but will return a String.

```java
interface EmptyStringCreator {
   String create();
}
```
To call this, we use new as if it were a method name.

```java
30: EmptyStringCreator methodRef = String::new;
31: EmptyStringCreator lambda = () -> new String();
32:
33: var myString = methodRef.create();
34: System.out.println(myString.equals("Snake")); // false
```
It expands like the method references you have seen so far. In the
previous example, the lambda doesn’t have any parameters.
Method references can be tricky. This time we create a functional
interface that takes one parameter and returns a result:

```java
interface StringCopier {
   String copy(String value);
}
```
In the implementation, notice that line 32 in the following example has
the same method reference as line 30 in the previous example:

```java
32: StringCopier methodRef = String::new;
33: StringCopier lambda = x -> new String(x);
34:
35: var myString = methodRef.copy("Zebra");
36: System.out.println(myString.equals("Zebra")); // true
```
This means you can’t always determine which method can be called by
looking at the method reference. Instead, you have to look at the context
to see what parameters are used and if there is a return type. In this
example, Java sees that we are passing a String parameter and calls the
constructor of String that takes such a parameter.

# 4. Built-in Functional Interfaces

It would be inconvenient to write your own functional interface any time
you want to write a lambda. Luckily, a large number of general-purpose
functional interfaces are provided for you. We cover them in this section.

The core functional interfaces in Table are provided in the
java.util.function package. We cover generics in the next chapter,
but for now, you just need to know that <T> allows the interface to take an
object of a specified type. If a second type parameter is needed, we use
the next letter, U. If a distinct return type is needed, we choose R for return
as the generic type.

**Common functional interfaces**
| Functional interface | Return type | Method name | # of parameters |
|---|---|---|---|
| Supplier<T> | T | get() | 0 |
| Consumer<T> | void | accept(T) | 1 (T) |
| BiConsumer<T, U> | void | accept(T,U) | 2 (T, U) |
| Predicate<T> | boolean | test(T) | 1 (T) |
| BiPredicate<T, U> | boolean | test(T,U) | 2 (T, U) |
| Function<T, R> | R | apply(T) | 1 (T) |
| BiFunction<T, U, R> | R | apply(T,U) | 2 (T, U) |
| UnaryOperator<T> | T | apply(T) | 1 (T) |
| BinaryOperator<T> | T | apply(T,T) | 2 (T, T) |

For the exam, you need to memorize Table. We will give you lots of
practice in this section to help make it memorable. Before you ask, most
of the time we don’t assign the implementation of the interface to a
variable. The interface name is implied, and it is passed directly to the
method that needs it. We are introducing the names so that you can better
understand and remember what is going on. By the next chapter, we will
assume that you have this down and stop creating the intermediate
variable.

Let’s look at how to implement each of these interfaces. Since both
lambdas and method references appear all over the exam, we show an
implementation using both where possible. After introducing the
interfaces, we also cover some convenience methods available on these
interfaces.

## 4.1 Implementing Supplier

## 4.2 Implementing Consumer and BiConsumer

## 4.3 Implementing Predicate and BiPredicate

## 4.4 Implementing Function and BiFunction

## 4.5 Implementing UnaryOperator and BinaryOperator

## 4.6 Checking Functional Interfaces

## 4.7 Using Convenience Methods on Functional Interfaces

By definition, all functional interfaces have a single abstract method. This
doesn’t mean they can have only one method, though. Several of the
common functional interfaces provide a number of helpful default
interface methods.

Table shows the convenience methods on the built-in functional
interfaces that you need to know for the exam. All of these facilitate
modifying or combining functional interfaces of the same type. Note that
Table shows only the main interfaces. The BiConsumer,
BiFunction, and BiPredicate interfaces have similar methods
available.

**Convenience methods**
| Interface instance | Method return type | Method name | Method parameters |
|---|---|---|---|
| Consumer | Consumer | andThen() | Consumer |
| Function | Function | andThen() | Function |
| Function | Function | compose() | Function |
| Predicate | Predicate | and() | Predicate |
| Predicate | Predicate | negate() | — |
| Predicate | Predicate | or() | Predicate |

Let’s start with these two Predicate variables:

```java
Predicate<String> egg = s -> s.contains("egg");
Predicate<String> brown = s -> s.contains("brown");
```

Now we want a Predicate for brown eggs and another for all other
colors of eggs. We could write this by hand, as shown here:

```java
Predicate<String> brownEggs = s -> s.contains("egg") && s.contains("brown");
Predicate<String> otherEggs = s -> s.contains("egg") && !s.contains("brown");
```

This works, but it’s not great. It’s a bit long to read, and it contains
duplication. What if we decide the letter e should be capitalized in egg?
We’d have to change it in three variables: egg, brownEggs, and
otherEggs. A better way to deal with this situation is to use two of the
default methods on Predicate.

```java
Predicate<String> brownEggs = egg.and(brown);
Predicate<String> otherEggs = egg.and(brown.negate());
```

Neat! Now we are reusing the logic in the original Predicate variables
to build two new ones. It’s shorter and clearer what the relationship is
between variables. We can also change the spelling of egg in one place,
and the other two objects will have new logic because they reference it.

Moving on to Consumer, let’s take a look at the andThen() method,
which runs two functional interfaces in sequence.

```java
Consumer<String> c1 = x -> System.out.print("1: " + x);
Consumer<String> c2 = x -> System.out.print(",2: " + x);

Consumer<String> combined = c1.andThen(c2);
combined.accept("Annie"); // 1: Annie,2: Annie
```

Notice how the same parameter is passed to both c1 and c2. This shows
that the Consumer instances are run in sequence and are independent of
each other. By contrast, the compose() method on Function chains
functional interfaces. However, it passes along the output of one to the
input of another.

```java
Function<Integer, Integer> before = x -> x + 1;
Function<Integer, Integer> after = x -> x * 2;
Function<Integer, Integer> combined = after.compose(before);
System.out.println(combined.apply(3)); // 8
```

This time, the before runs first, turning the 3 into 4. Then the after
runs, doubling the 4 to 8. All of the methods in this section are helpful for
simplifying your code as you work with functional interfaces.


## 4.8 Learning the Functional Interfaces for Primitives

### 4.8.1 Functional Interfaces for boolean
### 4.8.2 Functional Interfaces for double, int, and long

# 5. Variables in Lambdas

## 5.1 Listing Parameters

## 5.2 Using Local Variables Inside a Lambda Body

## 5.3 Referencing Variables from the Lambda Body