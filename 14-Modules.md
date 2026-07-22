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

### 6.4.1 Using the --jdk-internals Flag

## 6.5 Using Module Files with jmod

## 6.6 Creating Java Runtime Images with jlink

## 6.7 Creating Self-Contained Java Applications with jpackage

## 6.8 Comands

- **java:** Describing a Module; Listing Available Modules; Showing Module Resolution
- **jar**
- **jmod**
- **jdeps:** generate-module-info, list-deps, generate-open-module, print-module-deps, list-reduced-deps
- **jlink**
- **jpackage**
- **jimage**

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

A service is composed of
an interface, any classes the interface references, and a way of looking up
implementations of the interface. The implementations are not part of the
service.

We will be using a tour application in the services section. It has four
modules shown in Figure. In this example, the zoo.tours.api and
zoo.tours.reservations modules make up the service since they
consist of the interface and lookup functionality.

<img width="731" height="338" alt="Captura de tela 2026-06-28 084857" src="https://github.com/user-attachments/assets/b2577cb6-6099-4cc8-bada-018870d47fc3" />


## 5.1 Declaring the Service Provider Interface

First, the zoo.tours.api module defines a Java object called Souvenir.
It is considered part of the service because it will be referenced by the
interface.

```java
// Souvenir.java
package zoo.tours.api;
public record Souvenir(String description) { 
}
```

Next, the module contains a Java interface type. This interface is called
the service provider interface because it specifies what behavior our service
will have. In this case, it is a simple API with three methods.

```java
// Tour.java
package zoo.tours.api;
public interface Tour {
   String name();
   int length();
   Souvenir getSouvenir();
}
```

All three methods use the implicit public modifier. Since we are working
with modules, we also need to create a module-info.java file so our
module definition exports the package containing the interface.

```java
// module-info.java
module zoo.tours.api {
   exports zoo.tours.api;
}
```

Now that we have both files, we can compile and package this module.


```bash
javac -d serviceProviderInterfaceModule serviceProviderInterfaceModule/zoo/tours/api/*.java
serviceProviderInterfaceModule/module-info.java

jar -cvf mods/zoo.tours.api.jar -C serviceProviderInterfaceModule/ .
```

## 5.2 Creating a Service Locator

To complete our service, we need a service locator. A service locator can
find any classes that implement a service provider interface.

Luckily, Java provides a ServiceLoader class to help with this task.
You pass the service provider interface type to its load() method, and
Java will return any implementation services it can find. The following
class shows it in action:

```java
// TourFinder.java
package zoo.tours.reservations;
import java.util.*;
import zoo.tours.api.*;

public class TourFinder {

   public static Tour findSingleTour() {
      ServiceLoader<Tour> loader = ServiceLoader.load(Tour.class);

      for (Tour tour : loader)
          return tour;

      return null;
   }

   public static List<Tour> findAllTours() {

      List<Tour> tours = new ArrayList<>();
      ServiceLoader<Tour> loader = ServiceLoader.load(Tour.class);

      for (Tour tour : loader)
         tours.add(tour);

      return tours;
    }
}
```

As you can see, we provided two lookup methods. The first is a
convenience method if you are expecting exactly one Tour to be returned.

The other returns a List, which accommodates any number of service
providers. At runtime, there may be many service providers (or none) that
are found by the service locator.

Our module definition exports the package with the lookup class
TourFinder. It requires the service provider interface package. It also
has the uses directive since it will be looking up a service.

```java
// module-info.java
module zoo.tours.reservations {
   exports zoo.tours.reservations;
   requires zoo.tours.api;
   uses zoo.tours.api.Tour;
}
```

Remember that both requires and uses are needed, one for compilation
and one for lookup. Finally, we compile and package the module.

```java
javac -p mods -d serviceLocatorModul serviceLocatorModule/zoo/tours/reservations/*.java
serviceLocatorModule/module-info.java

jar -cvf mods/zoo.tours.reservations.jar -C serviceLocatorModule/ .
```

Now that we have the interface and lookup logic, we have completed
our service.

