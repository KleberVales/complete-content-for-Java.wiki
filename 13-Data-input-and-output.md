# Files and Directories

### Creating a Path

# File and Path

### CRUD

# I/O Streams

# Reading and Writing Files

# Serializing Data

# Interacting with Users

# Working with Advanced APIs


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

### CHARACTERS streams

**Reading operations**

- Reader

Tipo | Leitura 1-byte/char | Batch reading (buffer)
-- | -- | --
Reader | int read() | int read(char[] cbuf, int off, int len)

- FileReader
- BufferedReader

**Writing operations**

- Writer

Tipo | Leitura 1-byte/char | Batch reading (buffer)
-- | -- | --
Writer | void write(int c) | void write(char[] cbuf, int off, int len)

- FileWriter
- BufferedWriter
- PrintWriter

# Serializing Data

# Interacting with Users

# Working with Advanced APIs

