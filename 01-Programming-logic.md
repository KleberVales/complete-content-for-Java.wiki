# Pseudocode


# Classes

### - Variables
### - Constructor
### - Main method
### - methods
### - Initialization block
### - Static Block
### - Syncronized Block


# Abstract classes

### - Introducing Abstract Classes
### - Declaring Abstract Methods
### - Creating a Concrete Class
### - Creating Constructors in Abstract Classes
### - Spotting Invalid Declarations
### - abstract and final Modifiers
### - abstract and private Modifiers


# Anonymous classes

### - Defining an Anonymous Class


# Interface

### - Declaring and Using an Interface
### - Extending an Interface
### - Inheriting an Interface
### - Mixing Class and Interface Keywords
### - Inheriting Duplicate Abstract Methods
### - Inserting Implicit Modifiers
### - Conflicting Modifiers
### - Differences between Interfaces and Abstract Classes
### - Declaring Concrete Interface Methods
### - Inheriting Duplicate default Methods
### - Calling a default Method
### - Declaring static Interface Methods
### - Reusing Code with private Interface Methods


# Enum

### - Creating Simple Enums
### - Calling Common Enum Methods
### - Using Enums in switch Statements
### - Working with Complex Enums
### - Creating Enum Variables
### - Declaring Enum Constructors
### - Writing Enum Methods


# Records

### - Understanding Encapsulation
### - Applying Records
### - Declaring Constructors
### - The Long Constructor
### - Compact Constructors
### - Transforming Parameters
### - Overloaded Constructors
### - Understanding Record Immutability
### - Using Pattern Matching with Records
### - Matching Records
### - Nesting Record Patterns
### - Matching Records with var and Generics
### - Applying Pattern Matching Records to Switch
### - Customizing Records

# Within the class

### Main method

- Writing a main() Method

### Constructor

- Creating Objects
- Destroying Objects

### Variables

- Understanding Data Types
- Declaring Variables
- Initializing Variables
- Managing Variable Scope

### Methods

- Designing Methods
- Declaring Local and Instance Variables
- Working with Varargs
- Applying Access Modifiers
- Accessing Static Data
- Passing Data among Methods
- Overloading Methods

### Operators

-  Understanding Java Operators
-  Applying Unary Operators
-  Working with Binary Arithmetic Operators
-  Assigning Values
-  Comparing Values
-  Making Decisions with the Ternary Operator

### Making Decisions

- Creating Decision-Making Statements
- Building switch Statements and Expressions
- Writing while Loops
- Constructing for Loops
- Controlling Flow with Branching

### Understanding Arrays

- Creating an Array of Primitives
- Creating an Array with Reference Variables
- Using an Array
- Sorting
- Searching
- Comparing
- Using equals()
- Using compare()
- Using mismatch()
- Using Methods with Varargs
- Working with Arrays of Arrays

### Creating Immutable Objects

- Declaring an Immutable Class
- Performing a Defensive Copy

# Sealing Classes

### - Declaring a Sealed Class
### - Compiling Sealed Classes
### - Specifying the Subclass Modifier
### - Creating final Subclasses
### - Creating sealed Subclasses
### - Creating non-sealed Subclasses
### - Omitting the permits Clause
### - Sealing Interfaces
### - Applying Pattern Matching to a Sealed Class


# Nested Classes

### - Declaring an Inner Class
### - Instantiating an Instance of an Inner Class
### - Referencing Members of an Inner Class
### - Creating a static Nested Class
### - Writing a Local Class

# Generics

### - Creating Generic Classes
### - Understanding Type Erasure
### - Overloading a Generic Method
### - Returning Generic Types
### - Implementing Generic Interfaces
### - Writing Generic Methods
### - Creating a Generic Record
### - Bounding Generic Types
### - Creating Unbounded Wildcards
### - Putting It All Together




--------------------------------------------------------------------------------------------------------------------------------------------------------
////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
--------------------------------------------------------------------------------------------------------------------------------------------------------
////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
--------------------------------------------------------------------------------------------------------------------------------------------------------
////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
--------------------------------------------------------------------------------------------------------------------------------------------------------
||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
________________________________________________________________________________________________________________________________________________________


# Pseudocode


# Classes

### - Variables
### - Constructor
### - Main method
### - methods
### - Initialization block
### - Static Block
### - Syncronized Block


# Abstract classes


# Anonymous classes


# Interface


# Enum


# Records

# Within the class

### Main method

