# Supporting Internationalization and Localization

### Picking a Locale

### Localizing Numbers

### Formatting Numbers

### Parsing Numbers

### Formatting with CompactNumberFormat

### Localizing Dates

### Specifying a Locale Category

|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||


# Supporting Internationalization and Localization

### Picking a Locale

```java
Locale locale1 = Locale.getDefault();
Locale locale2 = Locale.GERMAN;
Locale locale3 = Locale.of("hi", "IN");
Locale locale4 = new Locale.Builder().setLanguage("en").setRegion("US").build();
Locale locale5 = new Locale.Builder().setRegion("US").setLanguage("en").build();
```

The Locale class is in the java.util package. The first useful Locale
to find is the user’s current locale. Try running the following code on your
computer:

```java
Locale locale = Locale.getDefault();
System.out.println(locale);
```

The first
is to use the built-in constants in the Locale class, available for some
common locales.

```java
System.out.println(Locale.GERMAN); // de
System.out.println(Locale.GERMANY); // de_DE
```

The second way of selecting a Locale is to use the factory Locale.of()
methods. You can pass just a language, or both a language and country:

```java
System.out.println(Locale.of("fr")); // fr
System.out.println(Locale.of("hi", "IN")); // hi_IN
```

When we run it, it prints en_US. It might be different for you. This default
output tells us that our computers are using English and are sitting in the
United States.

<img width="1003" height="538" alt="Captura de tela 2026-06-21 100557" src="https://github.com/user-attachments/assets/616efcaf-8987-4dd2-9b76-87c705c06077" />

US // Cannot have country without language\
enUS // Missing underscore\
US_en // The country and language are reversed\
EN // Language must be lowercase

The corrected versions are en and en_US.

### Localizing Numbers

Factory methods to get a NumberFormat

| Description | Using default Locale and a specified Locale |
|---|---|
| General-purpose formatter | `NumberFormat.getInstance()`<br>`NumberFormat.getInstance(Locale locale)` |
| Same as getInstance | `NumberFormat.getNumberInstance()`<br>`NumberFormat.getNumberInstance(Locale locale)` |
| For formatting monetary amounts | `NumberFormat.getCurrencyInstance()`<br>`NumberFormat.getCurrencyInstance(Locale locale)` |
| For formatting percentages | `NumberFormat.getPercentInstance()`<br>`NumberFormat.getPercentInstance(Locale locale)` |
| Rounds decimal values before displaying | `NumberFormat.getIntegerInstance()`<br>`NumberFormat.getIntegerInstance(Locale locale)` |
| Returns compact number formatter | `NumberFormat.getCompactNumberInstance()`<br>`NumberFormat.getCompactNumberInstance(Locale locale, NumberFormat.Style formatStyle)` |

### Localizing Dates

### Specifying a Locale Category
