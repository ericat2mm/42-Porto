<h1 align="center"> 📚ft_printf </h1>

<p align="center"> A reimplementation of a standard C library function, designed to handle formatted output, interpret format specifiers and process variadic arguments. </p>

---

## 🎯 Project Objective

Develop a custom version of `printf` capable of printing formatted strings to standard output while reproducing the core behaviour of the original function.

The project focuses on:
* Recreating the behaviour of the standard `printf` function.
* Handling variadic arguments using **stdarg.h**. 
* Supporting multiple data types, including characters, strings, integers and pointers.
* Implementing hexadecimal and decimal number conversions.
* Developing robust, modular and reusable C code.
* Understanding formatted output and low-level data handling.
---

## 🧠 How It Works

### 🔧 `ft_printf`
* Receives a format string followed by additional variadic arguments.
* Iterates through the format string character by character.
* Prints regular characters directly to standard output.
* Detects `%` format specifiers and delegates their processing to `ft_print_type`.
* Tracks and returns the total number of characters printed.

### 🎯 `ft_print_type`
* Identifies the format specifier, such as `%d`, `%s` or `%x`.
* Retrieves the corresponding argument from the variadic argument list using `va_list`.
* Calls the appropriate function to handle and print the value.
* Returns the number of characters printed for each conversion.

### 🔢 `ft_print_base`
* Converts and prints integers using different numerical bases, such as decimal and hexadecimal.
* Uses recursion to extract and print digits in the correct order.
* Handles numerical conversion and character counting.
* Provides a reusable approach to printing numbers in different formats.

### 🧭 `ft_print_ptr`
* Handles pointer address formatting.
* Converts pointer values into hexadecimal representation.
* Adds the `0x` prefix required to pointer output.
* Returns the total number of characters printed.

---

## 📚 Supported Format Specifiers

| Specifier     | Description                                          |
|---------------|------------------------------------------------------|
| `%c`          | Prints a single character                            |
| `%s`          | Print a string (char *)                              |
| `%p`          | Prints a pointer address (void *) in hexadecimal     |
| `%d`          | Prints a signed decimal integer (int)                |
| `%i`          | Prints a signed integer                              |
| `%u`          | Prints an unsigned decimal integer                   |
| `%x`          | Prints an unsigned integer in lowercase hexadecimal  |
| `%X`          | Prints an unsigned integer in uppercase hexadecimal  |
| `%%`          | Prints a literal percentage symbol                   |


## 🧠 Concepts & Skills
* Variadic functions and argument handling with stdarg.h
* String parsing and format specifier interpretation
* Integer conversion and numerical bases
* Recursion and modular programming
* Standard output and character counting
* Pointers and data type handling
* Function decomposition and code reusability
* Reimplementation of standard library functionality

## 🛠️ Technologies & Tools

<p align="left">   <img src="https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c" />   <img src="https://img.shields.io/badge/Makefile-333333?style=for-the-badge" />   <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />   <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" /> </p>

## Key Takeaways

The ft_printf project strengthened my understanding of variadic functions, formatted output and low-level data processing in C.

It also reinforced the importance of modular code design, reusable functions, recursion and careful handling of different data types while recreating existing library behavior.