## 5.3 Invoking from a Consumer

Next up is to call the service locator by a consumer. A consumer (or client)
refers to a module that obtains and uses a service. Once the consumer has
acquired a service via the service locator, it is able to invoke the methods
provided by the service provider interface.

```java
// Tourist.java
package zoo.visitor;

import java.util.*;
import zoo.tours.api.*;
import zoo.tours.reservations.*;

public class Tourist {
   public static void main(String[] args) {
      Tour tour = TourFinder.findSingleTour();
      System.out.println("Single tour: " + tour);
      List<Tour> tours = TourFinder.findAllTours();
      System.out.println("# tours: " + tours.size());
   }
}
```

Our module definition doesn’t need to know anything about the
implementations since the zoo.tours.reservations module is
handling the lookup.

```java
// module-info.java
module zoo.visitor {
  requires zoo.tours.api;
  requires zoo.tours.reservations;
}
```

This time, we get to run a program after compiling and packaging.

```bash
javac -p mods -d consumerModule consumerModule/zoo/visitor/*.java consumerModule/
module-info.java

jar -cvf mods/zoo.visitor.jar -C consumerModule/ .

java -p mods -m zoo.visitor/zoo.visitor.Tourist

```

The program outputs the following:

```java
Single tour: null
# tours: 0
```

Well, that makes sense. We haven’t written a class that implements the
interface yet.

## 5.4 Adding a Service Provider

A service provider is the implementation of a service provider interface. As
we said earlier, at runtime it is possible to have multiple implementation
classes or modules. We will stick to one here for simplicity.

Our service provider is the zoo.tours.agency package because we’ve
outsourced the running of tours to a third party.

```java
// TourImpl.java
package zoo.tours.agency;
import zoo.tours.api.*;

public class TourImpl implements Tour {
   public String name() {
      return "Behind the Scenes";
   }
   public int length() {
      return 120;
   }
   public Souvenir getSouvenir() {
      return new Souvenir("stuffed animal");
   }
}
```

Again, we need a module-info.java file to create a module.

```java
// module-info.java
module zoo.tours.agency {
   requires zoo.tours.api;
   provides zoo.tours.api.Tour with zoo.tours.agency.TourImpl;
}
```

The module declaration requires the module containing the interface as a
dependency. We don’t export the package that implements the interface
since we don’t want callers referring to it directly. Instead, we use the
provides directive. This allows us to specify that we provide an
implementation of the interface with a specific implementation class. The
syntax looks like this:

```text
provides interfaceName with className;
```

# 6. Discovering Modules

## 6.1 Identifying Built-in Modules

**Common modules**
| Module name | What it contains | Coverage in book |
|-------------|------------------|------------------|
| java.base | Collections, math, IO, NIO.2,<br>concurrency, etc. | Most of this book |
| java.desktop | Abstract Windows Toolkit (AWT)<br>and Swing | Not on exam beyond<br>module name |
| java.logging | Logging | Not on exam beyond<br>module name |
| java.sql | JDBC | Not on exam beyond<br>module name |
| java.xml | Extensible Markup Language<br>(XML) | Not on exam beyond<br>module name |

**Java modules prefixed with java**
| Module name |
|-------------|
| java.base |
| java.naming |
| java.smartcardio |
| java.compiler |
| java.net.http |
| java.sql |
| java.datatransfer |
| java.prefs |
| java.sql.rowset |
| java.desktop |
| java.rmi |

**Java modules prefixed with jdk**
| Module name | Module name | Module name |
|-------------|-------------|-------------|
| jdk.accessibility | jdk.jcmd | jdk.management.agent |
| jdk.attach | jdk.jconsole | jdk.management.jfr |
| jdk.charsets | jdk.jdeps | jdk.naming.dns |
| jdk.compiler | jdk.jdi | jdk.naming.rmi |
| jdk.crypto.cryptoki | jdk.jdwp.agent | jdk.net |
| jdk.crypto.ec | jdk.jfr | jdk.nio.mapmode |
| jdk.dynalink | jdk.jlink | jdk.sctp |
| jdk.editpad | jdk.jpackage | jdk.security.auth |
| jdk.hotspot.agent | jdk.jshell | jdk.security.jgss |
| jdk.httpserver | jdk.jsobject | jdk.xml.dom |
| jdk.incubator.vector | jdk.jstatd | jdk.zipfs |
| jdk.jartool | jdk.localedata | jdk.javadoc |
| jdk.management | | |

