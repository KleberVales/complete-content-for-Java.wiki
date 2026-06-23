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

**Common File and Path operations**
| Description | I/O File instance method | NIO.2 Path instance method |
|---|---|---|
| Gets name of file/directory | `getName()` | `getFileName()` |
| Retrieves parent directory or null if there is none | `getParent()` | `getParent()` |
| Checks if file/directory is absolute path | `isAbsolute()` | `isAbsolute()` |
| Retrieves absolute path of file/directory | `getAbsolutePath()` | `toAbsolutePath()` |

**Common File and Files operations**
| Description | I/O File instance method | NIO.2 Files static method |
|---|---|---|
| Deletes file/directory | `delete()` | `deleteIfExists(Path p)`<br>`throws IOException` |
| Checks if file/directory exists | `exists()` | `exists(Path p, LinkOption… o)` |
| Checks if resource is directory | `isDirectory()` | `isDirectory(Path p, LinkOption… o)` |
| Checks if resource is file | `isFile()` | `isRegularFile(Path p, LinkOption… o)` |
| Returns the time the file was last modified | `lastModified()` | `getLastModifiedTime(Path p,LinkOption… o)`<br>`throws IOException` |
| Retrieves number of bytes in file | `length()` | `size(Path p)`<br>`throws IOException` |
| Lists contents of directory | `listFiles()` | `list(Path p)`<br>`throws IOException` |
| Creates directory | `mkdir()` | `createDirectory(Path p,FileAttribute… a)`<br>`throws IOException` |
| Creates directory including any nonexistent parent directories | `mkdirs()` | `createDirectories(Path p,FileAttribute… a)`<br>`throws IOException` |
| Renames file/directory denoted | `renameTo(File dest)` | `move(Path src, Path dest,CopyOption… o)`<br>`throws IOException` |

### Handling Methods That Declare IOException

Many of the methods presented in this chapter declare IOException.
Common causes of a method throwing this exception include the
following:

   Loss of communication to the underlying file system.

   File or directory exists but cannot be accessed or modified.

   File exists but cannot be overwritten.

   File or directory is required but does not exist.

### Providing NIO.2 Optional Parameters

Many of the NIO.2 methods in this chapter include a varargs that takes an
optional list of values.

**Common NIO.2 method arguments**
| Enum type | Interface inherited | Enum value | Details |
|---|---|---|---|
| `LinkOption` | `CopyOption`<br>`OpenOption` | `NOFOLLOW_LINKS` | Do not follow symbolic links. |
| `StandardCopyOption` | `CopyOption` | `ATOMIC_MOVE` | Move file as atomic file system operation. |
| `StandardCopyOption` | `CopyOption` | `COPY_ATTRIBUTES` | Copy existing attributes to new file. |
| `StandardCopyOption` | `CopyOption` | `REPLACE_EXISTING` | Overwrite file if it already exists. |
| `StandardOpenOption` | `OpenOption` | `APPEND` | If file is already open for write, append to the end. |
| `StandardOpenOption` | `OpenOption` | `CREATE` | Create new file if it does not exist. |
| `StandardOpenOption` | `OpenOption` | `CREATE_NEW` | Create new file only if it does not exist; fail otherwise. |
| `StandardOpenOption` | `OpenOption` | `READ` | Open for read access. |
| `StandardOpenOption` | `OpenOption` | `TRUNCATE_EXISTING` | If file is already open for write, erase file and append to beginning. |
| `StandardOpenOption` | `OpenOption` | `WRITE` | Open for write access. |
| `FileVisitOption` | `N/A` | `FOLLOW_LINKS` | Follow symbolic links. |

For example, can you figure
out what the following call to Files.exists() with the LinkOption
does in the following code snippet?

```java
Path path = Path.of("schedule.xml");
boolean exists = Files.exists(path, LinkOption.NOFOLLOW_LINKS);
```

For example, the
Files.move() method takes a CopyOption vararg so it can take enums
of different types, and more options can be added over time.

```java
void move(Path source, Path target) throws IOException {
Files.move(source, target, LinkOption.NOFOLLOW_LINKS,
StandardCopyOption.ATOMIC_MOVE);
}
```

### Interacting with NIO.2 Paths

### Viewing the Path

```java

Path path = Path.of("/land/hippo/harry.happy");
System.out.println("The Path is: " + path);

for(int i=0; i<path.getNameCount(); i++)
    System.out.println(" Element " + i + " is: " + path.getName(i));

```

Notice that we didn’t call toString() explicitly on the second line.
Remember, Java calls toString() on any Object as part of string
concatenation. We use this feature throughout the examples in this
chapter.

The code prints the following:

```text
The Path is: /land/hippo/harry.happy
   Element 0 is: land
   Element 1 is: hippo
   Element 2 is: harry.happy
```

### Creating Part of the Path

