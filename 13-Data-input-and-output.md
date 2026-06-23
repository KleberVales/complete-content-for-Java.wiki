# Files and Directories

### Conceptualizing the File System

### Creating a File

### Creating a Path

### Switching Between File and Path

# Operating on File and Path

### Using Shared Functionality

### Handling Methods That Declare IOException

### Providing NIO.2 Optional Parameters

### Interacting with NIO.2 Paths

### Viewing the Path

### Creating Part of the Path

### Accessing Path Elements

### Resolving Paths

### Relativizing a Path

### Normalizing a Path

### Retrieving the Real File System Path

### Creating, Moving, and Deleting Files and Directories

### Comparing Files with isSameFile() and mismatch()

# I/O Streams

### Understanding I/O Stream Fundamentals

### Storing Data as Bytes

### Byte Streams vs. Character Streams

### Input vs. Output Streams

### Low-Level vs. High-Level Streams

### Stream Base Classes

### Decoding I/O Class Names

# Reading and Writing Files

### Using I/O Streams

### Enhancing with Files

### Combining with newBufferedReader() and newBufferedWriter()

# Serializing Data

### Applying the Serializable Interface

- Externalizable

### Marking Data transient

### Ensuring That a Class Is Serializable

### Storing Data with ObjectOutputStream and ObjectInputStream

### Understanding the Deserialization Creation Process

# Interacting with Users

### Printing Data to the User

### Reading Input as an I/O Stream

### Closing System Streams

### Acquiring Input with Console

### Obtaining Underlying I/O Streams

# Working with Advanced APIs

---
||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

---

# Files and Directories

### Conceptualizing the File System

### Creating a File

The File class is created by calling its constructor. This code shows three
different constructors:

```java
File zooFile1 = new File("/home/tiger/data/stripes.txt");
File zooFile2 = new File("/home/tiger", "data/stripes.txt");

File parent = new File("/home/tiger");
File zooFile3 = new File(parent, "data/stripes.txt");

System.out.println(zooFile1.exists());
```

### Creating a Path

Since Path is an interface, we can’t create an instance directly. After all,
interfaces don’t have constructors! The most common way to create a
Path is the following:

```java
public static Path of(String first, String… more)
```

The following two examples reference the same file on disk:

```java
Path zooPath1 = Path.of("/home/tiger/data/stripes.txt");
Path zooPath2 = Path.of("/home", "tiger", "data","stripes.txt");

System.out.println(Files.exists(zooPath1));
```

### Switching Between File and Path

Since File and Path both reference locations on disk, it is helpful to be
able to convert between them. Luckily, Java makes this easy by providing
methods to do just that:

```java
File file = new File("rabbit");
Path newPath = file.toPath();
File backToFile = newPath.toFile();
```

# Operating on File and Path

### Using Shared Functionality

### Handling Methods That Declare IOException

### Providing NIO.2 Optional Parameters

### Interacting with NIO.2 Paths

### Viewing the Path

### Creating Part of the Path

### Accessing Path Elements

### Resolving Paths

### Relativizing a Path

### Normalizing a Path

### Retrieving the Real File System Path

### Creating, Moving, and Deleting Files and Directories

### Comparing Files with isSameFile() and mismatch()

# I/O Streams

### Understanding I/O Stream Fundamentals

### Storing Data as Bytes

### Byte Streams vs. Character Streams

### Input vs. Output Streams

### Low-Level vs. High-Level Streams

### Stream Base Classes

### Decoding I/O Class Names

# Reading and Writing Files

### Using I/O Streams

### Enhancing with Files

### Combining with newBufferedReader() and newBufferedWriter()

# Serializing Data

### Applying the Serializable Interface

- Externalizable

### Marking Data transient

### Ensuring That a Class Is Serializable

### Storing Data with ObjectOutputStream and ObjectInputStream

### Understanding the Deserialization Creation Process

# Interacting with Users

### Printing Data to the User

### Reading Input as an I/O Stream

### Closing System Streams

### Acquiring Input with Console

### Obtaining Underlying I/O Streams

# Working with Advanced APIs

---

Practice Set 1 04, 38, 39, 41, 57,

Practice Set 2: 07, 10, 15, 19, 23, 36, 44, 51, 60