## 6.2 Getting Details with java

The java command has three module-related options. One describes a
module, another lists the available modules, and the third shows the
module resolution logic.

### 6.2.1 Describing a Module

Suppose you are given the zoo.animal.feeding module JAR file and
want to know about its module structure. You could “unjar” it and open
the module-info.java file. This would show you that the module
exports one package and doesn’t explicitly require any modules.

```java
module zoo.animal.feeding {
   exports zoo.animal.feeding;
}
```

However, there is an easier way. The java command has an option to
describe a module. The following two commands are equivalent:

```bash
java -p mods -d zoo.animal.feeding

java -p mods --describe-module zoo.animal.feeding
```

Each prints information about the module. For example, it might print
this:

```bash
zoo.animal.feeding file:///absolutePath/mods/
zoo.animal.feeding.jar
exports zoo.animal.feeding
requires java.base mandated
```

### 6.2.2 Listing Available Modules

In addition to describing modules, you can use the java command to list
the modules that are available. The simplest form lists the modules that
are part of the JDK.

```java
java --list-modules
```

When we ran it, the output went on for about 70 lines and starts with this:

```bash
java.base@21
java.compiler@21
java.datatransfer@21
```

More interestingly, you can use this command with custom code. Let’s try
again with the directory containing our zoo modules.

```java
java -p mods --list-modules
```

How many extra lines do you expect to be in the output this time? There
are eight more; the ones we’ve created in this chapter. Two of the custom
lines look like this:

```bash
zoo.animal.care file:///absolutePath/mods/
zoo.animal.care.jar
zoo.animal.feeding file:///absolutePath/mods/
zoo.animal.feeding.jar
```

### 6.2.3 Showing Module Resolution

If listing the modules doesn’t give you enough output, you can also use
the --show-module-resolution option. You can think of it as a way of
debugging modules. It spits out a lot of output when the program starts
up. Then it runs the program.

```java
java --show-module-resolution -p feeding -m zoo.animal.feeding/zoo.animal.feeding.Task
```

Luckily, you don’t need to understand this output. That said, having seen
it will make it easier to remember. Here’s a snippet of the output:

```bash
root zoo.animal.feeding file:///absolutePath/feeding/
java.base binds java.desktop jrt:/java.desktop
…java.base binds jdk.jartool jrt:/jdk.jartool
jdk.security.auth requires java.naming jrt:/java.naming
jdk.security.auth requires java.security.jgss jrt:/
…java.security.jgss
All fed!
```

## 6.3 Describing with jar

Like the java command, the jar command can describe a module. These commands are equivalent:

```java

jar -f mods/zoo.animal.feeding.jar -d
jar --file mods/zoo.animal.feeding.jar --describe-module

```

The output is slightly different from when we used the java command to
describe the module. With jar, it outputs the following:

```bash

zoo.animal.feeding jar:file:///absolutePath/mods/zoo.animal.feeding.jar
/!module-info.class
exports zoo.animal.feeding
requires java.base mandated

```

## 6.4 Learning About Dependencies with jdeps

The jdeps command gives you information about dependencies within a
module. Unlike describing a module, it looks at the code in addition to the
module declaration. This tells you what dependencies are actually used
rather than simply declared. Luckily, you are not expected to memorize
all the options for the exam.

You are expected to understand how to use jdeps with projects that have
not yet been modularized to assist in identifying dependencies and
problems. First, we will create a JAR file from this class. If you are
following along, feel free to copy the class from the online examples
referenced at the beginning of the chapter rather than typing it in.

