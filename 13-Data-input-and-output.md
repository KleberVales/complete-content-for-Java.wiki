# 1. Files and Directories

## 1.1 Conceptualizing the File System

## 1.2 Creating a File

## 1.3 Creating a Path

## 1.4 Switching Between File and Path

# 2. Operating on File and Path

## 2.1 Using Shared Functionality

## 2.2 Handling Methods That Declare IOException

## 2.3 Providing NIO.2 Optional Parameters

## 2.4 Interacting with NIO.2 Paths

### 2.4.1 Viewing the Path

### 2.4.2 Creating Part of the Path

### 2.4.3 Accessing Path Elements

### 2.4.4 Resolving Paths

### 2.4.5 Relativizing a Path

### 2.4.6 Normalizing a Path

### 2.4.7 Retrieving the Real File System Path

## 2.5 Creating, Moving, and Deleting Files and Directories

## 2.6 Comparing Files with isSameFile() and mismatch()

# 3. I/O Streams

## 3.1 Understanding I/O Stream Fundamentals

## 3.2 Storing Data as Bytes

## 3.3 Byte Streams vs. Character Streams

## 3.4 Input vs. Output Streams

## 3.5 Low-Level vs. High-Level Streams

## 3.6 Stream Base Classes

## 3.7 Decoding I/O Class Names

# 4. Reading and Writing Files

## 4.1 Using I/O Streams

## 4.2 Enhancing with Files

## 4.3 Combining with newBufferedReader() and newBufferedWriter()

# 5. Serializing Data

## 5.1 Applying the Serializable Interface

- Externalizable

## 5.2 Marking Data transient

## 5.3 Ensuring That a Class Is Serializable

## 5.4 Storing Data with ObjectOutputStream and ObjectInputStream

## 5.5 Understanding the Deserialization Creation Process

# 6. Interacting with Users

## 6.1 Printing Data to the User

## 6.2 Reading Input as an I/O Stream

## 6.3 Closing System Streams

## 6.4 Acquiring Input with Console

## 6.5 Obtaining Underlying I/O Streams

### 6.5.1 Formatting Console Data
### 6.5.2 Reading Console Data

# 7. Working with Advanced APIs

## 7.1 Manipulating Input Streams
### 7.1.1 Marking Data
### 7.1.2 Skipping Data

## 7.2 Discovering File Attributes
### 7.2.1 Checking for Symbolic Links
### 7.2.2 Checking File Accessibility

## 7.3 Improving Attribute Access
### 7.3.1 Understanding Attribute and View Types
### 7.3.2 Retrieving Attributes
### 7.3.3 Modifying Attributes

## 7.4 Traversing a Directory Tree
### 7.4.1 Selecting a Search Strategy
### 7.4.2 Walking a Directory
### 7.4.3 Applying a Depth Limit
### 7.4.4 Avoiding Circular Paths
### 7.4.5 Searching a Directory

---
||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

---

# 1. Files and Directories

## 1.1 Conceptualizing the File System

We start with the basics. Data is stored on persistent storage devices, such
as hard disk drives and memory cards. A file within the storage device
holds data. Files are organized into hierarchies using directories. A
directory is a location that can contain files as well as other directories.
When working with directories in Java, we often treat them like files. In
fact, we use many of the same classes and interfaces to operate on files
and directories. For example, a file and directory both can be renamed
with the same Java method. In this chapter, we often say file to mean file or
directory.

To interact with files, we need to connect to the file system. The file system
is in charge of reading and writing data within a computer. Different
operating systems use different file systems to manage their data. For
example, Windows-based systems use a different file system than Unix-
based ones. For the exam, you just need to know how to issue commands
using the Java APIs. The JVM will automatically connect to the local file
system, allowing you to perform the same operations across multiple
platforms.

Next, the root directory is the topmost directory in the file system, from
which all files and directories inherit. In Windows, it is denoted with a
drive letter such as C:\, while on Linux, it is denoted with a single
forward slash, /.

A path is a representation of a file or directory within a file system. Each
file system defines its own path separator character that is used between
directory entries. The value to the left of a separator is the parent of the
value to the right of the separator. For example, the path value /user/
home/zoo.txt means that the file zoo.txt is inside the home directory,
with the home directory inside the user directory.

We show how a directory and file system is organized in a hierarchical
manner in Figure.

<img width="776" height="720" alt="Captura de tela 2026-07-07 085646" src="https://github.com/user-attachments/assets/76ef8e5a-aee1-49ca-8542-3d0b5e237a08" />


## 1.2 Creating a File

The File class is created by calling its constructor. This code shows three
different constructors:

```java
File zooFile1 = new File("/home/tiger/data/stripes.txt");
File zooFile2 = new File("/home/tiger", "data/stripes.txt");

File parent = new File("/home/tiger");
File zooFile3 = new File(parent, "data/stripes.txt");

System.out.println(zooFile1.exists());
```

## 1.3 Creating a Path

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

## 1.4 Switching Between File and Path

Since File and Path both reference locations on disk, it is helpful to be
able to convert between them. Luckily, Java makes this easy by providing
methods to do just that:

```java
File file = new File("rabbit");
Path newPath = file.toPath();
File backToFile = newPath.toFile();
```

# 2. Operating on File and Path

## 2.1 Using Shared Functionality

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

## 2.2 Handling Methods That Declare IOException

Many of the methods presented in this chapter declare IOException.
Common causes of a method throwing this exception include the
following:

   Loss of communication to the underlying file system.

   File or directory exists but cannot be accessed or modified.

   File exists but cannot be overwritten.

   File or directory is required but does not exist.

## 2.3 Providing NIO.2 Optional Parameters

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

## 2.4 Interacting with NIO.2 Paths

### 2.4.1 Viewing the Path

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

### 2.4.2 Creating Part of the Path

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

### 2.4.3 Accessing Path Elements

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

### 2.4.4 Resolving Paths

```java
Path path1 = Path.of("/cats/../panther");
Path path2 = Path.of("food");
System.out.println(path1.resolve(path2));
```

The code snippet generates the following output:

```text
/cats/../panther/food
```

### 2.4.5 Relativizing a Path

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

### 2.4.6 Normalizing a Path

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


### 2.4.7 Retrieving the Real File System Path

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

## 2.5 Creating, Moving, and Deleting Files and Directories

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
## 2.6 Comparing Files with isSameFile() and mismatch()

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

# 3. I/O Streams

## 3.1 Understanding I/O Stream Fundamentals

The contents of a file may be accessed or written via an I/O stream, which
is a list of data elements presented sequentially. An I/O stream can be
conceptually thought of as a long, nearly never-ending stream of water
with data presented one wave at a time.

We demonstrate this principle in Figure. The I/O stream is so large
that once we start reading it, we have no idea where the beginning or the
end is. We just have a pointer to our current position in the I/O stream and
read data one block at a time.

