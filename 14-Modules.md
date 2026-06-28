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

A module is a group of one or more packages plus a special file called
module-info.java. The contents of this file are the module declaration.

A module is a group of one or more packages plus a special file called
module-info.java. The contents of this file are the module declaration.

<img width="730" height="403" alt="Captura de tela 2026-06-28 073601" src="https://github.com/user-attachments/assets/102ee94a-ea1a-4cc7-ac5e-b57480187271" />

## 1.2 Benefits of Modules

Modules look like another layer of things you need to know in order to
program. While using modules is optional, it is important to understand
the problems they are designed to solve.

Better access control: In addition to the levels of access control
covered in Chapter 5, “Methods,” you can have packages that are
only accessible to other packages in the module.

- Clearer dependency management: Since modules specify what they
rely on, Java can complain about a missing JAR when starting up the
program rather than when it is first accessed at runtime.

- Custom Java builds: You can create a Java runtime that has only the
parts of the JDK that your program needs rather than the full one at
over 150 MB.

- Improved security: Since you can omit parts of the JDK from your
custom build, you don’t have to worry about vulnerabilities
discovered in a part you don’t use.

- Improved performance: Another benefit of a smaller Java package is
improved startup time and a lower memory requirement.

- Unique package enforcement: Since modules specify exposed
packages, Java can ensure that each package comes from only one
module and avoid confusion about what is being run.

# 2. Creating and Running a Modular Program

We chose this one to start with because all the other modules
depend on it. Figure 12.3 shows the design of this module. In addition to
the module-info.java file, it has one package with one class inside.
In the next sections, we create, compile, run, and package the
zoo.animal.feeding module.

<img width="726" height="281" alt="Captura de tela 2026-06-28 074302" src="https://github.com/user-attachments/assets/2ae1d442-6a90-4b19-a082-ee0f88790580" />

## 2.1 Creating the Files

First we have a really simple class that prints one line in a main()
method. We know, that’s not much of an implementation. All those
programmers we hired can fill it in with business logic. In this book, we
focus on what you need to know for the exam. So, let’s create a simple
class.

```java
package zoo.animal.feeding;

public class Task {
   public static void main(String… args) {
      System.out.println("All fed!");
   }
}
```

Next comes the module-info.java file. This is the simplest possible
one:

```java
module zoo.animal.feeding {
}
```

There are a few key differences between a module declaration and a
regular Java class declaration:

- The module-info.java file must be in the root directory of your module. Regular Java classes should be in packages.

- The module declaration must use the keyword module instead of class, interface, or enum.

- The module name follows the naming rules for package names. It often includes periods (.) in its name. Regular class and package names are not allowed to have dashes (-). Module names follow the same rule.

That’s a lot of rules for the simplest possible file. There will be many
more rules when we flesh out this file later in the chapter.

<img width="602" height="701" alt="Captura de tela 2026-06-28 074726" src="https://github.com/user-attachments/assets/11fe0f69-39c7-463f-864b-e94296d41d37" />

In particular, feeding is the module directory, and the module-
info.java file is directly under it. Just as with a regular JAR file, we
also have the zoo.animal.feeding package with one subfolder per
portion of the name. The Task class is in the appropriate subfolder for its
package.

Also, note that we created a directory called mods at the same level as the
module. We use it to store the module artifacts a little later in the chapter.
This directory can be named anything, but mods is a common name. If
you are following along with the online code example, note that the mods
directory is not included, because it is empty.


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

As you can see in Figure, all three
of the other modules in our system depend on the zoo.animal.feeding
module.

<img width="718" height="407" alt="Captura de tela 2026-06-28 075203" src="https://github.com/user-attachments/assets/67f08fe4-3f72-4cfd-87ff-39fbdbb14d4d" />

## 3.1 Updating the Feeding Module

The exports directive is used to indicate that a module intends for those
packages to be used by Java code outside the module.

```java
module zoo.animal.feeding {
   exports zoo.animal.feeding;
}
```

Recompiling and repackaging the module will update the module-
info.class inside our zoo.animal.feeding.jar file. These are the
same javac and jar commands you ran previously:

```bash
javac -p mods -d feeding feeding/zoo/animal/feeding/*.java feeding/module-info.java
```

```bash
jar -cvf mods/zoo.animal.feeding.jar -C feeding/ .
```