```java
// Animatronic.java

package zoo.dinos;

import java.time.*;
import java.util.*;
import sun.misc.Unsafe;

public class Animatronic {

   private List<String> names;
   private LocalDate visitDate;

   public Animatronic(List<String> names, LocalDate visitDate) {
      this.names = names;
      this.visitDate = visitDate;
   }

   public void unsafeMethod() {
      Unsafe unsafe = Unsafe.getUnsafe();
   }
}
```

This example is silly. It uses a number of unrelated classes. The Bronx
Zoo really did have electronic moving dinosaurs for a while, so at least
the idea of having dinosaurs in a zoo isn’t beyond the realm of possibility.

Now we can compile this file. You might have noticed that there is no
module-info.java file. That is because we aren’t creating a module.
We are looking into what dependencies we will need when we do
modularize this JAR.

```bash
javac zoo/dinos/*.java
```

Compiling works, but it gives you some warnings about Unsafe being an
internal API. Don’t worry about those for now—we discuss that shortly.
(Maybe the dinosaurs went extinct because they did something unsafe.)
Next, we create a JAR file.

```bash
jar -cvf zoo.dino.jar .
```

We can run the jdeps command against this JAR to learn about its
dependencies. First, let’s run the command without any options. On the
first two lines, the command prints the modules that we would need to add
with a requires directive to migrate to the module system. It also prints
a table showing what packages are used and what modules they
correspond to.

```bash
jdeps zoo.dino.jar
zoo.dino.jar -> java.base
zoo.dino.jar -> jdk.unsupported
 zoo.dinos -> java.lang java.base
 zoo.dinos -> java.time java.base
 zoo.dinos -> java.util java.base
 zoo.dinos -> sun.misc JDK internal API (jdk.unsupported)
```

Note that java.base is always included. It also says which modules
contain packages used by the JAR. If we run in summary mode, we only
see just the first part where jdeps lists the modules. There are two
formats for the summary flag:

```bash

jdeps -s zoo.dino.jar
jdeps -summary zoo.dino.jar

zoo.dino.jar -> java.base
zoo.dino.jar -> jdk.unsupported

```

For a real project, the dependency list could include dozens or even
hundreds of packages. It’s useful to see the summary of just the modules.
This approach also makes it easier to see whether jdk.unsupported is
in the list.

There is also a --module-path option that you can use if you want to
look for modules outside the JDK. Unlike other commands, there is no
short form for this option on jdeps.

### 6.4.1 Using the --jdk-internals Flag

The jdeps command has an option to provide details about these
unsupported APIs. The output looks something like this:

```bash
jdeps --jdk-internals zoo.dino.jar

zoo.dino.jar -> jdk.unsupported
zoo.dinos.Animatronic -> sun.misc.Unsafe
JDK internal API (jdk.unsupported)

Warning: <omitted warning>

JDK Internal API    Suggested Replacement
________________    _____________________
sun.misc.Unsafe    See http://openjdk.java.net/
jeps/260
```

The --jdk-internals option lists any classes you are using that call an
internal API along with which API. At the end, it provides a table
suggesting what you should do about it. If you wrote the code calling the
internal API, this message is useful. If not, the message would be useful
to the team that did write the code. You, on the other hand, might need to
update or replace that JAR file entirely with one that fixes the issue. Note
that -jdkinternals is equivalent to --jdk-internals.

## 6.5 Using Module Files with jmod

The next command you need to know for the exam is jmod. You might
think a JMOD file is a Java module file. Not quite. Oracle recommends
using JAR files for most modules. JMOD files are recommended only
when you have native libraries or something that can’t go inside a JAR
file. This is unlikely to affect you in the real world.

The most important thing to remember is that jmod is only for working
with the JMOD files. Conveniently, you don’t have to memorize the
syntax for jmod. Table 12.9 lists the common modes.

**Modes using jmod**
| Operation | Description |
|-----------|-------------|
| create | Creates JMOD file. |
| extract | Extracts all files from JMOD. Works like unzipping. |
| describe | Prints module details such as requires. |
| list | Lists all files in JMOD file. |
| hash | Prints or records hashes. |