<img width="740" height="140" alt="Captura de tela 2026-07-06 103748" src="https://github.com/user-attachments/assets/00770828-9a5a-4351-8fcf-db8c0c0d1074" />

Each type of I/O stream segments data into a wave or block in a particular
way. For example, some I/O stream classes read or write data as
individual bytes. Other I/O stream classes read or write individual
characters or strings of characters. On top of that, some I/O stream classes
read or write larger groups of bytes or characters at a time, specifically
those with the word Buffered in their name.

Although I/O streams are commonly used with file I/O, they are more
generally used to handle the reading/writing of any sequential data source.
For example, you might construct a Java application that submits data to a
website using an output stream and reads the result via an input stream.

## Learning I/O Stream Nomenclature

The java.io API provides numerous classes for creating, accessing, and
manipulating I/O streams—so many that it tends to overwhelm many new
Java developers. Stay calm! We review the major differences between
each I/O stream class and show you how to distinguish between them.

Even if you come across a particular I/O stream on the exam that you do
not recognize, the name of the I/O stream often gives you enough
information to understand exactly what it does.

The goal of this section is to familiarize you with common terminology
and naming conventions used with I/O streams. Don’t worry if you don’t
recognize the particular stream class names used in this section or their
function; we cover how to use them in detail in this chapter.

## 3.2 Storing Data as Bytes

Data is stored in a file system (and memory) as a 0 or 1, called a bit. Since
it’s really hard for humans to read/write data that is just 0s and 1s, they
are grouped into a set of 8 bits, called a byte.

What about the Java byte primitive type? As you learn later, when we
use I/O streams, values are often read or written using byte values and
arrays.

## 3.3 Byte Streams vs. Character Streams

The java.io API defines two sets of I/O stream classes for reading and
writing I/O streams: byte I/O streams and character I/O streams. We use
both types of I/O streams throughout this chapter.

- Differences Between Byte and Character I/O Streams

   Byte I/O streams read/write binary data (0s and 1s) and have class
   names that end in InputStream or OutputStream.

   Character I/O streams read/write text data and have class names that
   end in Reader or Writer.

The API frequently includes similar classes for both byte and character I/
O streams, such as FileInputStream and FileReader. The difference
between the two classes is based on how the bytes are read or written.

It is important to remember that even though character I/O streams do not
contain the word Stream in their class name, they are still I/O streams.
The use of Reader/Writer in the name is just to distinguish them from
byte streams.

The byte I/O streams are primarily used to work with binary data, such as
an image or executable file, while character I/O streams are used to work
with text files. For example, you can use a Writer class to output a
String value to a file without necessarily having to worry about the
underlying character encoding of the file.

The character encoding determines how characters are encoded and stored
in bytes in an I/O stream and later read back or decoded as characters.
Although this may sound simple, Java supports a wide variety of
character encodings, ranging from ones that may use one byte for Latin
characters, UTF-8 and ASCII for example, to using two or more bytes per
character, such as UTF-16. For the exam, you don’t need to memorize the
character encodings, but you should be familiar with the names.


## 3.4 Input vs. Output Streams

Most InputStream classes have a corresponding OutputStream class,
and vice versa. For example, the FileOutputStream class writes data
that can be read by a FileInputStream. If you understand the features
of a particular Input or Output stream class, you should naturally know
what its complementary class does.

It follows, then, that most Reader classes have a corresponding Writer
class. For example, the FileWriter class writes data that can be read by
a FileReader.

There are some exceptions to this rule. For the exam, you should know
that PrintWriter has no accompanying PrintReader class. Likewise,
the PrintStream is an OutputStream that has no corresponding
InputStream class. It also does not have Output in its name. We discuss
these classes later in this chapter.

## 3.5 Low-Level vs. High-Level Streams

Another way that you can familiarize yourself with the java.io API is
by segmenting I/O streams into low-level and high-level streams.

A low-level stream connects directly with the source of the data, such as a
file, an array, or a String. Low-level I/O streams process the raw data or
resource and are accessed in a direct and unfiltered manner. For example,
a FileInputStream is a class that reads file data one byte at a time.

Alternatively, a high-level stream is built on top of another I/O stream using
wrapping. Wrapping is the process by which an instance is passed to the
constructor of another class, and operations on the resulting instance are
filtered and applied to the original instance. For example, take a look at
the FileReader and BufferedReader objects in the following sample
code:

```java
try (var br = new BufferedReader(new FileReader("zoo-data.txt"))) {
     System.out.println(br.readLine());
}
```

In this example, FileReader is the low-level I/O stream, whereas
BufferedReader is the high-level I/O stream that takes a FileReader
as input. Many operations on the high-level I/O stream pass through as
operations to the underlying low-level I/O stream, such as read() or
close(). Other operations override or add new functionality to the low-
level I/O stream methods. The high-level I/O stream may add new
methods, such as readLine(), as well as performance enhancements for
reading and filtering the low-level data.

High-level I/O streams can also take other high-level I/O streams as input.
For example, although the following code might seem a little odd at first,
the style of wrapping an I/O stream is quite common in practice:

```java
try (var ois = new ObjectInputStream(
new BufferedInputStream(new FileInputStream("zoo-data.ser")))) {
     System.out.print(ois.readObject());
}
```

In this example, the low-level FileInputStream interacts directly with
the file, which is wrapped by a high-level BufferedInputStream to
improve performance. Finally, the entire object is wrapped by another
high-level ObjectInputStream, which allows us to interpret the data as
a Java object.

## 3.6 Stream Base Classes

The java.io library defines four abstract classes that are the parents of
all I/O stream classes defined within the API: InputStream,
OutputStream, Reader, and Writer.

The constructors of high-level I/O streams often take a reference to the
abstract class. For example, BufferedWriter takes a Writer object as
input, which allows it to take any subclass of Writer.

One common area where the exam likes to play tricks on you is mixing
and matching I/O stream classes that are not compatible with each other.
For example, take a look at each of the following examples and see
whether you can determine why they do not compile:

```java
new BufferedInputStream(new FileReader("z.txt")); // DOES NOT COMPILE
new BufferedWriter(new FileOutputStream("z.txt")); // DOES NOT COMPILE
new ObjectInputStream(new FileOutputStream("z.txt")); // DOES NOT COMPILE
new BufferedInputStream(new InputStream()); // DOES NOT COMPILE
```

The first two examples do not compile because they mix Reader/Writer
classes with InputStream/OutputStream classes, respectively. The
third example does not compile because we are mixing an OutputStream
with an InputStream. Although it is possible to read data from an
InputStream and write it to an OutputStream, wrapping the I/O stream
is not the way to do so. As you see later in this chapter, the data must be
copied over. Finally, the last example does not compile because
InputStream is an abstract class, and therefore you cannot create an
instance of it.

