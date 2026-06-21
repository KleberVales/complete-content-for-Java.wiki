# Loading Properties

# Creating a Resource Bundle

# Picking a Resource Bundle

# Selecting Resource Bundle Values

# Formatting Messages

# Using the Properties Class

|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\
///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||


# Loading Properties with Resource Bundles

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

# Creating a Resource Bundle

```java
var us = Locale.of("en", "US");
ResourceBundle rb = ResourceBundle.getBundle("Zoo", us);

rb.keySet().stream().map(k -> k + ": " + rb.getString(k)).forEach(System.out::println);
```

# Picking a Resource Bundle

There are two methods for obtaining a resource bundle that you should be familiar with for the exam.

```java
ResourceBundle.getBundle("name");
ResourceBundle.getBundle("name", locale);
```

learn these steps:

1. Look for the resource bundle for the requested locale, followed by the one for the default locale.
2. For each locale, check the language/country, followed by just the language.
3. Use the default resource bundle if no matching locale can be found.

# Selecting Resource Bundle Values

# Formatting Messages

# Using the Properties Class