## 6.6 Creating Java Runtime Images with jlink

One of the benefits of modules is being able to supply just the parts of
Java you need. Our zoo example from the beginning of the chapter
doesn’t have many dependencies. If the user already doesn’t have Java or
is on a device without much memory, downloading a JDK that is more
than 150 MB is a big ask. Let’s see how big the package actually needs to
be! This command creates our smaller distribution, referred to as a runtime
image:

```bash
jlink --module-path mods --add-modules zoo.animal.talks --output zooApp
```

First we specify where to find the custom modules with -p or --module-
path. Then we specify our module names with --add-modules. This
will include the dependencies it requires as long as they can be found.
Finally, we specify the folder name of our smaller JDK with --output.

Our runtime image is stored in the output directory, which contains the
bin, conf, include, legal, lib, and man directories along with a
release file. These should look familiar as you find them in the full JDK as
well.

When we run this command and zip up the zooApp directory, the file is
only 15 MB. This is an order of magnitude smaller than the full JDK.
Where did this space savings come from? There are many modules in the
JDK we don’t need. Additionally, development tools like javac don’t
need to be in a runtime image.

There are a lot more items to customize this process that you don’t need
to know for the exam. For example, you can skip generating the help
documentation and save even more space.

## 6.7 Creating Self-Contained Java Applications with jpackage

Unlike jlink which can only create a runtime image, the jpackage
command can create an application image. An application image is a single
executable file capable of running your application on a specific platform.
For example, you get an .exe file for Windows or a .dmg file for Mac.

Both jlink and jpackage provide the parts of Java you need in order to
run. And for both, you do not need a JDK to already be installed on the
system you want to run the application on.

Besides output formats, a big difference between jlink and jpackage is
that jpackage can package both modular and non-modular applications
while jlink is limited to modular applications.

A command to create a modular application for the
zoo.animal.feeding module from this chapter is:

```bash
jpackage --name feedingTask --module-path mods --module zoo.animal.feeding/zoo.animal.feeding.Task
```

On Mac, this creates the file feedingTask-1.0.dmg. Let’s take a look at
the options. First --name or -n gives the name of the application in the
created filename. You can pass --app-version if you want a version
other than 1.0, the default. The --module-path (or -p) and --module
(or -m) parameters should look familiar from running a modular
application. You can even call --add-modules like in jlink to add extra
modules that aren’t in your module-info file.

You don’t have to know this for the exam, but you can even run jlink to
create a runtime image and use that as input to create an application image
with jpackage!

# 7. Comparing Types of Modules

## 7.1 Named Modules

A named module is one containing a module-info.java file. To review,
this file appears in the root of the JAR alongside one or more packages.
Unless otherwise specified, a module is a named module. Named modules
appear on the module path rather than the classpath. Later, you learn what
happens if a JAR containing a module-info.java file is on the
classpath. For now, just know it is not considered a named module
because it is not on the module path.

## 7.2 Automatic Modules

An automatic module appears on the module path but does not contain a
module-info.java file. It is simply a regular JAR file that is placed on
the module path and gets treated as a module.

Since that’s a number of rules, let’s review the algorithm in a list for
determining the name of an automatic module:

- If the MANIFEST.MF specifies an Automatic-Module-Name, use that. Otherwise, proceed with the remaining rules.

- Remove the file extension from the JAR name.

- Remove any version information from the end of the name. A version is digits and dots with possible extra information at the end:
for example, -1.0.0 or -1.0-RC.

- Replace any remaining characters other than letters and numbers with dots.

- Replace any sequences of dots with a single dot.

- Remove the dot if it is the first or last character of the result.

## 7.3 Unnamed Modules

An unnamed module appears on the classpath. Like an automatic module, it
is a regular JAR. Unlike an automatic module, it is on the classpath rather
than the module path. This means an unnamed module is treated like old
code and a second-class citizen to modules.