Like we saw with input vs output streams, there are a few exceptions.
InputStreamReader is a Reader that takes an InputStream, while
OutputStreamWriter is a Writer that takes an OutputStream. While
unlikely to be on the exam, these convenience classes allow you to
convert one stream type to another, which is why they have both types in
their names. The PrintWriter class is also special in that it can take an
OutputStream or a Writer. We’ll cover PrintWriter more later in the
chapter.

## 3.7 Decoding I/O Class Names

**The java.io abstract stream base classes**
| Class name | Description |
|---|---|
| `InputStream` | Abstract class for all input byte streams |
| `OutputStream` | Abstract class for all output byte streams |
| `Reader` | Abstract class for all input character streams |
| `Writer` | Abstract class for all output character streams |

**The java.io concrete I/O stream classes**
| Class name | Low/High level | Description |
|---|---|---|
| `FileInputStream` | Low | Reads file data as bytes |
| `FileOutputStream` | Low | Writes file data as bytes |
| `FileReader` | Low | Reads file data as characters |
| `FileWriter` | Low | Writes file data as characters |
| `BufferedInputStream` | High | Reads byte data from existing InputStream in buffered manner, which improves efficiency and performance |
| `BufferedOutputStream` | High | Writes byte data to existing OutputStream in buffered manner, which improves efficiency and performance |
| `BufferedReader` | High | Reads character data from existing Reader in buffered manner, which improves efficiency and performance |
| `BufferedWriter` | High | Writes character data to existing Writer in buffered manner, which improves efficiency and performance |
| `ObjectInputStream` | High | Deserializes primitive Java data types and graphs of Java objects from existing InputStream |
| `ObjectOutputStream` | High | Serializes primitive Java data types and graphs of Java objects to existing OutputStream |
| `PrintStream` | High | Writes formatted representations of Java objects to binary stream |
| `PrintWriter` | High | Writes formatted representations of Java objects to character stream |

# 4. Reading and Writing Files

## 4.1 Using I/O Streams

I/O streams are all about reading/writing data, so it shouldn’t be a surprise
that the most important methods are read() and write(). Both
InputStream and Reader declare a read() method to read byte data
from an I/O stream. Likewise, OutputStream and Writer both define a
write() method to write a byte to the stream.

The following copyStream() methods show an example of reading all of
the values of an InputStream and Reader and writing them to an
OutputStream and Writer, respectively. In both examples, -1 is used to
indicate the end of the stream.

```java
void copyStream(InputStream in, OutputStream out) throws
IOException {

    int b;

    while ((b = in.read()) != -1) {
       out.write(b);
    } 

}
void copyStream(Reader in, Writer out) throws
IOException {

    int b;

    while ((b = in.read()) != -1) {
        out.write(b);
    }
}
```

Hold on. We said we are reading and writing bytes, so why do the
methods use int instead of byte? Remember, the byte data type has a
range of 256 characters. They needed an extra value to indicate the end of
an I/O stream. The authors of Java decided to use a larger data type, int,
so that special values like -1 would indicate the end of an I/O stream. The
output stream classes use int as well, to be consistent with the input
stream classes.

Reading and writing one byte at a time isn’t a particularly efficient way of
doing this. Luckily, there are overloaded methods for reading and writing
multiple bytes at a time. The offset and length values are applied to
the array itself. For example, an offset of 3 and length of 5 indicates
that the stream should read up to five bytes/characters of data and put
them into the array starting with position 3. Let’s look at an example:

```java
10: void copyStream(InputStream in, OutputStream out)throws IOException {
11:    int batchSize = 1024;
12:    var buffer = new byte[batchSize];
13:    int lengthRead;
14:    while ((lengthRead = in.read(buffer, 0, batchSize))> 0) {
15:        out.write(buffer, 0, lengthRead);
16:        out.flush();
17:    }
```

Instead of reading the data one byte at a time, we read and write up to
1024 bytes at a time on lines 14–15. The return value lengthRead is
critical for determining whether we are at the end of the stream and
knowing how many bytes we should write into our output stream.

Equivalent methods exist on Reader and Writer, but they use char
rather than byte, making the equivalent copyStream() method very
similar.

The previous example makes reading and writing a file look like a lot to
think about. That’s because it uses only low-level I/O streams. Let’s try
again using high-level streams.

```java
26: void copyTextFile(File src, File dest) throws IOException {
27:     try (var reader = new BufferedReader(new FileReader(src));
28:         var writer = new BufferedWriter(new FileWriter(dest))) {
29:            String line = null;
30:            while ((line = reader.readLine()) != null) {
31:                writer.write(line);
32:                writer.newLine();
33: } } }
```

The key is to choose the most useful high-level classes. In this case, we
are dealing with a File, so we want to use a FileReader and
FileWriter. Both classes have constructors that can take either a
String representing the location or a File directly.

If the source file does not exist, a FileNotFoundException, which
inherits IOException, will be thrown. If the destination file already
exists, this implementation will overwrite it. We can pass an optional
boolean second parameter to FileWriter for an append flag if we want
to change this behavior.

We also chose to use a BufferedReader and BufferedWriter so we
can read a whole line at a time. This gives us the benefits of reading
batches of characters on line 30 without having to write custom logic.
Line 31 writes out the whole line of data at once. Since reading a line
strips the line breaks, we add those back on line 32. Lines 27 and 28
demonstrate chaining constructors. The try-with-resources takes care of
closing all the objects in the chain.

Now imagine that we wanted byte data instead of characters. We would
need to choose different high-level classes: BufferedInputStream,
BufferedOutputStream, FileInputStream, and FileOuputStream.
We would call readAllBytes() instead of readLine() and store the
result in a byte[] instead of a String. Finally, we wouldn’t need to
handle new lines since the data is binary.

We can do a little better than BufferedOutputStream and
BufferedWriter by using a PrintStream and PrintWriter. These
classes contain four key methods. The print() and println() methods
print data with and without a new line, respectively. There are also the
format() and printf() methods, which we describe in the section on
user interactions.

```java
void copyTextFile(File src, File dest) throws IOException {

   try (var reader = new BufferedReader(new FileReader(src));
      var writer = new PrintWriter(new FileWriter(dest))) {
          String line = null;
          while ((line = reader.readLine()) != null)
          writer.println(line);
    }
}
```
While we used a String, there are numerous overloaded versions of
println(), which take everything from primitives and String values to
objects. Under the covers, these methods often just perform
String.valueOf().

## 4.2 Enhancing with Files

The NIO.2 APIs provide even easier ways to read and write a file using
the Files class. Let’s start by looking at three ways of copying a file by
reading in the data and writing it back:

```java
private void copyPathAsString(Path input, Path output)
throws IOException {
   String string = Files.readString(input);
   Files.writeString(output, string);
} 
private void copyPathAsBytes(Path input, Path output)
throws IOException {
   byte[] bytes = Files.readAllBytes(input);
   Files.write(output, bytes);
}
private void copyPathAsLines(Path input, Path output)
throws IOException {
   List<String> lines = Files.readAllLines(input);
   Files.write(output, lines);
}
```

