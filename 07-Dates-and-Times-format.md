# Working with Dates and Times

### Creating Dates and Times

### Manipulating Dates and Times

### Working with Periods

### Working with Durations

### Period vs. Duration

### Working with Instants

### Accounting for Daylight Saving Time

# Formatting Dates and Times

### Customizing the Date/Time Format

### Learning the Standard Date/Time Symbols

### Selecting a format() Method

### Adding Custom Text Values

///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\


# Working with Dates and Times

### Creating Dates and Times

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

### Manipulating Dates and Times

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

### Working with Periods

Period.ofYears(1)\
Period.ofMonths(3)\
Period.ofWeeks(-3)\
Period.ofDays(2)\
Period.of(1, 0, 7)

Period.between(oldYears, newYears) //P7D   ->  Period.between(newYears, oldYears) //P-7D

date.plus(period)\
dateTime.plus(period)

### Working with Durations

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

### Period vs. Duration

### Working with Instants

Instant.now()

Duration.between(instanteBefore, instanteLater)

zonedDateTime.toInstant(); // 2025–05–25T15:55:00Z -> The Z means: UTC+00:00 -> 2025-05-25T11:55-04:00[US/Eastern] -> Offset: -04:00


### Accounting for Daylight Saving Time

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



# Formatting Dates and Times

### Customizing the Date/Time Format

### Learning the Standard Date/Time Symbols

### Selecting a format() Method

### Adding Custom Text Values