## 3.2 Creating a Care Module

Next, let’s create the zoo.animal.care module. This time, we are going
to have two packages. The zoo.animal.care.medical package will
have the classes and methods that are intended for use by other modules.
The zoo.animal.care.details package is only going to be used by
this module. It will not be exported from the module. Think of it as
healthcare privacy for the animals.

Figure shows the contents of this module. Remember that all
modules must have a module-info.java file.

<img width="715" height="421" alt="Captura de tela 2026-06-28 075558" src="https://github.com/user-attachments/assets/b2804994-8f87-40c2-a61b-0cb2ea79c06a" />

The module contains two basic packages and classes in addition to the
module-info.java file:

```java
// HippoBirthday.java
package zoo.animal.care.details;
import zoo.animal.feeding.*;

public class HippoBirthday {
   private Task task;
} 
```

```java
// Diet.java
package zoo.animal.care.medical;
public class Diet { 
}
```

This time the module-info.java file specifies three things:

```java

1: module zoo.animal.care {
2:    exports zoo.animal.care.medical;
3:    requires zoo.animal.feeding;
4: }

```

Line 1 specifies the name of the module. Line 2 lists the package we are
exporting so it can be used by other modules. So far, this is similar to the
zoo.animal.feeding module.

On line 3, we see a new directive. The requires statement specifies that
a module is needed. The zoo.animal.care module depends on the
zoo.animal.feeding module.

Next, we need to figure out the directory structure. We will create two
packages. The first is zoo.animal.care.details and contains one
class named HippoBirthday. The second is
zoo.animal.care.medical, which contains one class named Diet. Try
to draw the directory structure on paper or create it on your computer. If
you are trying to run these examples without using the online code, just
create classes without variables or methods for everything except the
module-info.java files.

You might have noticed that the packages begin with the same prefix as
the module name. This is intentional. You can think of it as if the module
name “claims” the matching package and all subpackages.
To review, we now compile and package the module:

```java
javac -p mods -d care care/zoo/animal/care/details/*.java
care/zoo/animal/care/medical/*.java care/module-info.java
```

We compile both packages and the module-info.java file. In the real
world, you’ll use a build tool rather than doing this by hand. For the
exam, you just list all the packages and/or files you want to compile.

Now that we have compiled code, it’s time to create the module JAR:

```java
jar -cvf mods/zoo.animal.care.jar -C care/ .
```

## 3.3 Creating the Talks Module

So far, we’ve used only one exports and requires statement in a
module. Now you’ll learn how to handle exporting multiple packages or
requiring multiple modules. In Figure, observe that the
zoo.animal.talks module depends on two modules:

zoo.animal.feeding and zoo.animal.care. This means that there
must be two requires statements in the module-info.java file.

<img width="737" height="412" alt="Captura de tela 2026-06-28 081615" src="https://github.com/user-attachments/assets/9c376e66-62db-418a-b089-3f1570882247" />

Figure shows the contents of this module. We are going to export all
three packages in this module.

<img width="711" height="425" alt="Captura de tela 2026-06-28 081656" src="https://github.com/user-attachments/assets/65ef1191-a80b-44c8-b218-c810b312c30a" />


First let’s look at the module-info.java file for zoo.animal.talks:

```java
1: module zoo.animal.talks {
2:    exports zoo.animal.talks.content;
3:    exports zoo.animal.talks.media;
4:    exports zoo.animal.talks.schedule;
5:
6:    requires zoo.animal.feeding;
7:    requires zoo.animal.care;
8: }
```

If you are still following along on your computer, create these classes in
the packages. The following are the commands to compile and build the
module:

```bash
javac -p mods -d talks talks/zoo/animal/talks/content/*.java talks/zoo/
animal/talks/media/*.java

talks/zoo/animal/talks/schedule/*.java talks/module-info.java

jar -cvf mods/zoo.animal.talks.jar -C talks/ .
```

## 3.4 Creating the Staff Module

Our final module is zoo.staff. Figure shows that there is only one
package inside. We will not be exposing this package outside the module.

<img width="708" height="262" alt="Captura de tela 2026-06-28 081921" src="https://github.com/user-attachments/assets/d53d70e8-6757-49f3-8f57-36fa0377b230" />

Based on Figure, do you know what should go in the module-
info.java?

