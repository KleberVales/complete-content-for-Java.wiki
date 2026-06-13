# Understanding Inheritance

# Object Class

- getClass
```java
public final native Class<?> getClass();
```

- hashCode
```java
public int hashCode();
```

- equals
```java
public boolean equals(Object obj);
```

- equals
```java
    protected Object clone();
```

- toString
```java
public String toString();
```

- notify
```java
public final native void notify();
```

- notifyAll
```java
public final native void notifyAll();
```

- wait
```java
public final void wait();
```
- wait
```java
public final void wait(long timeout);
```
- wait
```java
public final void wait(long timeout, int nanos);
```
- finalize
```java
protected void finalize(); // deprecated
```

# Super and this

# Inheriting members

### - Overriding a Method
**- Rule #1: Method Signatures**\
**- Rule #2: Access Modifiers**\
**- Rule #3: Checked Exceptions**\
**- Rule #4: Covariant Return Types**
### - Redeclaring private Methods
### - Hiding Static Methods
### - Hiding Variables
### - Writing final Methods

# Polymorphism

### - Object vs. Reference
### - Casting Objects
### - Disallowed Casts
### - Casting Interfaces
### - The instanceof Operator
### - Polymorphism and Method Overriding
### - Overriding vs. Hiding Members

# Overloaded methods

### - Reference Types
### - Primitives
### - Autoboxing
### - Arrays
### - Varargs
### - Putting It All Together

# Hidden methods

