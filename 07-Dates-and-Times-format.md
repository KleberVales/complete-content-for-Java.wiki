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