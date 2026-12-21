<h1 align="center"> 📚 get_next_line </h1>

<p align="center"> A 42 Common Core project focused on developing a function that reads a file descriptor line by line, deepening the understanding of file I/O, buffer management and dynamic memory allocation in C. </p>

---

<h2>🎯 Project Objective</h2>

Implement a function called `get_next_line` that reads and returns one line from a file descriptor per function call, continuing until the end of the file is reached.

The function must efficiently manage memory, preserve unread data between calls and support consecutive reads without losing track of the remaining content.

The project focuses on:
* Reading files line by line using the `read()`system call.
* Managing dynamically allocated memory and buffers.
* Handling multiple file descriptors.
* Preserving unread data between function calls.
* Processing strings and newline characters.
* Building a reliable and memory-efficient reading mechanism.

---

<h2> 🧠 How It Works</h2>

### 📄`ft_get_next_line`
* Main function responsible for coordinating the line-reading process.
* Calls `read_file` to retrieve data from the file descriptor.
* Uses `ft_line` to extract the current line from the buffer.
* Calls `ft_next` to preserve the remaining content for the next function call.
* Returns one line at a time until the end of the file is reached.

### 📥`read_file`
* Reads data from the file descriptor in chunks of `BUFFER_SIZE`.
* Appends newly read data to the existing buffer.
* Continues reading until a newline character or the end of the file is reached.
* Manages dynamic memory allocation and handles reading errors.

### ✂️`ft_line`
* Extracts the current line from the buffer without modifying the remaining content.
* Identifies the newline character or the end of the string.
* Allocates memory for the extracted line.
* Returns the current line as a separate string.

### 🔄`ft_next`
* Extracts the remaining content after the current line.
* Preserves unread data for the next `get_next_line` call.
* Updates the buffer to point to the remaining content.
* Frees the memory associated with the previous buffer when appropriate.

---

<h2>🧠 Concepts & Skills</h2>


* File I/O and the `read()` system call
* Dynamic memory allocation and memory management
* Buffer handling and data preservation
* String manipulation and newline processing
* Multiple file descriptor management
* Static variables and persistent state
* Pointer manipulation and memory ownership
* Error handling and resource management
* Efficient data processing in C

---

<h2>🛠️ Technologies & Tools</h2>
<p align="left">   <img src="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c" />   <img src="https://img.shields.io/badge/Makefile-333333?style=for-the-badge" />   <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />   <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" /> </p>

## Key Takeaways
The get_next_line project strengthened my understanding of file handling, buffer management and dynamic memory allocation in C.

It also introduced the challenges of maintaining persistent state between function calls, handling multiple file descriptors and ensuring that allocated memory is properly managed throughout the reading process.