An unnamed module does not usually contain a module-info.java file.
If it happens to contain one, that file will be ignored since it is on the
classpath.

Unnamed modules do not export any packages to named modules. The
unnamed module can read from any JARs on the classpath or module
path. You can think of an unnamed module as code that works the way
Java worked before modules. Yes, we know it is confusing for something
that isn’t really a module to have the word module in its name.

# 8. Migrating an Application

Many applications were not designed to use the Java Platform Module
System because they were written before it was created or chose not to
use it. Ideally, they were at least designed with projects instead of as a big
ball of mud. This section gives you an overview of strategies for
migrating an existing application to use modules. We cover ordering
modules, bottom-up migration, top-down migration, and how to split up
an existing project.

## 8.1 Determining the Order

Before we can migrate our application to use modules, we need to know
how the packages and libraries in the existing application are structured.
Suppose we have a simple application with three JAR files, as shown in
Figure. The dependencies between projects form a graph. Both of
the representations in Figure are equivalent. The arrows show the
dependencies by pointing from the project that will require the
dependency to the one that makes it available. In the language of
modules, the arrow will go from requires to exports.

<img width="718" height="366" alt="Captura de tela 2026-06-28 101414" src="https://github.com/user-attachments/assets/86749b4a-0cac-4970-8389-6b746cb7a0fa" />

The right side of the diagram makes it easier to identify the top and
bottom that top-down and bottom-up migration refer to. Projects that do
not have any dependencies are at the bottom. Projects that do have
dependencies are at the top.

In this example, there is only one order from top to bottom that honors all
the dependencies. Figure 12.15 shows that the order is not always unique.
Since two of the projects do not have an arrow between them, either order
is allowed when deciding migration order.

## 8.2 Exploring a Bottom-Up Migration Strategy

The easiest approach to migration is a bottom-up migration. This
approach works best when you have the power to convert any JAR files
that aren’t already modules. For a bottom-up migration, you follow these
steps:

1. Pick the lowest-level project that has not yet been migrated.
(Remember the way we ordered them by dependencies in the
previous section?)

2. Add a module-info.java file to that project. Be sure to add any
exports to expose any package used by higher-level JAR files.
Also, add a requires directive for any modules this module
depends on.

3. Move this newly migrated named module from the classpath to the
module path.

4. Ensure that any projects that have not yet been migrated stay as
unnamed modules on the classpath.

5. Repeat with the next-lowest-level project until you are done.

<img width="723" height="270" alt="Captura de tela 2026-06-28 101541" src="https://github.com/user-attachments/assets/9e26140c-b025-4e37-96e0-81f3b6d8c489" />

You can see this procedure applied to migrate three projects in Figure. Notice that each project is converted to a module in turn.
With a bottom-up migration, you are getting the lower-level projects in
good shape. This makes it easier to migrate the top-level projects at the
end. It also encourages care in what is exposed.

During migration, you have a mix of named modules and unnamed
modules. The named modules are the lower-level ones that have been
migrated. They are on the module path and not allowed to access any
unnamed modules.

The unnamed modules are on the classpath. They can access JAR files on
both the classpath and the module path.

## 8.3 Exploring a Top-Down Migration Strategy

A top-down migration strategy is most useful when you don’t have
control of every JAR file used by your application. For example, suppose
another team owns one project. They are just too busy to migrate. You
wouldn’t want this situation to hold up your entire migration.

For a top-down migration, you follow these steps:

1. Place all projects on the module path.

2. Pick the highest-level project that has not yet been migrated.

3. Add a module-info.java file to that project to convert the
automatic module into a named module. Again, remember to add any
exports or requires directives. You can use the automatic module
name of other modules when writing the requires directive since
most of the projects on the module path do not have names yet.

4. Repeat with the next-highest-level project until you are done.

<img width="725" height="506" alt="Captura de tela 2026-06-28 101732" src="https://github.com/user-attachments/assets/43255a30-9875-4ce4-bb2a-15c96df63256" />

