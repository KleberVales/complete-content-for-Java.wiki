# 1. Formatting Values

## 1.1 Formatting Numbers

# 2. Supporting Internationalization and Localization

## 2.1 Localizing Numbers
## 2.2 Formatting Numbers
## 2.3 Parsing Numbers
## 2.4 Formatting with CompactNumberFormat

# 3. Calculating with Math APIs

## 3.1 Finding the Minimum and Maximum
## 3.2 Rounding Numbers
## 3.3 Determining the Ceiling and Floor
## 3.4 Calculating Exponents
## 3.5 Generating Random Numbers
## 3.6 Using BigInteger and BigDecimal

|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

# 1. Formatting Values

## 1.1 Formatting Numbers

| Symbol | Meaning | Examples |
|--------|----------|---------|
| # | Omit position if no digit exists for it. | $2.2 |
| 0 | Put 0 in position if no digit exists for it. | $002.20 |

These examples should help illuminate how these symbols work:

```java
12: double d = 1234.567;
13: NumberFormat f1 = new DecimalFormat("###,###,###.0");
14: System.out.println(f1.format(d)); // 1,234.6
15:
16: NumberFormat f2 = new DecimalFormat("000,000,000.00000");
17: System.out.println(f2.format(d)); // 000,001,234.56700
18:
19: NumberFormat f3 = new DecimalFormat("Your Balance $#,###,###.##");
20: System.out.println(f3.format(d)); // Your Balance $1,234.57
```

# 2. Supporting Internationalization and Localization

## 2.1 Localizing Numbers

It might surprise you that formatting or parsing currency and number
values can change depending on your locale. For example, in the United
States, the dollar sign is prepended before the value along with a decimal
point for values less than one dollar, such as $2.15. In Germany, though,
the euro symbol is appended to the value along with a comma for values
less than one euro, such as 2,15 €.

Luckily, the java.text package includes classes to save the day. The
following sections cover how to format numbers, currency, and dates
based on the locale.
The first step to formatting or parsing data is the same: obtain an instance
of a NumberFormat. Table 11.8 shows the available factory methods.

Factory methods to get a NumberFormat

| Description | Using default Locale and a specified Locale |
|---|---|
| General-purpose formatter | `NumberFormat.getInstance()`<br>`NumberFormat.getInstance(Locale locale)` |
| Same as getInstance | `NumberFormat.getNumberInstance()`<br>`NumberFormat.getNumberInstance(Locale locale)` |
| For formatting monetary amounts | `NumberFormat.getCurrencyInstance()`<br>`NumberFormat.getCurrencyInstance(Locale locale)` |
| For formatting percentages | `NumberFormat.getPercentInstance()`<br>`NumberFormat.getPercentInstance(Locale locale)` |
| Rounds decimal values before displaying | `NumberFormat.getIntegerInstance()`<br>`NumberFormat.getIntegerInstance(Locale locale)` |
| Returns compact number formatter | `NumberFormat.getCompactNumberInstance()`<br>`NumberFormat.getCompactNumberInstance(Locale locale, NumberFormat.Style formatStyle)` |

## 2.2 Formatting Numbers

When we format data, we convert it from a structured object or primitive
value into a String. The NumberFormat.format() method formats the
given number based on the locale associated with the NumberFormat
object.

Let’s go back to our zoo for a minute. For marketing literature, we want
to share the average monthly number of visitors to the San Diego Zoo.
The following shows printing out the same number in three different
locales:

```java
int attendeesPerYear = 3_200_000;
int attendeesPerMonth = attendeesPerYear / 12;

var us = NumberFormat.getInstance(Locale.US);
System.out.println(us.format(attendeesPerMonth)); // 266,666

var gr = NumberFormat.getInstance(Locale.GERMANY);
System.out.println(gr.format(attendeesPerMonth)); // 266.666

var ca = NumberFormat.getInstance(Locale.CANADA_FRENCH);
System.out.println(ca.format(attendeesPerMonth)); // 266 666
```

This shows how our U.S., German, and French Canadian guests can all
see the same information in the number format they are accustomed to
using. In practice, we would just call NumberFormat.getInstance()
and rely on the user’s default locale to format the output.

Formatting currency works the same way.

```java
double price = 48;
var myLocale = NumberFormat.getCurrencyInstance();
System.out.println(myLocale.format(price));
```
When run with the default locale of en_US for the United States, this code
outputs $48.00. On the other hand, when run with the default locale of
en_GB for Great Britain, it outputs £48.00.

Finally, the exam may have examples that show formatting percentages:

```java
double successRate = 0.802;
var us = NumberFormat.getPercentInstance(Locale.US);
System.out.println(us.format(successRate)); // 80%
var gr = NumberFormat.getPercentInstance(Locale.GERMANY);
System.out.println(gr.format(successRate)); // 80 %
```

Not much difference, we know, but you should at least be aware that the
ability to print a percentage is locale-specific for the exam!

## 2.3 Parsing Numbers

When we parse data, we convert it from a String to a structured object
or primitive value. The NumberFormat.parse() method accomplishes
this and takes the locale into consideration.

For example, if the locale is the English/United States (en_US) and the
number contains commas, the commas are treated as formatting symbols.
If the locale relates to a country or language that uses commas as a
decimal separator, the comma is treated as a decimal point.

Let’s look at an example. The following code parses a discounted ticket
price with different locales. The parse() method throws a checked
ParseException, so make sure to handle or declare it in your own code.

```java
String s = "40.45";

var en = NumberFormat.getInstance(Locale.US);
System.out.println(en.parse(s)); // 40.45

var fr = NumberFormat.getInstance(Locale.FRANCE);
System.out.println(fr.parse(s)); // 40
```

In the United States, a dot (.) is part of a number, and the number is
parsed as you might expect. France does not use a decimal point to
separate numbers. Java parses it as a formatting character, and it stops
looking at the rest of the number. The lesson is to make sure that you
parse using the right locale!

The parse() method is also used for parsing currency. For example, we
can read in the zoo’s monthly income from ticket sales:

```java
String income = "$92,807.99";
var cf = NumberFormat.getCurrencyInstance();
double value = (Double) cf.parse(income);
System.out.println(value); // 92807.99
```

The currency string "$92,807.99" contains a dollar sign and a comma.
The parse method strips out the characters and converts the value to a
number. The return value of parse is a Number object. Number is the
parent class of all the java.lang wrapper classes, so the return value can
be cast to its appropriate data type. The Number is cast to a Double and
then automatically unboxed into a double.

## 2.4 Formatting with CompactNumberFormat

The second class that inherits NumberFormat that you need to know for
the exam is CompactNumberFormat. If you haven’t seen it before, don’t
worry, we’ll cover it in this section.

CompactNumberFormat is similar to DecimalFormat, but it is designed
to be used in places where print space may be limited. It is opinionated in
the sense that it picks a format for you, and locale-specific in that output
can change depending on your location.

Consider the following sample code that applies a
CompactNumberFormat to a group of locales, using a static import for
Style (an enum with value SHORT or LONG):

```java

var formatters = Stream.of(
NumberFormat.getCompactNumberInstance(),
NumberFormat.getCompactNumberInstance(Locale.getDefault(), Style.SHORT),
NumberFormat.getCompactNumberInstance(Locale.getDefault(), Style.LONG),
NumberFormat.getCompactNumberInstance(Locale.GERMAN, Style.SHORT),
NumberFormat.getCompactNumberInstance(Locale.GERMAN, Style.LONG),
NumberFormat.getNumberInstance());
formatters.map(s ->
s.format(7_123_456)).forEach(System.out::println);
```

The following is printed by this code when run in the en_US locale (line
breaks added for readability):

```bash
7M
7M
7 million
7 Mio.
7 Millionen
7,123,456
```

Notice that the first two lines are the same. If you don’t specify a style,
SHORT is used by default. Next, notice that the values except the last one
(which doesn’t use a compact number formatter) are truncated. There’s a
reason it’s called a compact number formatter! Also, notice that the short
form uses common labels for large values, such as K for thousand. Last
but not least, the output may differ for you when you run this, as it was
run in an en_US locale.

Using the same formatters, let’s try another example:

```java
formatters.map(s -> s.format(314_900_000)).forEach(System.out::println);
```

This prints the following when run in the en_US locale:
```bash
315M
315M
315 million
315 Mio.
315 Millionen
314,900,000
```

Notice that the third digit is automatically rounded up for the entries that
use a CompactNumberFormat. The following summarizes the rules for
CompactNumberFormat:

- First it determines the highest range for the number, such as thousand (K), million (M), billion (B), or trillion (T).

- It then returns up to the first three digits of that range, rounding the last digit as needed.

- Finally, it prints an identifier. If SHORT is used, a symbol is returned. If LONG is used, a space followed by a word is returned.

For the exam, make sure you understand the difference between the
SHORT and LONG formats and common symbols like M for million.

CompactNumberFormat can also be used for parsing, although not
always in the way you might expect! Consider this example:

```java
20: var locale = Locale.of("en", "US");
21: var compact = NumberFormat.getCompactNumberInstance(
22: locale, Style.SHORT);
23: System.out.println(compact.format(1_000_000)); // 1M
24: System.out.println(compact.parse("1M")); // 1000000
25: System.out.println(compact.parse("1000000")); // 1000000
26: System.out.println(compact.parse("1,000,000")); // 1
27: System.out.println(compact.parse("$1000000")); // ParseException
```