```java

var p = Path.of("/mammal/omnivore/raccoon.image");
System.out.println("Path is: " + p);

for (int i = 0; i < p.getNameCount(); i++) {
    System.out.println(" Element " + i + " is: " + p.getName(i));
}

System.out.println();
System.out.println("subpath(0,3): " + p.subpath(0, 3));
System.out.println("subpath(1,2): " + p.subpath(1, 2));
System.out.println("subpath(1,3): " + p.subpath(1, 3));

```

The output of this code snippet is the following:

```text
Path is: /mammal/omnivore/raccoon.image
   Element 0 is: mammal
   Element 1 is: omnivore
   Element 2 is: raccoon.image
subpath(0,3): mammal/omnivore/raccoon.image
subpath(1,2): omnivore
subpath(1,3): omnivore/raccoon.image
```

Like getNameCount() and getName(), subpath() is zero-indexed and
does not include the root. Also like getName(), subpath() throws an
exception if invalid indices are provided.

var q = p.subpath(0, 4); // IllegalArgumentException\
var x = p.subpath(1, 1); // IllegalArgumentException

### Accessing Path Elements

```java
public void printPathInformation(Path path) {
    System.out.println("Filename is: " + path.getFileName());
    System.out.println(" Root is: " + path.getRoot());
    Path currentParent = path;

    while((currentParent = currentParent.getParent()) != null)
        System.out.println(" Current parent is: " + currentParent);

    System.out.println();
}
```

The while loop in the printPathInformation() method continues
until getParent() returns null. We apply this method to the following
three paths:

```java
printPathInformation(Path.of("zoo"));
printPathInformation(Path.of("/zoo/armadillo/shells.txt"));
printPathInformation(Path.of("./armadillo/../shells.txt"));
```

This sample application produces the following output:

```text
Filename is: zoo
    Root is: null
Filename is: shells.txt
    Root is: /
    Current parent is: /zoo/armadillo
    Current parent is: /zoo
    Current parent is: /
Filename is: shells.txt
    Root is: null
    Current parent is: ./armadillo/..
    Current parent is: ./armadillo
    Current parent is: .
```

### Resolving Paths

```java
Path path1 = Path.of("/cats/../panther");
Path path2 = Path.of("food");
System.out.println(path1.resolve(path2));
```

The code snippet generates the following output:

```text
/cats/../panther/food
```

### Relativizing a Path

```java
var path1 = Path.of("fish.txt");
var path2 = Path.of("friendly/birds.txt");
System.out.println(path1.relativize(path2));
System.out.println(path2.relativize(path1));
```

The examples print the following:

```text
../friendly/birds.txt
../../fish.txt
```

### Normalizing a Path

```java
var p1 = Path.of("./armadillo/../shells.txt");
System.out.println(p1.normalize()); // shells.txt
var p2 = Path.of("/cats/../panther/food");
System.out.println(p2.normalize()); // /panther/food
var p3 = Path.of("../../fish.txt");
System.out.println(p3.normalize()); // ../../fish.txt
```

The first two examples apply the path symbols to remove the
redundancies, but what about the last one? That is as simplified as it can
be. The normalize() method does not remove all of the path symbols,
only the ones that can be reduced.

The normalize() method also allows us to compare equivalent paths.
Consider the following example:

```java
var p1 = Path.of("/pony/../weather.txt");
var p2 = Path.of("/weather.txt");
System.out.println(p1.equals(p2));// false
System.out.println(p1.normalize().equals(p2.normalize()));// true
```

The equals() method returns true if two paths represent the same
value. In the first comparison, the path values are different. In the second
comparison, the path values have both been reduced to the same
normalized value, /weather.txt. This is the primary function of the
normalize() method: to allow us to better compare different paths.


### Retrieving the Real File System Path

While working with theoretical paths is useful, sometimes you want to
verify that the path exists within the file system using toRealPath().
This method is similar to normalize() in that it eliminates any
redundant path symbols. It is also similar to toAbsolutePath(), in that
it will join the path with the current working directory if the path is
relative.

Unlike those two methods, though, toRealPath() will throw an
exception if the path does not exist. In addition, it will follow symbolic
links, with an optional LinkOption varargs parameter to ignore them.

Let’s say that we have a file system in which we have a symbolic link
from /zebra to /horse. What do you think the following will print,
given a current working directory of /horse/schedule?

```java
System.out.println(Path.of("/zebra/food.txt").toRealPath());
System.out.println(Path.of(".././food.txt").toRealPath());
```

The output of both lines is the following:

```text
/horse/food.txt
```

In this example, the absolute and relative paths both resolve to the same
absolute file, as the symbolic link points to a real file within the file
system. We can also use the toRealPath() method to gain access to the
current working directory as a Path object.

```java
System.out.println(Path.of(".").toRealPath());
```

### Creating, Moving, and Deleting Files and Directories

