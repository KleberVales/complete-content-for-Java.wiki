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

<br>
<br> <br> <br> <br> <br> <br> <br> <br> <br>

---

<br>
<br> <br> <br> <br> <br> <br> <br> <br> <br>

# Files and Directories

### Creating a Path

# File and Path

### CRUD

# I/O Streams

### Byte Hierarchy

🔽 **Base class:**

- InputStream → read bytes
- OutputStream → write bytes

🔼 **Main subclasses:**

- InputStream

    - FileInputStream
    - BufferedInputStream
    - ObjectInputStream

- OutputStream

    - FileOutputStream
    - BufferedOutputStream
    - ObjectOutputStream
    - PrintStream

### Hierarchy for CHARACTERS

🔽 **Base class:**

- Reader → reads characters
- Writer → writes characters

🔼 **Main subclasses:**

- Reader

    - FileReader
    - BufferedReader

- Writer

    - FileWriter
    - BufferedWriter
    - PrintWriter

### Bridge between bytes and characters

There are classes that perform conversions:

- InputStreamReader (bytes → caracteres)
- OutputStreamWriter (caracteres → bytes)

# Reading and Writing Files

### Byte streams

**Input Operation**

- InputStream

Tipo | Leitura 1-byte/char | Batch reading (buffer)
-- | -- | --
InputStream | int read() | int read(byte[] b, int off, int len)

- FileInputStream
- BufferedInputStream
- ObjectInputStream

**Output operation**

- OutputStream

Tipo | Leitura 1-byte/char | Batch reading (buffer)
-- | -- | --
OutputStream | void write(int b) | void write(byte[] b, int off, int len)

- FileOutputStream
- BufferedOutputStream
- ObjectOutputStream
- PrintStream

### Character streams

**Reading operations**

- Reader

Tipo | Leitura 1-byte/char | Batch reading (buffer)
-- | -- | --
Reader | int read() | int read(char[] cbuf, int off, int len)

- FileReader
- BufferedReader

```java

public String readLine() throws IOException

```

**Writing operations**

- Writer

Tipo | Leitura 1-byte/char | Batch reading (buffer)
-- | -- | --
Writer | void write(int c) | void write(char[] cbuf, int off, int len)

- FileWriter
- BufferedWriter

```java

public void newLine() throws IOException

```
- PrintWriter

```java

public void println(String x)    // para String
public void println()             // linha vazia
public void println(int x)        // para int
public void println(double x)     // para double
public void println(Object x)     // para qualquer objeto (chama toString())

```

### Files

**1. Read/write the entire file at once.**

Three main methods for reading the entire file at once:

Método | Lê como | Retorno | Escreve com
-- | -- | -- | --
Files.readString(Path) | String | String | Files.writeString(Path, String)
Files.readAllBytes(Path) | byte array | byte[] | Files.write(Path, byte[])
Files.readAllLines(Path) | linhas | List<String> | Files.write(Path, List<String>)

**2. Warning: memory problem**

- ⚠️ These methods load the entire file into memory.
- This may cause an OutOfMemoryError for very large files.

**3. Lazy reading with Files.lines()**

```java

try (Stream<String> s = Files.lines(path)) {
    s.forEach(System.out::println);
}

```

**4. Advanced processing with Stream API**

```java

try (var s = Files.lines(path)) {
    s.filter(f -> f.startsWith("WARN:"))
     .map(f -> f.substring(5))
     .forEach(System.out::println);
}

```

**5. Files convenience methods**

The Files class provides two methods for obtaining traditional I/O streams:

Method | Returns | Description
-- | -- | --
Files.newBufferedReader(Path) | BufferedReader | Read a file using BufferedReader
Files.newBufferedWriter(Path) | BufferedWriter | Write to a file using BufferedWriter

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
### Formatting Console Data
### Reading Console Data

# Working with Advanced APIs

---

Practice Set 1 04, 38, 39, 41, 57,

Practice Set 2: 07, 10, 15, 19, 23, 36, 44, 51, 60