That’s pretty concise! You can read a Path as a String, a byte array, or
a List. Be aware that the entire file is read at once for all three of these,
thereby storing all of the contents of the file in memory at the same time.
If the file is significantly large, you may trigger an OutOfMemoryError
when trying to load all of it into memory. Luckily, there is an alternative.
This time, we print out the file as we read it.

```java
private void readLazily(Path path) throws IOException {
   try (Stream<String> s = Files.lines(path)) {
      s.forEach(System.out::println);
   }
}
```

Now the contents of the file are read and processed lazily, which means
that only a small portion of the file is stored in memory at any given time.
Taking things one step further, we can leverage other stream methods for
a more powerful example.

```java
try (var s = Files.lines(path)) {
   s.filter(f -> f.startsWith("WARN:"))
   .map(f -> f.substring(5))
   .forEach(System.out::println);
}
```

This sample code searches a log for lines that start with WARN:, outputting
the text that follows. Assuming that the input file sharks.log is as
follows:

```text
INFO:Server starting
DEBUG:Processes available = 10
WARN:No database could be detected
DEBUG:Processes available reset to 0
WARN:Performing manual recovery
INFO:Server successfully started
```

Then the sample output would be the following:

```text
No database could be detected
Performing manual recovery
```

### 4.2.1 Method that return a Stream

Class | Method | Returns
-- | -- | --
Files | list() | Stream<Path>
Files | walk() | Stream<Path>
Files | find() | Stream<Path>
Files | lines() | Stream<String>
BufferedReader | lines() | Stream<String>
Scanner | tokens() | Stream<String>

## 4.3 Combining with newBufferedReader() and newBufferedWriter()

Sometimes you need to mix I/O streams and NIO.2. Conveniently, Files
includes two convenience methods for getting I/O streams.

```java
private void copyPath(Path input, Path output) throws
IOException {
    try (var reader = Files.newBufferedReader(input);
    var writer = Files.newBufferedWriter(output)) {
         String line = null;
         while ((line = reader.readLine()) != null) {
             writer.write(line);
             writer.newLine();
          } 
     } 
}
```

You can wrap I/O stream constructors to produce the same effect,
although it’s a lot easier to use the factory method. The first method,
newBufferedReader(), reads the file specified at the Path location
using a BufferedReader object.

# 5. Serializing Data

Throughout this book, we have been managing our data model using
classes, so it makes sense that we would want to save these objects
between program executions. Data about our zoo animals’ health
wouldn’t be particularly useful if it had to be entered every time the
program runs!

You can certainly use the I/O stream classes you’ve learned about so far
to store text and binary data, but you still have to figure out how to put the
data in the I/O stream and then decode it later. There are various file
formats like XML and CSV you can standardize to, but you often have to
build the translation yourself.

Alternatively, we can use serialization to solve the problem of how to
convert objects to/from an I/O stream. Serialization is the process of
converting an in-memory object to a byte stream. Likewise, deserialization
is the process of converting from a byte stream into an object.
Serialization often involves writing an object to a stored or transmittable
format, while deserialization is the reciprocal process.

Figure shows a visual representation of serializing and deserializing
a Giraffe object to and from a giraffe.ser file.

<img width="751" height="326" alt="Captura de tela 2026-06-23 152143" src="https://github.com/user-attachments/assets/0180a0c6-e7bb-448d-916f-a6a49e1fd602" />


## 5.1 Applying the Serializable Interface

To serialize an object using the I/O API, the object must implement the
java.io.Serializable interface. The Serializable interface is a
marker interface, which means it does not have any methods. Any class
can implement the Serializable interface since there are no required
methods to implement.

The purpose of using the Serializable interface is to inform any
process attempting to serialize the object that you have taken the proper
steps to make the object serializable. All Java primitives and many of the
built-in Java classes that you have worked with throughout this book are
Serializable. For example, this class can be serialized:

```java
import java.io.Serializable;

public class Gorilla implements Serializable {

   private static final long serialVersionUID = 1L;
   private String name;
   private int age;
   private Boolean friendly;
   private transient String favoriteFood;

   // Constructors/Getters/Setters/toString() omitted

}
```

In this example, the Gorilla class contains three instance members
(name, age, friendly) that will be saved to an I/O stream if the class is
serialized. Note that since Serializable is not part of the java.lang
package, it must be imported or referenced with the package name.

What about the favoriteFood field that is marked transient? Any
field that is marked transient will not be saved to an I/O stream when
the class is serialized. We discuss that in more detail next.

- Externalizable

## 5.2 Marking Data transient

The transient modifier can be used for sensitive data of the class, like a
password. There are other objects it does not make sense to serialize, like
the state of an in-memory Thread. If the object is part of a serializable
object, we just mark it transient to ignore these select instance
members.

What happens to data marked transient on deserialization? It reverts to
its default Java values, such as 0.0 for double, or null for an object.
You see examples of this shortly when we present the object stream
classes.

## 5.3 Ensuring That a Class Is Serializable

Since Serializable is a marker interface, you might think there are no
rules to using it. Not quite! Any process attempting to serialize an object
will throw a NotSerializableException if the class does not
implement the Serializable interface properly.

**How to Make a Class Serializable**

   The class must be marked Serializable.

   Every instance member of the class must be serializable, marked transient, or have a null value at the time of serialization.

Be careful with the second rule. For a class to be serializable, we must
apply the second rule recursively. Do you see why the following Cat class
is not serializable?

```java
public class Cat implements Serializable {
    private Tail tail = new Tail();
} 
public class Tail implements Serializable {
    private Fur fur = new Fur();
} 
public class Fur {}
```

Cat contains an instance of Tail, and both of those classes are marked
Serializable, so no problems there. Unfortunately, Tail contains an
instance of Fur that is not marked Serializable.

Either of the following changes fixes the problem and allows Cat to be
serialized:

```java
public class Tail implements Serializable {
    private transient Fur fur = new Fur();
} 
public class Fur implements Serializable {}

```

## 5.4 Storing Data with ObjectOutputStream and ObjectInputStream

The ObjectInputStream class is used to deserialize an object, while the
ObjectOutputStream is used to serialize an object. They are high-level
streams that operate on existing I/O streams. While both of these classes
contain a number of methods for built-in data types like primitives, the
two methods you need to know for the exam are the ones related to
working with objects.

```java
// ObjectInputStream
public Object readObject() throws IOException,
ClassNotFoundException

// ObjectOutputStream
public void writeObject(Object obj) throws IOException
```

Note the parameters, return types, and exceptions thrown. We now
provide a sample method that serializes a List of Gorilla objects to a
file:

```java
void saveToFile(List<Gorilla> gorillas, File dataFile)
throws IOException {
   try (var out = new ObjectOutputStream( new BufferedOutputStream(
   new FileOutputStream(dataFile)))) {
       for (Gorilla gorilla : gorillas)
           out.writeObject(gorilla);
    }
}
```

Pretty easy, right? Notice that we start with a file stream, wrap it in a
buffered I/O stream to improve performance, and then wrap that with an
object stream. Serializing the data is as simple as passing it to
writeObject().

Once the data is stored in a file, we can deserialize it by using the
following method:

```java
List<Gorilla> readFromFile(File dataFile) throws
IOException,

ClassNotFoundException {
    var gorillas = new ArrayList<Gorilla>();
    try (var in = new ObjectInputStream(
    new BufferedInputStream(new FileInputStream(dataFile)))) {
        while (true) {
            var object = in.readObject();
            if (object instanceof Gorilla g)
                gorillas.add(g);
        }
     } catch (EOFException e) {
         // File end reached
     }
     return gorillas;
}
```

Ah, not as simple as our save method, was it? When calling
readObject(), null and -1 do not have any special meaning, as
someone might have serialized objects with those values. Unlike our
earlier techniques for reading methods from an input stream, we need to
use an infinite loop to process the data, which throws an EOFException
when the end of the I/O stream is reached.

Since the return type of readObject() is Object, we need to check the
type before obtaining access to our Gorilla properties. Notice that
readObject() declares a checked ClassNotFoundException since the
class might not be available on deserialization.

The following code snippet shows how to call the serialization methods:

```java
var gorillas = new ArrayList<Gorilla>();
gorillas.add(new Gorilla("Grodd", 5, false));
gorillas.add(new Gorilla("Ishmael", 8, true));
File dataFile = new File("gorilla.ser");

saveToFile(gorillas, dataFile);
var gorillasFromDisk = readFromFile(dataFile);
System.out.print(gorillasFromDisk);
```

Assuming that the toString() method was properly overridden in the
Gorilla class, this prints the following at runtime:

```text
[[name=Grodd, age=5, friendly=false],
[name=Ishmael, age=8, friendly=true]]
```

## 5.5 Understanding the Deserialization Creation Process

For the exam, you need to understand how a deserialized object is created.
When you deserialize an object, the constructor of the serialized class, along
with any instance initializers, is not called when the object is created. Java will
call the no-arg constructor of the first nonserializable parent class it can
find in the class hierarchy. In our Gorilla example, this would just be the
no-arg constructor of Object.

As we stated earlier, any static or transient fields are ignored. Values
that are not provided will be given their default Java value, such as null
for String, or 0 for int values.

Let’s take a look at a new Chimpanzee class which has a parent class that
is not Serializable. This time we do list the constructors to illustrate
which is used on deserialization.

```java
// Mammal.java
public class Mammal {
   private int id;
   public Mammal() {
      this.id = 4;
   }
// Getters/Setters/toString() omitted
} 

```java
// Chimpanzee.java
import java.io.Serializable;
public class Chimpanzee extends Mammal implements Serializable {
   private static final long serialVersionUID = 2L;
   private transient String name;
   private transient int age = 10;
   private static char type = 'C';
   
   { this.age = 14; }

   public Chimpanzee() {
       this("Unknown", 12, 'Q');
   }

   public Chimpanzee(String name, int age, char type) {
      this.name = name;
      this.age = age;
      this.type = type;
      setId(9);
}
// Getters/Setters/toString() omitted
}
```

Assuming we rewrite our previous serialization and deserialization
methods to process a Chimpanzee object instead of a Gorilla object,
what do you think the following prints?

```java
var chimpanzees = List.of(new Chimpanzee("Ham", 2, ’A’),
   new Chimpanzee("Enos", 3, ’B’));
File dataFile = new File("chimpanzee.ser");
System.out.println("Original: " + chimpanzees);

