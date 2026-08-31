# 1. Creating and Manipulating Strings

## 1.1 Create a String

## 1.2 Concatenating

## 1.3 Important String Methods

### 1.3.1 Determining the Length
### 1.3.2 Getting a Single Character
### 1.3.3 Working with Code Points
### 1.3.4 Getting a Substring
### 1.3.5 Finding an Index
### 1.3.6 Adjusting Case
### 1.3.7 Searching for Substrings
### 1.3.8 Replacing Values
### 1.3.9 Removing Whitespace
### 1.3.10 Working with Indentation
### 1.3.11 Checking for Empty or Blank Strings
### 1.3.12 Formatting Values

## 1.4 Checking for Equality

## 1.5 Formatting Values

## 1.6 Method Chaining

# 2. Using the StringBuilder Class

## 2.1 Mutability and Chaining

## 2.2 Creating a StringBuilder

## 2.3 Important StringBuilder Methods

### 2.3.1 Using Common Methods
### 2.3.2 Appending Values
### 2.3.3 Applying Code Points
### 2.3.4 Inserting Data
### 2.3.5 Deleting Contents
### 2.3.6 Replacing Portions
### 2.3.7 Reversing

# 3. Understanding Equality

## 3.1 Comparing equals() and ==
## 3.2 The String Pool

# 4. StringBuffer Class

---

|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\
///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

---


# 1. Creating and Manipulating Strings

## 1.1 Create a String

- Traditional form

String literal and new String()
```java
String s = "Hello";
String s = new String("Hello");
```
From a char array
```java
char[] chars = {'J','a','v','a'};

String s = new String(chars);

System.out.println(s);
```
From a byte array
```java
byte[] bytes = {65, 66, 67};

String s = new String(bytes);

System.out.println(s);
```
Using StringBuilder/StringBuffer
```java
StringBuilder sb = new StringBuilder("Java");

String s = sb.toString();
```

- Text block

```java

String name = """
Fluffy""";

```

## 1.2 Concatenating

1. If both operands are numeric, + means numeric addition.
2. If either operand is a String, + means concatenation.
3. The expression is evaluated left to right.


## 1.3 Important String Methods

### 1.3.1 Length
### 1.3.2 Single Character
```java
public char charAt(int index)
```
### 1.3.3 Code Points
```java
public int codePointAt(int index)
public int codePointBefore(int index)
public int codePointCount(int beginIndex, int endIndex)
```
### 1.3.4 Substring
```java
public String substring(int beginIndex)
public String substring(int beginIndex, int endIndex)
```
### 1.3.5 Finding an Index
```java
public int indexOf(int ch)
public int indexOf(int ch, int fromIndex)
public int indexOf(int ch, int fromIndex, int endIndex)
public int indexOf(String str)
public int indexOf(String str, int fromIndex)
public int indexOf(String str, int fromIndex, int
endIndex)
```
### 1.3.6 toLowerCase and toUpperCase
```java
public String toLowerCase()
public String toUpperCase()
```
### 1.3.7 Equality
```java
public boolean equals(Object obj)
public boolean equalsIgnoreCase(String str)
```
### 1.3.8 Searching for Substrings
```java
public boolean startsWith(String prefix)
public boolean startsWith(String prefix, int fromIndex)
public boolean endsWith(String suffix)
public boolean contains(CharSequence charSeq)
```
### 1.3.9 Replacing Values
```java
public String replace(char oldChar, char newChar)
public String replace(CharSequence target, CharSequence replacement)
```
### 1.3.10 Removing Whitespace
```java
public String strip()
public String stripLeading()
public String stripTrailing()
public String trim()
```
### 1.3.11 Working with Indentation
```java
public String indent(int numberSpaces)
public String stripIndent()
```
### 1.3.12 Checking for Empty or Blank Strings
```java
public boolean isEmpty()
public boolean isBlank()
```

### 1.3.13 Formatting Values

There are methods to format String values using formatting flags. Two
of the methods take the format string as a parameter, and the other uses an
instance for that value. One method takes a Locale, which you learn
about in Chapter 11.

The method parameters are used to construct a formatted String in a
single method call, rather than via a lot of format and concatenation
operations. They return a reference to the instance they are called on so
that operations can be chained together. The method signatures are as
follows:

```java
public static String format(String format, Object… args)
public static String format(Locale loc, String format, Object… args)
public String formatted(Object… args)
```

The following code shows how to use these methods:

```java
var name = "Kate";
var orderId = 5;

// All print: Hello Kate, order 5 is ready
System.out.println("Hello "+name+", order "+orderId+" is ready");
System.out.println(String.format("Hello %s, order %d is ready",
name, orderId));
System.out.println("Hello %s, order %d is ready"
.formatted(name, orderId));
```

In the format() and formatted() operations, the parameters are
inserted and formatted via symbols in the order that they are provided in
the vararg. Table 4.2 lists the ones you should know for the exam.

**Common formatting symbols**
| Symbol | Description |
|---|---|
| %s | Applies to any type, commonly String values |
| %d | Applies to integer values like int and long |
| %f | Applies to floating-point values like float and double |
| %n | Inserts a line break using the system-dependent line separator |

