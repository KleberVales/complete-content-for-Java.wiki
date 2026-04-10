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

Classe | Método principal | Tipo de dado
-- | -- | --
InputStream | int read() | bytes
OutputStream | void write(int b) | bytes




# Serializing Data

# Interacting with Users

# Working with Advanced APIs