Lines 20-23 should look familiar. They print a million using the short
format of 1M. Lines 24 and 25 shows that the format is flexible in taking
the original or shortened format. Line 26 might surprise you as Java stops
at the initial punctuation and only prints 1. By contrast, line 27 is a road
too far. Java doesn’t know what to do with the $ and throws a
ParseException.

# 3. Calculating with Math APIs

## 3.1 Finding the Minimum and Maximum

The method signatures for Math.min() are as follows:

```java
public static double min(double a, double b)
public static float min(float a, float b)
public static int min(int a, int b)
public static long min(long a, long b)
```

## 3.2 Rounding Numbers

The method signatures for Math.round() are as follows:

```java

public static long round(double num)
public static int round(float num)

long low = Math.round(123.45); // 123
long high = Math.round(123.50); // 124
int fromFloat = Math.round(123.45f); // 123

```

## 3.3 Determining the Ceiling and Floor

The method signatures are as follows:

```java
public static double ceil(double num)
public static double floor(double num)
```

The following shows how to use these methods:

```java
double c = Math.ceil(3.14); // 4.0
double f = Math.floor(3.14); // 3.0
```

## 3.4 Calculating Exponents

The method signature is as follows:

```java
public static double pow(double number, double exponent)
```

The following shows how to use this method:

```java
double squared = Math.pow(5, 2); // 25.0
```

## 3.5 Generating Random Numbers

```java
public static double random()
```

## 3.6 Using BigInteger and BigDecimal

### 3.6.1 BigInteger

#### 3.6.1.1 Creating

Only accepts a long
```java
var a = BigInteger.valueOf(100L);
var b = BigInteger.valueOf(20L);
```
Here there is no constructor that accepts int or long directly:
```java
BigInteger a = new BigInteger("100");
BigInteger b = new BigInteger("20");
```

#### 3.6.1.2 Arithmetic methods
   - addition
      ```java
      a.add(b);   // 120
      ```
   - Subtraction
      ```java
      a.subtract(b); // 80
      ```
   - Multiplication
      ```java
      a.multiply(b); // 2000
      ```
   - Division
      ```java
      a.divide(b); // 5
      ```
   - Modulo
      ```java
      a.remainder(b); // 0
      ```
   - Power
     ```java
     pow()
     ```

#### 3.6.1.3 Comparison

```java
   compareTo()
```

Returns:

```text
-1 → smaller
 0 → equal
 1 → greater
```

#### 3.6.1.4 Constants

```java
BigInteger.ZERO
BigInteger.ONE
BigInteger.TWO
```

### 3.6.2 BigDecimal (java.math.BigDecimal)

#### 3.6.2.1 creation

Accepts long and double

```java
var a = BigDecimal.valueOf(10.50);`
var b = BigDecimal.valueOf(2.00);`
```

Accepts int, long, float, double and string
```java
BigDecimal a = new BigDecimal("10.50");
BigDecimal b = new BigDecimal("2.00");
```

#### 3.6.2.2 Arithmetic

   - Same methods:
      ```java
         add()
         subtract()
         multiply()
         divide()
      ```
   - Important difference: divide()
      - BigDecimal division may need rounding:
      ```java
      a.divide(b);
      ```
      - throw
      ```bash
      ArithmeticException
      ```
      - bacause
      ```text
      10 / 3 = 3.333333...
      ```
      - Need:
      ```java
      a.divide(b, 2, RoundingMode.HALF_UP);
      ```
      - Result:
      ```text
      3.33
      ```
   - Scale methods
      - setScale()
      Controls decimal places:
      ```java
         BigDecimal x = new BigDecimal("10.567");

         x.setScale(2);
      ```
      Result:
      ```text
         10.57
      ```
      - scale()
      Returns decimal places:
      ```java
      x.scale();
      ```
      Example:
      ```java
      new BigDecimal("10.50").scale();
      ```
      returns:
      ```text
      2
      ```
#### 3.6.2.3 Comparison

   - Same:

      ```java
       compareTo()
      ```

   - Important:

      ```java
      new BigDecimal("10.0").equals(new BigDecimal("10.00"))
      ```

      returns:
      ```bash
      false
      ```

   - because scale differs.
      But:
      ```java
      compareTo() == 0
      ```

      returns:
      ```bash
      true
      ```
#### 3.6.2.4 Conversion methods

   - Both:

   ```java

      intValue()
      longValue()
      doubleValue()

    ```

   - Example:

    ```java
       big.intValue();
    ```


