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
## 2.3 Parsing Numbers
## 2.4 Formatting with CompactNumberFormat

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
      Important:
      ```java
      new BigDecimal("10.0").equals(new BigDecimal("10.00"))
      ```
      returns:
      ```bash
      false
      ```
      because scale differs.
      But:
      ```java
      compareTo() == 0
      ```
      returns:
      ```bash
      true
      ```
#### 3.6.2.4 Conversion methods
   Both:
   ```java
   intValue()
   longValue()
   doubleValue()
    ```
    Example:
    ```java
     big.intValue();
    ```


