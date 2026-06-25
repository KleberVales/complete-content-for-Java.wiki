# 1. Working with Dates and Times

## 1.1 Creating Dates and Times

## 1.2 Manipulating Dates and Times

## 1.3 Working with Periods

## 1.4 Working with Durations

## 1.5 Period vs. Duration

## 1.6 Working with Instants

## 1.7 Accounting for Daylight Saving Time

# 2. Formatting Dates and Times

## 2.1 Customizing the Date/Time Format

## 2.2 Learning the Standard Date/Time Symbols

## 2.3 Selecting a format() Method

## 2.4 Adding Custom Text Values

///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\


# 1. Working with Dates and Times

## 1.1 Creating Dates and Times

**LocalDate** Contains just a date—no time and no time zone. A good example of LocalDate is your birthday this year. It is your birthday for a full day, regardless of what time it is.

- LocalDate.now();
- LocalDate.of(2026, 5, 25);  -> month: 1-12, day: 1-31 depending on the month; compile but throw a DateTimeException
- LocalDate.ofYearDay(2026, 145);
- LocalDate.parse("2026-05-25");
- LocalDate.ofEpochDay(100);

**LocalTime** Contains just a time—no date and no time zone. A good example of LocalTime is midnight. It is midnight at the same time every day.

- LocalTime.now()
- LocalTime.of(...)
- LocalTime.parse(...)
- LocalTime.ofSecondOfDay(...)
- LocalTime.ofNanoOfDay(...)

**LocalDateTime** Contains both a date and time but no time zone. A good example of LocalDateTime is “the stroke of midnight on New Year’s Eve.”

- LocalDateTime.now()
- LocalDateTime.of(...)
- LocalDateTime.parse(...)
- LocalDateTime.of(LocalDate, LocalTime)

- date.atTime(...)
- date.atStartOfDay()

**ZonedDateTime** Contains a date, time, and time zone. A good example of ZonedDateTime is “a conference call at 9 a.m. EST.” If you live in California, you’ll have to get up really early since the call is at 6 a.m. local time!

- ZonedDateTime.now()
- ZonedDateTime.now(ZoneId) -> ZoneId.of("Europe/London")  // returns ZoneId

- ZonedDateTime.of(...)
- ZonedDateTime.of(LocalDateTime, ZoneId)

- ZonedDateTime.parse(...)

- localDateTime.atZone(...)
- localDate.atStartOfDay(zone)

## 1.2 Manipulating Dates and Times

**- LocalDate**

```java
12: var date = LocalDate.of(2025, Month.JANUARY, 20);
13: System.out.println(date); // 2025–01–20
14: date = date.plusDays(2);
15: System.out.println(date); // 2025–01–22
16: date = date.plusWeeks(1);
17: System.out.println(date); // 2025–01–29
18: date = date.plusMonths(1);
19: System.out.println(date); // 2025–02–28
20: date = date.plusYears(5);
21: System.out.println(date); // 2030–02–28
```

plusYears()\
minusYears()\
withYear()\
withDayOfYear()

plusMonths()\
minusMonths()\
withMonth()

plusWeeks()\
minusWeeks()

plusDays()\
minusDays()\
withDayOfMonth()


**- LocalTime**

plusHours()\
minusHours()\
withHour()

plusMinutes()\
minusMinutes()\
withMinute()

plusSeconds()\
minusSeconds()\
withSecond()

plusNanos()\
minusNanos()\
withNano()

**- LocalDateTime**

```java
22: var date = LocalDate.of(2025, Month.JANUARY, 20);
23: var time = LocalTime.of(5, 15);
24: var dateTime = LocalDateTime.of(date, time);
25: System.out.println(dateTime); // 2025–01–20T05:15
26: dateTime = dateTime.minusDays(1);
27: System.out.println(dateTime); // 2025–01–19T05:15
28: dateTime = dateTime.minusHours(10);
29: System.out.println(dateTime); // 2025–01–18T19:15
30: dateTime = dateTime.minusSeconds(30);
31: System.out.println(dateTime); // 2025–01–18T19:14:30
```

All methods of LocalDate and LocalTime

**- ZonedDateTime**

All of the above

## 1.3 Working with Periods

Period.ofYears(1)\
Period.ofMonths(3)\
Period.ofWeeks(-3)\
Period.ofDays(2)\
Period.of(1, 0, 7)

Period.between(oldYears, newYears) //P7D   ->  Period.between(newYears, oldYears) //P-7D

date.plus(period)\
dateTime.plus(period)

## 1.4 Working with Durations

Duration.ofDays(1); // PT24H\
Duration.ofHours(1); // PT1H\
Duration.ofMinutes(1); // PT1M\
Duration.ofSeconds(10); // PT10S\
Duration.ofMillis(1); // PT0.001S\
Duration.ofNanos(1); // PT0.000000001S

Duration.of(1, ChronoUnit.DAYS);\
Duration.of(1, ChronoUnit.HOURS);\
Duration.of(1, ChronoUnit.MINUTES);\
Duration.of(10, ChronoUnit.SECONDS);\
Duration.of(1, ChronoUnit.MILLIS);\
Duration.of(1, ChronoUnit.NANOS);

dateTime.plus(duration)\
time.plus(duration)\
date.plus(duration)); // UnsupportedTemporalTypeException

```java
LocalTime start = LocalTime.of(10, 0);
LocalTime end = LocalTime.of(12, 30);

long hours = ChronoUnit.HOURS.between(start, end);

System.out.println(hours);
```

## 1.5 Period vs. Duration

## 1.6 Working with Instants

