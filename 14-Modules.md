# Introducing Modules

### Exploring a Module

### Benefits of Modules

# Creating and Running a Modular Program

### Creating the Files

### Compiling Our First Module

### Running Our First Module

### Packaging Our First Module

# Multiple Modules

### Updating the Feeding Module

### Creating a Care Module

### Creating the Talks Module

### Creating the Staff Module

# Diving into the Module Declaration

- exports
- requires
- requires transitive
- opens
- uses
- provides

# Creating a Service

### Declaring the Service Provider Interface

### Creating a Service Locator

### Invoking from a Consumer

### Adding a Service Provider

# Discovering Modules

### Identifying Built-in Modules

### Comands

- java: Describing a Module; Listing Available Modules; Showing Module Resolution
- jar
- jmod
- jdeps
- jlink
- jpackage
- jimage

# Comparing Types of Modules

- Named Modules
- Automatic Modules
- Unnamed Modules

# Migrating an Application

|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

# Introducing Modules

### Exploring a Module

### Benefits of Modules

# Creating and Running a Modular Program

### Creating the Files

### Compiling Our First Module

example:

Long form
```bash
javac --module-path mods -d feeding feeding/zoo/animal/feeding/*.java feeding/module-info.java
```
Abbreviation
```bash
javac -p mods -d feeding feeding/zoo/animal/feeding/*.java feeding/*.java

javac -p mods -d feeding feeding/zoo/animal/feeding/*.java feeding/module-info.java

javac -p mods -d feeding feeding/zoo/animal/feeding/Task.java feeding/module-info.java

javac -p mods -d feeding feeding/zoo/animal/feeding/Task.java feeding/*.java

```

|Use for | Abbreviation | Long form |
|--------|--------------|-----------|
| Directory for class files | -d <dir> | n/a |
| Module path | -p <path> |--module-path <path> |

### Running Our First Module

<img width="950" height="220" alt="Captura de tela 2026-06-19 083757" src="https://github.com/user-attachments/assets/91b2ffca-d234-43f3-be30-c3a336392fd3" />

example:

Long form
```bash
java --module-path feeding --module zoo.animal.feeding/zoo.animal.feeding.Task
```
Abbreviation
```java
java -p feeding -m zoo.animal.feeding/zoo.animal.feeding.Task
```
| Use for | Abbreviation | Long form |
|------------|------------|------------|
| Module name | -m <name> | --module <name> |
| Module path | -p <path> | --module-path <path> |

### Packaging Our First Module

Example:

Packaging everything under the feeding directory and storing it in a JAR file named

```bash
jar -cvf mods/zoo.animal.feeding.jar -C feeding/.
```

Now let’s run the program again, but this time using the mods directory instead of the loose classes:

```bash
java -p mods -m zoo.animal.feeding/zoo.animal.feeding.Task
```

-cvf -> create + verbose + file

-C -> changes the directory before adding files.

# Multiple Modules

### Updating the Feeding Module

### Creating a Care Module

### Creating the Talks Module

### Creating the Staff Module

# Diving into the Module Declaration

- exports
- requires
- requires transitive
- opens
- uses
- provides

# Creating a Service

### Declaring the Service Provider Interface

### Creating a Service Locator

### Invoking from a Consumer

### Adding a Service Provider

# Discovering Modules

### Identifying Built-in Modules

### Comands

- java: Describing a Module; Listing Available Modules; Showing Module Resolution
- jar
- jmod
- jdeps
- jlink
- jpackage
- jimage

# Comparing Types of Modules

- Named Modules
- Automatic Modules
- Unnamed Modules

# Migrating an Application