Since creating, moving, and deleting have some nuance, we flesh them
out in this section.

**Making Directories**

To create a directory, we use these Files methods:
```java
public static Path createDirectory(Path dir,
FileAttribute<?>… attrs) throws IOException

public static Path createDirectories(Path dir,
FileAttribute<?>… attrs) throws IOException
```

The following shows how to create directories:

```java
Files.createDirectory(Path.of("/bison/field"));
Files.createDirectories(Path.of("/bison/field/pasture/green"));
```

**Copying Files**

The Files class provides a method for copying files and directories
within the file system.

```java
public static Path copy(Path source, Path target,
CopyOption… options) throws IOException

```

The method copies a file or directory from one location to another using
Path objects. The following shows an example of copying a file and a
directory:

```java
Files.copy(Path.of("/panda/bamboo.txt"), Path.of("/
panda-save/bamboo.txt"));
Files.copy(Path.of("/turtle"), Path.of("/turtleCopy"));
```

When directories are copied, the copy is shallow. A shallow copy means
that the files and subdirectories within the directory are not copied. A deep
copy means that the entire tree is copied, including all of its content and
subdirectories. A deep copy typically requires recursion, where a method
calls itself.

```java
public void copyPath(Path source, Path target) {
   try {
       Files.copy(source, target);
       if(Files.isDirectory(source))
       try (Stream<Path> s = Files.list(source)) {
            s.forEach(p -> copyPath(p,
               target.resolve(p.getFileName())));
       }
    } catch(IOException e) {
        // Handle exception
    }
}
```

**Copying and Replacing Files**
**Copying Files into a Directory**

**Moving or Renaming Paths with move()**

The Files class provides a useful method for moving or renaming files
and directories.

```java
public static Path move(Path source, Path target,
CopyOption… options) throws IOException
```

The following sample code uses the move() method:

```java
Files.move(Path.of("C:\\zoo"), Path.of("C:\\zoo-new"));

Files.move(Path.of("C:\\user\\addresses.txt"),
Path.of("C:\\zoo-new\\addresses2.txt"));
```

The first example renames the zoo directory to a zoo-new directory,
keeping all of the original contents from the source directory. The second
example moves the addresses.txt file from the directory user to the
directory zoo-new and renames it addresses2.txt.

**Similarities between move() and copy()**

**Performing an Atomic Move**

**Deleting a File with delete() and deleteIfExists()**

The Files class includes two methods that delete a file or empty
directory within the file system.

```java
public static void delete(Path path) throws IOException

public static boolean deleteIfExists(Path path) throws
IOException
```

Here we provide sample code that performs delete() operations:

```java
Files.delete(Path.of("/vulture/feathers.txt"));
Files.deleteIfExists(Path.of("/pigeon"));
```
### Comparing Files with isSameFile() and mismatch()

Since a path may include path symbols and symbolic links within a file
system, the equals() method can’t be relied on to know if two Path
instances refer to the same file. Luckily, there is the isSameFile()
method. This method takes two Path objects as input, resolves all path
symbols, and follows symbolic links. Despite the name, the method can
also be used to determine whether two Path objects refer to the same
directory.

While most uses of isSameFile() will trigger an exception if the paths
do not exist, there is a special case in which it does not. If the two path
objects are equal in terms of equals(), the method will just return true
without checking whether the file exists.

<img width="603" height="597" alt="Captura de tela 2026-06-23 134828" src="https://github.com/user-attachments/assets/4e6bf59a-d467-44ac-bdf9-5bbdd04bda37" />

Given the structure defined in Figure 14.3, what does the following
output?

```java
System.out.println(Files.isSameFile(Path.of("/animals/cobra"),
Path.of("/animals/snake")));

System.out.println(Files.isSameFile(Path.of("/animals/monkey/ears.png"),
Path.of("/animals/wolf/ears.png")));
```

Since snake is a symbolic link to cobra, the first example outputs true.
In the second example, the paths refer to different files, so false is
printed.

Sometimes you want to compare the contents of the file rather than
whether it is physically the same file. For example, we could have two
files with text hello. The mismatch() method was introduced in Java 12
to help us out here. It takes two Path objects as input. The method returns
-1 if the files are the same; otherwise, it returns the index of the first
position in the file that differs.

```java
System.out.println(Files.mismatch(
Path.of("/animals/monkey.txt"),
Path.of("/animals/wolf.txt")));
```

Suppose monkey.txt contains the name Harold and wolf.txt contains
the name Howler. The previous code prints 1 in that case because the
second position is different, and we use zero-based indexing in Java.
Given those values, what do you think this code prints?

```java
System.out.println(Files.mismatch(
Path.of("/animals/wolf.txt"),
Path.of("/animals/monkey.txt")));
```

The answer is the same as the previous example. The code prints 1 again.
The mismatch() method is symmetric and returns the same result
regardless of the order of the parameters.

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