- Writing a main() Method

### Constructor

- Creating Objects
- Destroying Objects

### Variables

- Understanding Data Types
- Declaring Variables
- Initializing Variables
- Managing Variable Scope

### Methods

- Designing Methods
- Declaring Local and Instance Variables
- Working with Varargs
- Applying Access Modifiers
- Accessing Static Data
- Passing Data among Methods
- Overloading Methods

### Operators

-  Understanding Java Operators
-  Applying Unary Operators
-  Working with Binary Arithmetic Operators
-  Assigning Values
-  Comparing Values
-  Making Decisions with the Ternary Operator

### Making Decisions

- Creating Decision-Making Statements
- Building switch Statements and Expressions
- Writing while Loops
- Constructing for Loops
- Controlling Flow with Branching

### Understanding Arrays

- Creating an Array of Primitives

    1. int[] a = new int[5];
    2. int[] a = new int[]{1,2,3};
    3. int[] a = {1,2,3};

    4. var a = new int[5];
    5. var a = new int[]{1,2,3};

- Creating an Array with Reference Variables
- Using an Array
- Sorting
- Searching
- Comparing
- Using equals()
- Using compare()
- Using mismatch()
- Using Methods with Varargs
- Working with Arrays of Arrays

### Creating Immutable Objects

- Declaring an Immutable Class
- Performing a Defensive Copy

# Sealing Classes

### - Declaring a Sealed Class
### - Compiling Sealed Classes
### - Specifying the Subclass Modifier
### - Creating final Subclasses
### - Creating sealed Subclasses
### - Creating non-sealed Subclasses
### - Omitting the permits Clause
### - Sealing Interfaces
### - Applying Pattern Matching to a Sealed Class


# Nested Classes

### - Declaring an Inner Class
### - Instantiating an Instance of an Inner Class

1 — Non-static Inner Class
```java
class Outer {

    Inner obj1 = new Inner();

    class Inner {
        void hello() { System.out.println("Hello"); }
    }

    void method() {
        // forma 1 — mais comum
        Inner obj2 = new Inner(); 

        // forma 2 — explícito com this
        Inner obj3 = this.new Inner(); 

        // forma 3 — var
        var obj4 = new Inner(); 
    }

    static void method2(){
        Outer outer = new Outer();
        Inner obj5 = outer.new Inner();
    }
}
```

2 — Static Nested Class
```java
class Outer {

    StaticInner obj1 = new StaticInner();

    Outer.StaticInner obj2 = new StaticInner();

    static class StaticInner {
        void hello() { System.out.println("Hello"); }
    }

    void method() {
        // forma 1
        StaticInner obj3 = new StaticInner();

        // forma 2 — com nome da outer (desnecessário mas válido)
        Outer.StaticInner obj4 = new Outer.StaticInner();

        // forma 3 — var
        var obj5 = new StaticInner();
    }

    // de dentro de método STATIC
    static void staticMethod() {
        
        StaticInner obj6 = new StaticInner();

        var obj7 = new StaticInner();
    }
}
```

3 — Local Class
```java
class Outer {
    void method() {
        class Local {
            void hello() { System.out.println("Hello"); }
        }

        Local obj = new Local(); // ✅ só acessível dentro do método
        obj.hello();
    }
}
```

4 — Anonymous Class (within a method)
```java
class Outer {
    interface Greeting {
        void hello();
    }

    void method() {
        // instanciada e definida ao mesmo tempo
        Greeting obj = new Greeting() { // ✅
            public void hello() {
                System.out.println("Hello");
            }
        };
        obj.hello();
    }
}
```

4 - Instantiating Static Nested Classes of Another Class
```java
class Outer {
    static class StaticInner {
        void hello() { System.out.println("Hello"); }
    }
}

// de outra classe:
Outer.StaticInner obj = new Outer.StaticInner(); // ✅
obj.hello();

// com var
var obj = new Outer.StaticInner(); // ✅

// com import
import com.example.Outer.StaticInner;
StaticInner obj = new StaticInner(); // ✅
```



### - Referencing Members of an Inner Class
### - Creating a static Nested Class
### - Writing a Local Class

# Generics

### - Creating Generic Classes
### - Understanding Type Erasure
### - Overloading a Generic Method
### - Returning Generic Types
### - Implementing Generic Interfaces
### - Writing Generic Methods
### - Creating a Generic Record
### - Bounding Generic Types
### - Creating Unbounded Wildcards
### - Putting It All Together