There are three arrows in Figure 12.11 pointing from zoo.staff to other
modules. These represent the three modules that are required. Since no
packages are to be exposed from zoo.staff, there are no exports
statements. This gives us the following:

```java
module zoo.staff {
   requires zoo.animal.feeding;
   requires zoo.animal.care;
   requires zoo.animal.talks;
} 
```

<img width="542" height="300" alt="Captura de tela 2026-06-28 082221" src="https://github.com/user-attachments/assets/fe8fefe2-7f93-4076-aeb3-b76cbbad0d73" />

In this module, we have a single class in the Jobs.java file:

```java
package zoo.staff;
public class Jobs { }
```

For those of you following along on your computer, create a class in the
package. The following are the commands to compile and build the
module:

```bash
javac -p mods -d staff staff/zoo/staff/*.java staff/module-info.java

jar -cvf mods/zoo.staff.jar -C staff/.
```

# 4. Diving into the Module Declaration

## 4.1 Exporting a Package

We’ve already seen how exports packageName exports a package to
other modules. It’s also possible to export a package to a specific module.

```java
module zoo.animal.talks {
   exports zoo.animal.talks.content to zoo.staff;
   exports zoo.animal.talks.media;
   exports zoo.animal.talks.schedule;

   requires zoo.animal.feeding;
   requires zoo.animal.care;
}
```

From the zoo.staff module, nothing has changed. However, no other
modules would be allowed to access that package.

You might have noticed that none of our other modules requires
zoo.animal.talks in the first place. However, we don’t know what
other modules will exist in the future. It is important to consider future
use when designing modules. Since we want only the one module to have
access, we only allow access for that module.

The exports directive essentially gives us more levels of access control.

Table lists the full access control options.

**Access control with modules**
| Level     | Within module code              | Outside module                         |
|-----------|---------------------------------|----------------------------------------|
| private   | Available only within class     | No access                              |
| Package   | Available only within package   | No access                              |
| protected | Available only within package<br>or to subclasses | Accessible to subclasses only if<br>package is exported |
| public    | Available to all classes        | Accessible only if package is<br>exported |

## 4.2 Requiring a Module Transitively

As you saw earlier in this chapter, requires moduleName specifies that
the current module depends on moduleName. There’s also a requires
transitive moduleName, which means that any module that requires
this module will also depend on moduleName.

<img width="710" height="393" alt="Captura de tela 2026-06-28 083634" src="https://github.com/user-attachments/assets/846f95c9-2a00-4854-af2a-328b1e30b739" />

Given our new module declarations, and using Figure 12.12, what is the
effect of applying the transitive modifier to the requires statement in
our zoo.animal.care module? Applying the transitive modifier has
the following effects:

- Module zoo.animal.talks can optionally declare that it requires the zoo.animal.feeding module, but it is not required.

- Module zoo.animal.care cannot be compiled or executed without access to the zoo.animal.feeding module.

- Module zoo.animal.talks cannot be compiled or executed without access to the zoo.animal.care module.

### 4.2.1 Duplicate requires Statements

One place the exam might try to trick you is mixing requires and
requires transitive. Can you think of a reason this code doesn’t
compile?

```java
module bad.module {
   requires zoo.animal.talks;
   requires transitive zoo.animal.talks;
}
```
Java doesn’t allow you to repeat the same module in a requires clause.
It is redundant and most likely an error in coding. Keep in mind that
requires transitive is like requires plus some extra behavior.

## 4.5 Opening a Package

Java allows callers to inspect and call code at runtime with a technique
called reflection. This is a powerful approach that allows calling code that
might not be available at compile time. It can even be used to subvert
access control! Don’t worry—you don’t need to know how to write code
using reflection for the exam.

The opens directive is used to enable reflection of a package within a
module. You only need to be aware that the opens directive exists rather
than understanding it in detail for the exam.

Since reflection can be dangerous, the module system requires developers
to explicitly allow reflection in the module declaration if they want calling
modules to be allowed to use it. The following shows how to enable
reflection for two packages in the zoo.animal.talks module:

```java
module zoo.animal.talks {
   opens zoo.animal.talks.schedule;
   opens zoo.animal.talks.media to zoo.staff;
}
```

The first example allows any module using this one to use reflection. The
second example gives that privilege only to the zoo.staff module.
There are two more directives you need to know for the exam—
provides and uses—which are covered in the following section.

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





