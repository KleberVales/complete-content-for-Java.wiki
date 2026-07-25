# 1. Supporting Internationalization and Localization

## 1.1 Picking a Locale

## 1.2 Localizing Numbers

### 1.2.1 Formatting Numbers
### 1.2.2 Parsing Numbers
### 1.2.3 Formatting with CompactNumberFormat

## 1.3 Localizing Dates

## 1.4 Specifying a Locale Category

|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||


# 1. Supporting Internationalization and Localization

## 1.1 Picking a Locale

```java
Locale locale3 = Locale.of("hi", "IN");
Locale locale2 = Locale.GERMAN;
Locale locale1 = Locale.getDefault();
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

## 1.2 Localizing Numbers

Factory methods to get a NumberFormat

| Description | Using default Locale and a specified Locale |
|---|---|
| General-purpose formatter | `NumberFormat.getInstance()`<br>`NumberFormat.getInstance(Locale locale)` |
| Same as getInstance | `NumberFormat.getNumberInstance()`<br>`NumberFormat.getNumberInstance(Locale locale)` |
| For formatting monetary amounts | `NumberFormat.getCurrencyInstance()`<br>`NumberFormat.getCurrencyInstance(Locale locale)` |
| For formatting percentages | `NumberFormat.getPercentInstance()`<br>`NumberFormat.getPercentInstance(Locale locale)` |
| Rounds decimal values before displaying | `NumberFormat.getIntegerInstance()`<br>`NumberFormat.getIntegerInstance(Locale locale)` |
| Returns compact number formatter | `NumberFormat.getCompactNumberInstance()`<br>`NumberFormat.getCompactNumberInstance(Locale locale, NumberFormat.Style formatStyle)` |

## 1.3 Localizing Dates

Factory methods to get a DateTimeFormatter

| Description | Using default Locale |
|---|---|
| For formatting dates | `DateTimeFormatter.ofLocalizedDate(FormatStyle dateStyle)` |
| For formatting times | `DateTimeFormatter.ofLocalizedTime(FormatStyle timeStyle)` |
| For formatting dates and times | `DateTimeFormatter.ofLocalizedDateTime(FormatStyle dateStyle, FormatStyle timeStyle)`<br>`DateTimeFormatter.ofLocalizedDateTime(FormatStyle dateTimeStyle)` |

Each method in the table takes a FormatStyle parameter (or two) with possible values SHORT, MEDIUM, LONG, and FULL. For the exam, you are not required to know the format of each of these styles.

What if you need a formatter for a specific locale? Easy enough—just append withLocale(locale) to the method call.

Let’s put it all together. Take a look at the following code snippet:

```java
public static void print(DateTimeFormatter dtf,
LocalDateTime dateTime, Locale locale) {
      System.out.println(dtf.format(dateTime) + " --- " + dtf.withLocale(locale).format(dateTime));
} 
public static void main(String[] args) {
      Locale.setDefault(Locale.of("en", "US"));
      var italy = Locale.of("it", "IT");
      var dt = LocalDateTime.of(2025, Month.OCTOBER, 20, 15, 12, 34); // 10/20/25 --- 20/10/25
      print(DateTimeFormatter.ofLocalizedDate(FormatStyle.SHORT), dt, italy); // 3:12 PM --- 15:12
      print(DateTimeFormatter.ofLocalizedTime(FormatStyle.SHORT), dt, italy); // 10/20/25, 3:12 PM --- 20/10/25, 15:12
      print(DateTimeFormatter.ofLocalizedDateTime( FormatStyle.SHORT, FormatStyle.SHORT), dt, italy);
}
```

## 1.4 Specifying a Locale Category

When you call Locale.setDefault() with a locale, several display and formatting options are internally selected. If you require finer-grained
control of the default locale, Java subdivides the underlying formatting options into distinct categories with the Locale.Category enum.

The Locale.Category enum is a nested element in Locale that supports distinct locales for displaying and formatting data. For the exam, you
should be familiar with the two enum values in Table.

Locale.Category values

| Value | Description |
|---|---|
| DISPLAY | Category used for displaying data about locale |
| FORMAT | Category used for formatting dates, numbers, or currencies |

When you call Locale.setDefault() with a locale, the DISPLAY and FORMAT are set together. Let’s take a look at an example:

```java
public static void printCurrency(Locale locale, double money) {
     System.out.println(NumberFormat.getCurrencyInstance().format(money)+ ", " + locale.getDisplayLanguage());
} 
public static void main(String[] args) {

     var spain = Locale.of("es", "ES");
     var money = 1.23; // Print with default locale
     Locale.setDefault(Locale.of("en", "US"));
     printCurrency(spain, money); // $1.23, Spanish 

     // Print with selected locale display
     Locale.setDefault(Category.DISPLAY, spain);
     printCurrency(spain, money); // $1.23, español 

     // Print with selected locale format
     Locale.setDefault(Category.FORMAT, spain);
      printCurrency(spain, money); // 1,23 €, español
}
```

The code prints the same data three times. First it prints the money
variable and the language value of spain using the locale en_US. Then it
prints it using the DISPLAY category of es_ES, while the FORMAT category
remains en_US. Finally, it prints the data using both categories set to
es_ES.

For the exam, you do not need to memorize the various display and
formatting options for each category. You just need to know that you can
set parts of the locale independently. You should also know that calling
Locale.setDefault(Locale.US) after the previous code snippet will
change both locale categories to en_US.