The following example uses all four symbols from Table:

```java
var name = "James";
var score = 90.25;
var total = 100;
System.out.println("%s:%n Score: %f out of %d"
.formatted(name, score, total));
```

This prints the following:
```bash
James:
Score: 90.250000 out of 100
```
Mixing data types may cause exceptions at runtime. For example, the
following throws an exception because a floating-point number is used
when an integer value is expected:

```java
var str = "Food: %d tons".formatted(2.0); // IllegalFormatConversionException
```



## 1.4 Text block

```java
String test = """
    text   \\ implicit line break (\n)
    text\  \\ eliminates line breaks
    text\s \\ implicit line break(\n) plus space(\s)
    text\t \\ implicit line break(\n) plus space(\t)
""";
```

- The indent(int numberSpaces) method

   - Adds or removes spaces at the beginning of each line of the string.

   - If `numberSpaces` is positive → adds spaces.

   - If it is negative → removes spaces (up to the limit).

```java
String block = """
    ola
    oi
    """;

System.out.println(block.indent(2));

```
```bash
  ola
  oi
```

- The stripIndent() method

   - Removes the minimum common margin of spaces on all lines.

   - Useful for "cleaning up" indentation that came from the code.

```java
String block = """
        ola
        oi
        """;

System.out.println(block.stripIndent());

```

```bash

ola
oi

```


## 1.5 Understanding Equality

equals(Object): The equals(Object) method is used to
compare objects, with the default implementation just using
the == operator. You should override the equals(Object)
method any time you want to conveniently compare elements
for equality, especially if this requires checking numerous
fields.

hashCode(): Any time you override equals(Object), you
must override hashCode() to be consistent. This means that
for any two objects, if a.equals(b) is true, then
a.hashCode()==b.hashCode() must also be true. If they
are not consistent, this could lead to invalid data and side
effects in hash-based collections such as HashMap and
HashSet.

**Method signature**
```java

public boolean equals(Object obj)
public boolean equalsIgnoreCase(String str)

public int hashCode()

```

**equals() vs ==**

== compares references:
```java
String a = "Java";
String b = new String("Java");

System.out.println(a == b);
```
```text
false
```
equals() compares content:
```java
System.out.println(a.equals(b));
```
```text
true
```
**String Pool**

The String Pool (also called the String Constant Pool) is a special area in Java memory where Java stores unique String literals to reuse them instead of creating duplicate objects.

- String literal goes to the pool
- Using new String() creates a different object
- Compile-time concatenation uses the pool
- Runtime concatenation does NOT use the pool automatically
- intern() puts a String into the pool

## 1.6 Formatting Values

There are methods to format String values using formatting flags. Two
of the methods take the format string as a parameter, and the other uses an
instance for that value. One method takes a Locale, which you learn
about in Chapter 11.

The method parameters are used to construct a formatted String in a
single method call, rather than via a lot of format and concatenation
operations. They return a reference to the instance they are called on so
that operations can be chained together. The method signatures are as
follows:

```java
public static String format(String format, Object… args)
public static String format(Locale loc, String format, Object… args)
public String formatted(Object… args)
```

The following code shows how to use these methods:

```java
var name = "Kate";
var orderId = 5;

// All print: Hello Kate, order 5 is ready
System.out.println("Hello "+name+", order "+orderId+" is ready");
System.out.println(String.format("Hello %s, order %d is ready", name, orderId));
System.out.println("Hello %s, order %d is ready".formatted(name, orderId));
```

In the format() and formatted() operations, the parameters are
inserted and formatted via symbols in the order that they are provided in
the vararg. Table lists the ones you should know for the exam.

Common formatting symbols
| Symbol | Description |
|---|---|
| `%s` | Applies to any type, commonly String values |
| `%d` | Applies to integer values like int and long |
| `%f` | Applies to floating-point values like float and double |
| `%n` | Inserts a line break using the system-dependent line separator |

The following example uses all four symbols from Table:

```java
var name = "James";
var score = 90.25;
var total = 100;
System.out.println("%s:%n Score: %f out of %d".formatted(name, score, total));
```

This prints the following:
```text
James:
      Score: 90.250000 out of 100
```

Mixing data types may cause exceptions at runtime. For example, the
following throws an exception because a floating-point number is used
when an integer value is expected:

```java
var str = "Food: %d tons".formatted(2.0); // IllegalFormatConversionException
```





## 1.7 Method Chaining

# 2. StringBuilder Class

## 2.1 Mutability and Chaining

## 2.2 Creating a StringBuilder

## 2.3 StringBuilder Methods

### 2.3.1 append
### 2.3.2 codePointAt
### 2.3.3 insert
### 2.3.4 delete
### 2.3.5 replace
### 2.3.6 reverse
### 2.3.7 equals
### 2.3.8 intern


# 3. StringBuffer Class

---

Practice Set 1: 54\
Practice Set 2: 20, 38, 56\
Practice Set 3: 06, 18, 31, 57\
Practice Set 4: 03, 04, 30, 38\
Practice Set 5: 02, 03, 04\
Practice Set 6: 15, 25, 36, 37, 59