saveToFile(chimpanzees, dataFile);
var chimpanzeesFromDisk = readFromFile(dataFile);
System.out.println("From Disk: " + chimpanzeesFromDisk);
```

Think about it. Go on, we’ll wait.

Ready for the answer? Well, for starters, none of the instance members is
serialized to a file. The name and age variables are both marked
transient, while the type variable is static. We purposely accessed
the type variable using this to see whether you were paying attention.

Upon deserialization, none of the constructors in Chimpanzee is called.
Even the no-arg constructor that sets the values [name=Unknown,
age=12, type=Q, id=8] is ignored. The instance initializer that sets
age to 14 is also not executed.

In this case, the name variable is initialized to null since that’s the
default value for String in Java. Likewise, the age variable is initialized
to 0.

However, the superclass of Mammal is not Serializable so the default
constructor is called and id is set to 4. The program prints the following,
assuming the toString() method is implemented:

```text
Original: [[name=Ham, age=2, type=B, id=9, [name=Enos, age=3, type=B, id=9]

From Disk: [[name=null, age=0, type=B, id=4, [name=null, age=0, type=B, id=4]
```

What about the type variable? Since it’s static, it will display whatever
value was set last. If the data is serialized and deserialized within the
same execution, it will display B, since that was the last Chimpanzee we
created. On the other hand, if the program performs the deserialization
and print on startup, it will print C, since that is the value the class is
initialized with.

For the exam, make sure you understand that the constructor and any
instance initializations defined in the serialized class are ignored during
the deserialization process. Java only calls the constructor of the first non-
serializable parent class in the class hierarchy.

Finally, let’s add a subclass:

```java
public class BabyChimpanzee extends Chimpanzee {
   private static final long serialVersionUID = 3L;
   private String mother = "Mom";

   public BabyChimpanzee() { super(); }

   public BabyChimpanzee(String name, char type) {
      super(name, 0, type);
   }
   // Getters/Setters/toString() omitted
}
```

Notice that this subclass BabyChimpanzee is serializable because the
superclass Chimpanzee has implemented Serializable. We now have
an additional instance variable. The code to serialize and deserialize
remains the same. We can even still cast to Chimpanzee because this is a
subclass.

# 6. Interacting with Users

## 6.1 Printing Data to the User

Java includes two PrintStream instances for providing information to
the user: System.out and System.err. While System.out should be
old hat to you, System.err might be new to you. The syntax for calling
and using System.err is the same as for System.out, but it is used to
report errors to the user in a separate I/O stream from the regular output
information.

```java
try (var in = new FileInputStream("zoo.txt")) {
    System.out.println("Found file!");
} catch (FileNotFoundException e) {
    System.err.println("File not found!");
}
```
How do they differ in practice? In part, that depends on what is executing
the program. For example, if you are running from a command prompt,
they will likely print text in the same format. On the other hand, if you are
working in an integrated development environment (IDE), they might
print the System.err text in a different color. Finally, if the code is being
run on a server, the System.err stream might write to a different log file.

## 6.2 Reading Input as an I/O Stream

The System.in returns an InputStream and is used to retrieve text
input from the user. It is commonly wrapped with a BufferedReader via
an InputStreamReader to use the readLine() method.

```java
var reader = new BufferedReader(new
InputStreamReader(System.in));
String userInput = reader.readLine();
System.out.println("You entered: " + userInput);
```
When executed, this application first fetches text from the user until the
user presses the Enter key. It then outputs the text the user entered to the
screen.

## 6.3 Closing System Streams

You might have noticed that we never created or closed System.out,
System.err, and System.in when we used them. In fact, these are the
only I/O streams in the entire chapter that we did not use a try-with-
resources block on!

Because these are static objects, the System streams are shared by the
entire application. The JVM creates and opens them for us. They can be
used in a try-with-resources statement or by calling close(), although
closing them is not recommended. Closing the System streams makes them
permanently unavailable for all threads in the remainder of the program.

What do you think the following code snippet prints?

```java
try (var out = System.out) {}
System.out.println("Hello");
```
Nothing. It prints nothing. The methods of PrintStream do not throw
any checked exceptions and rely on the checkError() to report errors,
so they fail silently.

What about this example?

```java
try (var err = System.err) {}
System.err.println("Hello");
```

This one also prints nothing. Like System.out, System.err is a
PrintStream. Even if it did throw an exception, we’d have a hard time
seeing it since our I/O stream for reporting errors is closed! Closing
System.err is a particularly bad idea, since the stack traces from all
exceptions will be hidden.

Finally, what do you think this code snippet does?

```java
var reader = new BufferedReader(new InputStreamReader(System.in));
try (reader) {}
String data = reader.readLine(); // IOException
```
It prints an exception at runtime. Unlike the PrintStream class, most
InputStream implementations will throw an exception if you try to
operate on a closed I/O stream.

## 6.4 Acquiring Input with Console

The java.io.Console class is specifically designed to handle user
interactions. After all, System.in and System.out are just raw streams,
whereas Console is a class with numerous methods centered around user
input.

The Console class is a singleton because it is accessible only from a
factory method and only one instance of it is created by the JVM. For
example, if you come across code on the exam such as the following, it
does not compile, since the constructors are all private:

```java
Console c = new Console(); // DOES NOT COMPILE
```

The following snippet shows how to obtain a Console and use it to
retrieve user input:

```java

Console console = System.console();

if (console != null) {
    String userInput = console.readLine();
    console.writer().println("You entered: " + userInput);
    console.flush();
} else {
    System.err.println("Console not available");
} 

```

This program first retrieves an instance of the Console and verifies that it
is available, outputting a message to System.err if it is not. If it is
available, the program retrieves a line of input from the user and prints the
result. The flush() is to ensure the output gets written. As you might
have noticed, this example is similar to our earlier example of reading
user input with System.in and System.out.

## 6.5 Obtaining Underlying I/O Streams

The Console class includes access to two streams for reading and writing
data.

```java
public Reader reader()
public PrintWriter writer()
```

Accessing these classes is analogous to calling System.in and
System.out directly, although they use character streams rather than
byte streams. In this manner, they are more appropriate for handling text
data.

## 6.6 Formatting Console Data

In Chapter 4, you learned about the format() method on String; and in
Chapter 11, “Exceptions and Localization,” you worked with formatting
using locales. Conveniently, each print stream class includes a format()
method, which includes an overloaded version that takes a Locale to
combine both of these:

```java
// PrintStream
public PrintStream format(String format, Object… args)
public PrintStream format(Locale loc, String format, Object… args)

// PrintWriter
public PrintWriter format(String format, Object… args)
public PrintWriter format(Locale loc, String format, Object… args)
```

Let’s take a look at using multiple methods to print information for the
user:

```java
Console console = System.console();
if (console == null) {
   throw new RuntimeException("Console not available");
} else {
   console.writer().println("Welcome to Our Zoo!");
   console.format("It has %d animals and employs %d people", 391, 25);
   console.writer().println();
   console.printf("The zoo spans %5.1f acres", 128.91);
   console.flush();
}
```

Assuming the Console is available at runtime, it prints the following:

```text
Welcome to Our Zoo!
It has 391 animals and employs 25 people
The zoo spans 128.9 acres.
```

## 6.7 Reading Console Data

The Console class includes four methods for retrieving regular text data
from the user.

```java
public String readLine()
public String readLine(String fmt, Object… args)

public char[] readPassword()
public char[] readPassword(String fmt, Object… args)
```
Like using System.in with a BufferedReader, the Console
readLine() method reads input until the user presses the Enter key. The
overloaded version of readLine() displays a formatted message prompt
prior to requesting input.

The readPassword() methods are similar to the readLine() method,
with two important differences.

- The text the user types is not echoed back and displayed on the screen as they are typing. Note that the password is not encrypted.

- The data is returned as a char[] instead of a String.

The first feature improves security by not showing the password on the
screen if someone happens to be sitting next to you. The second feature
involves preventing passwords from entering the String pool.

# 7. Working with Advanced APIs

## 7.1 Manipulating Input Streams

All input stream classes include the following methods to manipulate the
order in which data is read from an I/O stream:

```java
// InputStream and Reader
public boolean markSupported()
public void mark(int readLimit)
public void reset() throws IOException
public long skip(long n) throws IOException
```

The mark() and reset() methods return an I/O stream to an earlier
position. Before calling either of these methods, you should call the
markSupported() method, which returns true only if mark() is
supported. The skip() method is pretty simple; it basically reads data
from the I/O stream and discards the contents.


### 7.1.1 Marking Data

Assume that we have an InputStream instance whose next values are
LION. Consider the following code snippet:

```java
public void readData(InputStream is) throws IOException
   System.out.print((char) is.read()); // L
   if (is.markSupported()) {
      is.mark(100); // Marks up to 100 bytes
      System.out.print((char) is.read()); // I
      System.out.print((char) is.read()); // OI 
      is.reset(); // Resets stream to position before
    }
    System.out.print((char) is.read()); // I
    System.out.print((char) is.read()); // O
    System.out.print((char) is.read()); // N
}
```

The code snippet will output LIOION if mark() is supported and LION
otherwise. It’s a good practice to organize your read() operations so that
the I/O stream ends up at the same position regardless of whether mark()
is supported.

What about the value of 100 that we passed to the mark() method? This
value is called the readLimit. It instructs the I/O stream that we expect
to call reset() after at most 100 bytes. If our program calls reset()
after reading more than 100 bytes from calling mark(100), it may throw
an exception, depending on the I/O stream class.


### 7.1.2 Skipping Data

Assume that we have an InputStream instance whose next values are
TIGERS. Consider the following code snippet:

```java
System.out.print ((char)is.read()); // T
is.skip(2); // Skips I and G
is.read(); // Reads E but doesn't output it
System.out.print((char)is.read()); // R
System.out.print((char)is.read()); // S
```

This code prints TRS at runtime. We skipped two characters, I and G. We
also read E but didn’t use it anywhere, so it behaved like calling skip(1).
The return parameter of skip() tells us how many values were skipped.

For example, if we are near the end of the I/O stream and call
skip(1000), the return value might be 20, indicating that the end of the
I/O stream was reached after 20 values were skipped. Using the return
value of skip() is important if you need to keep track of where you are
in an I/O stream and how many bytes have been processed.

## 7.2 Discovering File Attributes
### 7.2.1 Checking for Symbolic Links

Earlier, we saw that the Files class has methods called isDirectory()
and isRegularFile(), which are similar to the isDirectory() and
isFile() methods on File. While the File object can’t tell you if a
reference is a symbolic link, the isSymbolicLink() method on Files
can.

It is possible for isDirectory() or isRegularFile() to return true
for a symbolic link, as long as the link resolves to a directory or regular
file, respectively. Let’s take a look at some sample code:

```java
System.out.print(Files.isDirectory(Path.of("/canine/fur.jpg")));
System.out.print(Files.isSymbolicLink(Path.of("/canine/coyote")));
System.out.print(Files.isRegularFile(Path.of("/canine/types.txt")));
```

The first example prints true if fur.jpg is a directory or a symbolic link
to a directory and false otherwise. The second example prints true if /
canine/coyote is a symbolic link, regardless of whether the file or
directory it points to exists. The third example prints true if types.txt
points to a regular file or a symbolic link that points to a regular file.


### 7.2.2 Checking File Accessibility

In many file systems, it is possible to set a boolean attribute to a file that
marks it hidden, readable, or executable. The Files class includes
methods that expose this information: isHidden(), isReadable(),
isWriteable(), and isExecutable().

A hidden file can’t normally be viewed when listing the contents of a
directory. The readable, writable, and executable flags are important in
file systems where the filename can be viewed, but the user may not have
permission to open the file’s contents, modify the file, or run the file as a
program, respectively.

Here we present an example of each method:

```java
System.out.print(Files.isHidden(Path.of("/walrus.txt")));
System.out.print(Files.isReadable(Path.of("/seal/baby.png")));
System.out.print(Files.isWritable(Path.of("dolphin.txt")));
System.out.print(Files.isExecutable(Path.of("whale.png")));
```

If the walrus.txt file exists and is hidden within the file system, the first
example prints true. The second example prints true if the baby.png
file exists and its contents are readable. The third example prints true if
the dolphin.txt file can be modified. Finally, the last example prints
true if the file can be executed within the operating system. Note that the
file extension does not necessarily determine whether a file is executable.
For example, an image file that ends in .png could be marked executable
in some file systems.

With the exception of the isHidden() method, these methods do not
declare any checked exceptions and return false if the file does not exist.

## 7.3 Improving Attribute Access

Up until now, we have been accessing individual file attributes with
multiple method calls. While this is functionally correct, there is often a
cost each time one of these methods is called. Put simply, it is far more
efficient to ask the file system for all of the attributes at once rather than
performing multiple round trips to the file system. Furthermore, some
attributes are file system–specific and cannot be easily generalized for all
file systems.

NIO.2 addresses both of these concerns by allowing you to construct
views for various file systems with a single method call. A view is a group
of related attributes for a particular file system type. That’s not to say that
the earlier attribute methods that we just finished discussing do not have
their uses. If you need to read only one attribute of a file or directory,
requesting a view is unnecessary.

### 7.3.1 Understanding Attribute and View Types

NIO.2 includes two methods for working with attributes in a single
method call: a read-only attributes method and an updatable view method.
For each method, you need to provide a file system type object, which
tells the NIO.2 method which type of view you are requesting. By
updatable view, we mean that we can both read and write attributes with
the same object.

Table lists the commonly used attributes and view types. For the
exam, you only need to know about the basic file attribute types. The
other views are for managing operating system–specific information.

**The attributes and view types**
| Attributes interface | View interface | Description |
|---------------------|---------------|-------------|
| BasicFileAttributes | BasicFileAttributeView | Basic set of<br>attributes<br>supported by all<br>file systems |
| DosFileAttributes | DosFileAttributeView | Basic set of<br>attributes along<br>with those<br>supported by<br>DOS/Windows-<br>based systems |
| PosixFileAttributes | PosixFileAttributeView | Basic set of<br>attributes along<br>with those<br>supported by<br>POSIX systems,<br>such as Unix,<br>Linux, Mac, etc. |

### 7.3.2 Retrieving Attributes

The Files class includes the following method to read attributes of a
class in a read-only capacity:

```java
public static <A extends BasicFileAttributes> A readAttributes(
   Path path,
   Class<A> type,
   LinkOption… options) throws IOException
```

Applying it requires specifying the Path and
BasicFileAttributes.class parameters.

```java
var path = Path.of("/turtles/sea.txt");
BasicFileAttributes data = Files.readAttributes(path, BasicFileAttributes.class);

System.out.println("Is a directory? " + data.isDirectory());
System.out.println("Is a regular file? " + data.isRegularFile());
System.out.println("Is a symbolic link? " + data.isSymbolicLink());
System.out.println("Size (in bytes): " + data.size());
System.out.println("Last modified: " + data.lastModifiedTime());

```

The BasicFileAttributes class includes many values with the same
name as the attribute methods in the Files class. The advantage of using
this method, though, is that all of the attributes are retrieved at once for
some operating systems.


### 7.3.3 Modifying Attributes

The following Files method returns an updatable view:

```java
public static <V extends FileAttributeView> V getFileAttributeView(
   Path path,
   Class<V> type,
   LinkOption… options)
```

We can use the updatable view to increment a file’s last modified date/
time value by 10,000 milliseconds, or 10 seconds.

```java
// Read file attributes
var path = Path.of("/turtles/sea.txt");
BasicFileAttributeView view = Files.getFileAttributeView(path,
BasicFileAttributeView.class);
BasicFileAttributes attributes = view.readAttributes();

// Modify file last modified time
FileTime lastModifiedTime = FileTime.fromMillis(
attributes.lastModifiedTime().toMillis() + 10_000);
view.setTimes(lastModifiedTime, null, null);
```

After the updatable view is retrieved, we need to call readAttributes()
on the view to obtain the file metadata. From there, we create a new
FileTime value and set it using the setTimes() method:

```java
// BasicFileAttributeView instance method
public void setTimes(FileTime lastModifiedTime,
FileTime lastAccessTime, FileTime createTime)
```

This method allows us to pass null for any date/time value that we do not
want to modify. In our sample code, only the last modified date/time is
changed.


## 7.4 Traversing a Directory Tree

While the Files.list() method is useful, it traverses the contents of
only a single directory. What if we want to visit all of the paths within a
directory tree? Before we proceed, we need to review some basic
concepts about file systems. Remember that a directory is organized in a
hierarchical manner. For example, a directory can contain files and other
directories, which can in turn contain other files and directories. Every
record in a file system has exactly one parent, with the exception of the
root directory, which sits atop everything.

A file system is commonly visualized as a tree with a single root node and
many branches and leaves. In this model, a directory is a branch or
internal node, and a file is a leaf node.

A common task in a file system is to iterate over the descendants of a
path, either recording information about them or, more commonly,
filtering them for a specific set of files. For example, you may want to
search a folder and print a list of all of the .java files. Furthermore, file
systems store file records in a hierarchical manner. Generally speaking, if
you want to search for a file, you have to start with a parent directory,
read its child elements, then read their children, and so on.

Traversing a directory, also referred to as walking a directory tree, is the
process by which you start with a parent directory and iterate over all of
its descendants until some condition is met or there are no more elements
over which to iterate. For example, if we’re searching for a single file, we
can end the search when the file is found or we’ve checked all files and
come up empty. The starting path is usually a specific directory; after all,
it would be time-consuming to search the entire file system on every
request!

### 7.4.1 Selecting a Search Strategy

Two common strategies are associated with walking a directory tree: a
depth-first search and a breadth-first search. A depth-first search traverses
the structure from the root to an arbitrary leaf and then navigates back up
toward the root, traversing fully any paths it skipped along the way. The
search depth is the distance from the root to current node. To prevent
endless searching, Java includes a search depth that is used to limit how
many levels (or hops) from the root the search is allowed to go.

Alternatively, a breadth-first search starts at the root and processes all
elements of each particular depth before proceeding to the next depth
level. The results are ordered by depth, with all nodes at depth 1 read
before all nodes at depth 2, and so on. While a breadth-first search tends
to be balanced and predictable, it also requires more memory since a list
of visited nodes must be maintained.

For the exam, you don’t have to understand the details of each search
strategy that Java employs; you just need to be aware that the NIO.2
Stream API methods use depth-first searching with a depth limit, which
can be optionally changed.

### 7.4.2 Walking a Directory

That’s enough background information; let’s get to more Stream API
methods. The Files class includes two methods for walking the directory
tree using a depth-first search.

```java
public static Stream<Path> walk(Path start, FileVisitOption… options) throws IOException
public static Stream<Path> walk(Path start, int maxDepth, FileVisitOption… options) throws IOException
```

Like our other stream methods, walk() uses lazy evaluation and
evaluates a Path only as it gets to it. This means that even if the directory
tree includes hundreds or thousands of files, the memory required to
process a directory tree is low. The first walk() method relies on a
default maximum depth of Integer.MAX_VALUE, while the overloaded
version allows the user to set a maximum depth. This is useful in cases
where the file system might be large and we know the information we are
looking for is near the root.

Rather than just printing the contents of a directory tree, we can again do
something more interesting. The following getPathSize() method
walks a directory tree and returns the total size of all the files in the
directory:

```java
private long getSize(Path p) {
   try {
      return Files.size(p);
   } catch (IOException e) {
      throw new UncheckedIOException(e);
   } 
}
public long getPathSize(Path source) throws IOException{
   try (var s = Files.walk(source)) {
      return s.parallel()
         .filter(p -> !Files.isDirectory(p))
         .mapToLong(this::getSize)
         .sum();
    }
}
```

The getSize() helper method is needed because Files.size()
declares IOException, and we’d rather not put a try/catch block inside
a lambda expression. Instead, we wrap it in the unchecked exception class
UncheckedIOException. We can print the data using the format()
method:

```java
var size = getPathSize(Path.of("/fox/data"));
System.out.format("Total Size: %.2f megabytes", (size/1000000.0));
```
Depending on the directory you run this on, it will print something like
this:
```text
Total Size: 15.30 megabytes
```

### 7.4.3 Applying a Depth Limit

Let’s say our directory tree is quite deep, so we apply a depth limit by
changing one line of code in our getPathSize() method.

```java
try (var s = Files.walk(source, 5)) {
```

This new version checks for files only within five steps of the starting
node. A depth value of 0 indicates the current path itself. Since the
method calculates values only on files, you’d have to set a depth limit of
at least 1 to get a nonzero result when this method is applied to a directory
tree.

### 7.4.4 Avoiding Circular Paths

Many of our earlier NIO.2 methods traverse symbolic links by default,
with a NOFOLLOW_LINKS used to disable this behavior. The walk()
method is different in that it does not follow symbolic links by default and
requires the FOLLOW_LINKS option to be enabled. We can alter our
getPathSize() method to enable following symbolic links by adding
the FileVisitOption:

```java
try (var s = Files.walk(source, FileVisitOption.FOLLOW_LINKS)) {
```
When traversing a directory tree, your program needs to be careful of
symbolic links, if enabled. For example, if our process comes across a
symbolic link that points to the root directory of the file system, every file
in the system will be searched!

Worse yet, a symbolic link could lead to a cycle in which a path is visited
repeatedly. A cycle is an infinite circular dependency in which an entry in
a directory tree points to one of its ancestor directories. Let’s say we had a
directory tree as shown in Figure 14.6 with the symbolic link /birds/
robin/allBirds that points to /birds.

<img width="762" height="466" alt="Captura de tela 2026-06-28 162714" src="https://github.com/user-attachments/assets/f1637b51-6cb4-46cb-b225-fff6e59a1b53" />


### 7.4.5 Searching a Directory

In the previous example, we applied a filter to the Stream<Path> object
to filter the results, although there is a more convenient method.

```java
public static Stream<Path> find(Path start, int maxDepth,
BiPredicate<Path, BasicFileAttributes> matcher,
FileVisitOption… options) throws IOException
```

The find() method behaves in a similar manner as the walk() method,
except that it takes a BiPredicate to filter the data. It also requires a
depth limit to be set. Like walk(), find() also supports the
FOLLOW_LINK option.

The two parameters of the BiPredicate are a Path object and a
BasicFileAttributes object, which you saw earlier in the chapter. In
this manner, Java automatically retrieves the basic file information for
you, allowing you to write complex lambda expressions that have direct
access to this object. We illustrate this with the following example:

```java
var path = Path.of("/bigcats");
long minSize = 1_000;
try (var s = Files.find(path, 10, (p, a) -> a.isRegularFile()
   && p.toString().endsWith(".java")
     && a.size() > minSize)) {
        s.forEach(System.out::println);
}
```

This example searches a directory tree and prints all .java files with a
size of at least 1,000 bytes, using a depth limit of 10. While we could
have accomplished this using the walk() method along with a call to
readAttributes(), this implementation is a lot shorter and more
convenient than those would have been. We also don’t have to worry
about any methods within the lambda expression declaring a checked
exception, as we saw in the getPathSize() example.

---

Practice Set 1 04, 38, 39, 41, 57,

Practice Set 2: 07, 10, 15, 19, 23, 36, 44, 51, 60







