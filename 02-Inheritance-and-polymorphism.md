# 1. Understanding Inheritance

## 1.1 Declaring a Subclass
## 1.2 Class Modifiers
## 1.3 Single vs. Multiple Inheritance
## 1.4 Inheriting Object

# 2. Object Class

- getClass, hashCode, equals, clone, toString, notify, notifyAll, wait, wait (with time out), finalize

# 3. Super and this

# 4. Inheriting members

## 4.1 Overriding a Method

### 4.1.1 Rule #1: Method Signatures

### 4.1.2 Rule #2: Access Modifiers

### 4.1.3 Rule #3: Checked Exceptions

### 4.1.4 Rule #4: Covariant Return Types

## 4.2 Redeclaring private Methods
## 4.3 Hiding Static Methods
## 4.4 Hiding Variables
## 4.5 Writing final Methods

# 5. Understanding Polymorphism

## 5.1 Object vs. Reference
## 5.2 Casting Objects
## 5.3 Disallowed Casts
## 5.4 Casting Interfaces
## 5.5 The instanceof Operator
## 5.6 Polymorphism and Method Overriding
## 5.7 Overriding vs. Hiding Members

# 6. Overloaded methods

## 6.1 Reference Types
## 6.2 Primitives
## 6.3 Autoboxing
## 6.4 Arrays
## 6.5 Varargs
## 6.6 Putting It All Together

# 7. Hidden methods

---

|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

---

# 1. Understanding Inheritance

## 1.1 Declaring a Subclass
## 1.2 Class Modifiers
## 1.3 Single vs. Multiple Inheritance
## 1.4 Inheriting Object

# 2. Object Class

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

# 3. Super and this

# 4. Inheriting members

## 4.1 Overriding a Method

### 4.1.1 Rule #1: Method Signatures

### 4.1.2 Rule #2: Access Modifiers

### 4.1.3 Rule #3: Checked Exceptions

### 4.1.4 Rule #4: Covariant Return Types

## 4.2 Redeclaring private Methods
## 4.3 Hiding Static Methods
## 4.4 Hiding Variables
## 4.5 Writing final Methods

# 5. Understanding Polymorphism

## 5.1 Object vs. Reference
## 5.2 Casting Objects
## 5.3 Disallowed Casts
## 5.4 Casting Interfaces
## 5.5 The instanceof Operator
## 5.6 Polymorphism and Method Overriding
## 5.7 Overriding vs. Hiding Members

# 6. Overloaded methods

## 6.1 Reference Types
## 6.2 Primitives
## 6.3 Autoboxing
## 6.4 Arrays
## 6.5 Varargs
## 6.6 Putting It All Together

# 7. Hidden methods