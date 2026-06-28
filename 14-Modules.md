# 1. Introducing Modules

## 1.1 Exploring a Module

## 1.2 Benefits of Modules

# 2. Creating and Running a Modular Program

## 2.1 Creating the Files

## 2.2 Compiling Our First Module

## 2.3 Running Our First Module

## 2.4 Packaging Our First Module

# 3. Updating Our Example for Multiple Modules

## 3.1 Updating the Feeding Module

## 3.2 Creating a Care Module

## 3.3 Creating the Talks Module

## 3.4 Creating the Staff Module

# 4. Diving into the Module Declaration

## 4.1 Exporting a Package

## 4.2 Requiring a Module Transitively

## 4.3 Effects of requires transitive

## 4.4 Duplicate requires Statements

## 4.5 Opening a Package

- exports
- requires
- requires transitive
- opens
- uses
- provides

# 5. Creating a Service

## 5.1 Declaring the Service Provider Interface

## 5.2 Creating a Service Locator

## 5.3 Invoking from a Consumer

## 5.4 Adding a Service Provider

# 6. Discovering Modules

## 6.1 Identifying Built-in Modules

## 6.2 Getting Details with java

### 6.2.1 Describing a Module

### 6.2.2 Listing Available Modules

### 6.2.3 Showing Module Resolution

## 6.3 Describing with jar

## 6.4 Learning About Dependencies with jdeps

## 6.5 Using the --jdk-internals Flag

## 6.6 Using Module Files with jmod

## 6.7 Creating Java Runtime Images with jlink

## 6.8 Creating Self-Contained Java Applications with jpackage

## 6.9 Comands

- java: Describing a Module; Listing Available Modules; Showing Module Resolution
- jar
- jmod
- jdeps
- jlink
- jpackage
- jimage

# 7. Comparing Types of Modules

## 7.1 Named Modules

## 7.2 Automatic Modules

## 7.3 Unnamed Modules

# 8. Migrating an Application

## 8.1 Determining the Order

## 8.2 Exploring a Bottom-Up Migration Strategy

## 8.3 Exploring a Top-Down Migration Strategy

## 8.4 Splitting a Big Project into Modules

## 8.5 Failing to Compile with a Cyclic Dependency




---


|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

---

# 1. Introducing Modules

A real project will consist of hundreds or
thousands of classes grouped into packages. These packages are grouped
into Java archive (JAR) files. A JAR is a zip file with some extra
information, and the extension is .jar.

Some open-source projects even depend on functionality in other open-
source projects. For example, Spring is a commonly used framework, and
JUnit is a commonly used testing library. To use either, you need to make
sure you have compatible versions of all the relevant JARs available at
runtime. This complex chain of dependencies and minimum versions is
often referred to by the community as JAR hell. Hell is an excellent way of
describing the wrong version of a class being loaded or even a
ClassNotFoundException at runtime.

The Java Platform Module System (JPMS) groups code at a higher level. The
main purpose of a module is to provide groups of related packages that
offer developers a particular set of functionality. It’s like a JAR file,
except a developer chooses which packages are accessible outside the
module. Let’s look at what modules are and what problems they are
designed to solve.

The Java Platform Module System includes the following:

    - A format for module JAR files

    - Partitioning of the JDK into modules

    - Additional command-line options for Java tools

## 1.1 Exploring a Module

## 1.2 Benefits of Modules

# 2. Creating and Running a Modular Program

## 2.1 Creating the Files

## 2.2 Compiling Our First Module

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

## 2.3 Running Our First Module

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

## 2.4 Packaging Our First Module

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


# 3. Updating Our Example for Multiple Modules

## 3.1 Updating the Feeding Module

## 3.2 Creating a Care Module

## 3.3 Creating the Talks Module

## 3.4 Creating the Staff Module

# 4. Diving into the Module Declaration

## 4.1 Exporting a Package

## 4.2 Requiring a Module Transitively

## 4.3 Effects of requires transitive

## 4.4 Duplicate requires Statements

## 4.5 Opening a Package

- exports
- requires
- requires transitive
- opens
- uses
- provides

# 5. Creating a Service

## 5.1 Declaring the Service Provider Interface

## 5.2 Creating a Service Locator

## 5.3 Invoking from a Consumer

## 5.4 Adding a Service Provider

# 6. Discovering Modules

## 6.1 Identifying Built-in Modules

## 6.2 Getting Details with java

### 6.2.1 Describing a Module

### 6.2.2 Listing Available Modules

### 6.2.3 Showing Module Resolution

## 6.3 Describing with jar

## 6.4 Learning About Dependencies with jdeps

## 6.5 Using the --jdk-internals Flag

## 6.6 Using Module Files with jmod

## 6.7 Creating Java Runtime Images with jlink

## 6.8 Creating Self-Contained Java Applications with jpackage

## 6.9 Comands

- java: Describing a Module; Listing Available Modules; Showing Module Resolution
- jar
- jmod
- jdeps
- jlink
- jpackage
- jimage

# 7. Comparing Types of Modules

## 7.1 Named Modules

## 7.2 Automatic Modules

## 7.3 Unnamed Modules

# 8. Migrating an Application

## 8.1 Determining the Order

## 8.2 Exploring a Bottom-Up Migration Strategy

## 8.3 Exploring a Top-Down Migration Strategy

## 8.4 Splitting a Big Project into Modules

## 8.5 Failing to Compile with a Cyclic Dependency