Instant.now()

Duration.between(instanteBefore, instanteLater)

zonedDateTime.toInstant(); // 2025–05–25T15:55:00Z -> The Z means: UTC+00:00 -> 2025-05-25T11:55-04:00[US/Eastern] -> Offset: -04:00


## 1.7 Accounting for Daylight Saving Time

<img width="966" height="651" alt="Captura de tela 2026-06-17 090501" src="https://github.com/user-attachments/assets/6ca85ab3-41cc-4e99-8dc9-ed5694639948" />

For example, on March 9, 2025, we move our clocks forward an hour and jump from 2:00 a.m. to 3:00 a.m. This means that there is no 2:30 a.m.
that day. If we wanted to know the time an hour later than 1:30, it would be 3:30.

```java
var date = LocalDate.of(2025, Month.MARCH, 9);
var time = LocalTime.of(1, 30);
var zone = ZoneId.of("US/Eastern");
var dateTime = ZonedDateTime.of(date, time, zone);
System.out.println(dateTime); // 2025–03-09T01:30-05:00[US/Eastern]
System.out.println(dateTime.getHour()); // 1
System.out.println(dateTime.getOffset()); // -05:00
dateTime = dateTime.plusHours(1);
System.out.println(dateTime); // 2025–03-09T03:30-04:00[US/Eastern]
System.out.println(dateTime.getHour()); // 3
System.out.println(dateTime.getOffset()); // -04:00
```

Similarly, in November, an hour after the initial 1:30 a.m. is also 1:30 a.m. because at 2:00 a.m. we repeat the hour. This time, try to calculate
the GMT time yourself for all three times to confirm that we really do move only one hour at a time.

```java
var date = LocalDate.of(2025, Month.NOVEMBER, 2);
var time = LocalTime.of(1, 30);
var zone = ZoneId.of("US/Eastern");
var dateTime = ZonedDateTime.of(date, time, zone);
System.out.println(dateTime); //
2025-11-02T01:30-04:00[US/Eastern]
dateTime = dateTime.plusHours(1);
System.out.println(dateTime); //
2025-11-02T01:30-05:00[US/Eastern]
dateTime = dateTime.plusHours(1);
System.out.println(dateTime); //
2025-11-02T02:30-05:00[US/Eastern]
```



# 2. Formatting Dates and Times

The date and time classes support many methods to get data out of them.

```java
LocalDate date = LocalDate.of(2025, Month.OCTOBER, 20);
System.out.println(date.getDayOfWeek()); // MONDAY
System.out.println(date.getMonth()); // OCTOBER
System.out.println(date.getYear()); // 2025
System.out.println(date.getDayOfYear()); // 293
```

Java provides a class called DateTimeFormatter to display standard formats.

```java
LocalDate date = LocalDate.of(2025, Month.OCTOBER, 20);
LocalTime time = LocalTime.of(11, 12, 34);
 LocalDateTime dt = LocalDateTime.of(date, time);
System.out.println(date.format(DateTimeFormatter.ISO_LOCAL_DATE));
System.out.println(time.format(DateTimeFormatter.ISO_LOCAL_TIME));
System.out.println(dt.format(DateTimeFormatter.ISO_LOCAL_DATE_TIME));
```

The code snippet prints the following:
```text
2025-10-20
11:12:34
2025-10-20T11:12:34
```

The DateTimeFormatter will throw an exception if it encounters an incompatible type. For example, each of the following will produce an exception at runtime since it attempts to format a date with a time value, and vice versa:

```java
date.format(DateTimeFormatter.ISO_LOCAL_TIME); // RuntimeException
time.format(DateTimeFormatter.ISO_LOCAL_DATE); // RuntimeException
```

## 2.1 Customizing the Date/Time Format

If you don’t want to use one of the predefined formats, DateTimeFormatter supports a custom format using a date format String.

```java
var f = DateTimeFormatter.ofPattern("MMMM dd, yyyy ’at’ hh:mm");
System.out.println(dt.format(f)); // October 20, 2025 at 11:12
```

## 2.2 Learning the Standard Date/Time Symbols

Common date/time symbols

Symbol | Meaning | Examples
-- | -- | --
y | Year | 25, 2025
M | Month | 1, 01, Jan, January
d | Day | 5, 05
H | 24-Hour Clock | 15
h | 12-Hour Clock | 9, 09
m | Minute | 45
s | Second | 52
a | AM/PM Marker | AM, PM
z | Time Zone Name | Eastern Standard Time, EST
Z | Time Zone Offset | -0400, +0100

Supported date/time symbols

<img width="871" height="540" alt="Captura de tela 2026-06-17 093052" src="https://github.com/user-attachments/assets/ead93f15-6ba8-433b-8728-179d497f619f" />



## 2.3 Selecting a format() Method

```java

var dateTime = LocalDateTime.of(2025, Month.OCTOBER, 20, 6, 15, 30);
var formatter = DateTimeFormatter.ofPattern("MM/dd/yyyy hh:mm:ss");
System.out.println(dateTime.format(formatter)); // 10/20/2025 06:15:30
System.out.println(formatter.format(dateTime)); // 10/20/2025 06:15:30

```

## 2.4 Adding Custom Text Values

- dt.format(f1) + "at" + dt.format(f2));
- .ofPattern("MMMM dd, yyyy ’at’ hh:mm");
- .ofPattern("MMMM dd’, Party’’s at’ hh:mm");


---

Practice Set 1: 31, 36, 40, 43

Practice Set 2: 05, 06, 12, 14, 21, 31, 42, 47, 50, 55