You can see this procedure applied in order to migrate three projects in
Figure. Notice that each project is converted to a module in turn.
With a top-down migration, you are conceding that all of the lower-level
dependencies are not ready but that you want to make the application
itself a module.

During migration, you have a mix of named modules and automatic
modules. The named modules are the higher-level ones that have been
migrated. They are on the module path and have access to the automatic
modules. The automatic modules are also on the module path.

Table reviews what you need to know about the two main migration
strategies. Make sure you know it well.

<img width="721" height="516" alt="Captura de tela 2026-06-28 101839" src="https://github.com/user-attachments/assets/11744fd5-74b1-4acc-b7f6-d139c7b5bdea" />

**Comparing migration strategies**
| Category | Bottom-Up | Top-Down |
|----------|-----------|----------|
| Project that depends on all others | Unnamed module on classpath | Named module on module path |
| Project that has no dependencies | Named module on module path | Automatic module on module path |


## 8.4 Splitting a Big Project into Modules

For the exam, you need to understand the basic process of splitting a big
project into modules. You won’t be given a big project, of course. After
all, there is only so much space to ask a question. Luckily, the process is
the same for a small project.

Suppose you start with an application that has a number of packages. The
first step is to break them into logical groupings and draw the
dependencies between them. Figure shows an imaginary system’s
decomposition. Notice that there are seven packages on both the left and
right sides. There are fewer modules because some packages share a
module.

There’s a problem with this decomposition. Do you see it? The Java
Platform Module System does not allow for cyclic dependencies. A cyclic
dependency, or circular dependency, is when two things directly or
indirectly depend on each other. If the zoo.tickets.delivery module
requires the zoo.tickets.discount module, zoo.tickets.discount
is not allowed to require the zoo.tickets.delivery module.

<img width="738" height="310" alt="Captura de tela 2026-06-28 102018" src="https://github.com/user-attachments/assets/ac63b92e-1c92-46c4-ba15-04e000c8d365" />

Now that we know that the decomposition in Figure 12.18 won’t work,
what can we do about it? A common technique is to introduce another
module. That module contains the code that the other two modules share.
Figure shows the new modules without any cyclic dependencies.
Notice the new module zoo.tickets.etech. We created new packages
to put in that module. This allows the developers to put the common code
in there and break the dependency. No more cyclic dependencies!

<img width="942" height="447" alt="Captura de tela 2026-06-28 102104" src="https://github.com/user-attachments/assets/dbcafdc1-be84-4ca0-9b7d-87cbd71a7bd4" />

## 8.5 Failing to Compile with a Cyclic Dependency

It is extremely important to understand that Java will not allow you to
compile modules that have circular dependencies. In this section, we look
at an example leading to that compiler error.

Consider the zoo.butterfly module described here:

```java
// Butterfly.java
package zoo.butterfly;
public class Butterfly {
   private Caterpillar caterpillar;
} 
```
```java
// module-info.java
module zoo.butterfly {
   exports zoo.butterfly;
   requires zoo.caterpillar;
}
```

We can’t compile this yet as we need to build zoo.caterpillar first.
After all, our butterfly requires it. Now we look at zoo.caterpillar:

```java
// Caterpillar.java
package zoo.caterpillar;

public class Caterpillar {
   Butterfly emergeCocoon() {
      // logic omitted
   }
}
```

```java
// module-info.java
module zoo.caterpillar {
   exports zoo.caterpillar;
   requires zoo.butterfly;
}
```

We can’t compile this yet as we need to build zoo.butterfly first. Uh-
oh! Now we have a stalemate. Neither module can be compiled. This is
our circular dependency problem at work.

This is one of the advantages of the module system. It prevents you from
writing code that has a cyclic dependency. Such code won’t even
compile!

You might be wondering what happens if three modules are involved.
Suppose module ballA requires module ballB and ballB requires
module ballC. Can module ballC require module ballA? No. This
would create a cyclic dependency. Don’t believe us? Try drawing it. You
can follow your pencil around the circle from ballA to ballB to ballC
to ballA to…well, you get the idea. There are just too many balls in the
air!
