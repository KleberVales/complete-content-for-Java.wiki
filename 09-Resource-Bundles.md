# 1. Loading Properties with Resource Bundles

## 1.1 Creating a Resource Bundle

## 1.2 Picking a Resource Bundle

## 1.3 Selecting Resource Bundle Values

## 1.4 Formatting Messages

## 1.5 Using the Properties Class

|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\
///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||


# 1. Loading Properties with Resource Bundles

A resource bundle contains the locale-specific objects to be used by a
program. It is like a map with keys and values. The resource bundle is
commonly stored in a properties file. A properties file is a text file in a
specific format with key/value pairs.

We thought about which locales we need to support, and we came up with these four:

```java
Locale us = Locale.of("en", "US");
Locale france = Locale.of("fr", "FR");
Locale englishCanada = Locale.of("en", "CA");
Locale frenchCanada = Locale.of("fr", "CA");
```

In the next sections, we create a resource bundle using properties files. It
is conceptually similar to a Map<String,String>, with each line
representing a different key/value. The key and value are separated by an
equal sign (=) or colon (:). To keep things simple, we use an equal sign
throughout this chapter. We also look at how Java determines which
resource bundle to use.

## 1.1 Creating a Resource Bundle

```java
var us = Locale.of("en", "US");
ResourceBundle rb = ResourceBundle.getBundle("Zoo", us);

rb.keySet().stream().map(k -> k + ": " + rb.getString(k)).forEach(System.out::println);
```

## 1.2 Picking a Resource Bundle

There are two methods for obtaining a resource bundle that you should be familiar with for the exam.

```java
ResourceBundle.getBundle("name");
ResourceBundle.getBundle("name", locale);
```

learn these steps:

1. Look for the resource bundle for the requested locale, followed by the one for the default locale.
2. For each locale, check the language/country, followed by just the language.
3. Use the default resource bundle if no matching locale can be found.

## 1.3 Selecting Resource Bundle Values

## 1.4 Formatting Messages

Often we just want to output the text data from a resource bundle, but sometimes you want to format that data with parameters. In real programs, it is common to substitute variables in the middle of a resource bundle string. The convention is to use a number inside braces such as {0}, {1}, etc. The number indicates the order in which the parameters will be passed. Although resource bundles don’t support this directly, the MessageFormat class does.

For example, suppose that we had this property defined:

```properties
helloGreeting=Hello, {0} and {1}
```

In Java, we can read in the value normally. After that, we can run it through the MessageFormat class to substitute the parameters. The second parameter to format() is a vararg, allowing you to specify any number of input values.

Suppose we have a resource bundle rb:

```java
String greeting = rb.getString("helloGreeting");
System.out.print(MessageFormat.format(greeting, "Tammy", "Henry"));
```

This will print the following:

```text
Hello, Tammy and Henry
```

## 1.5 Using the Properties Class

When working with the ResourceBundle class, you may also come across the Properties class. It functions like the HashMap class that you learned about in Chapter 9, “Collections and Generics,” except that it uses String values for the keys and values. Let’s create one and set some values.

```java
import java.util.Properties;
public class ZooOptions {
   public static void main(String[] args) {
      var props = new Properties();
      props.setProperty("name", "Our zoo");
      props.setProperty("open", "10am");
   }
}
```

The Properties class is commonly used in handling values that may not exist.

```java
System.out.println(props.getProperty("camel"));
// null
System.out.println(props.getProperty("camel", "Bob"));
// Bob
```

If a key were passed that actually existed, both statements would print it.
This is commonly referred to as providing a default, or a backup value,
for a missing key.

The Properties class also includes a get() method, but only
getProperty() allows for a default value. For example, the following
call is invalid since get() takes only a single parameter:

```java
props.get("open"); // 10am
props.get("open", "The zoo will be open soon"); // DOES NOT COMPILE
```



