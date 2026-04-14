# 🧾 ft_printf

## 📌 Overview

`ft_printf` is a custom implementation of the standard C `printf` function, built as a static library (`libftprintf.a`).  

The goal of this project is to recreate formatted output functionality using **variadic arguments**, while carefully handling different data types and format specifiers.  

Unlike the original `printf`, this version does **not use internal buffering**, focusing instead on direct, controlled output via `write()`.  

---

## ⚙️ Build

### 📦 Compile the library

```bash
make
```

This generates:  

```text
libftprintf.a
```

### 🧹 Clean object files

```bash
make clean
```

### 🧼 Full clean

```bash
make fclean
```

### 🔁 Rebuild

```bash
make re
```

---

## 🧠 Core Concept

`ft_printf` works by parsing a format string and replacing format specifiers with corresponding arguments passed through a **variadic argument list**.  

It relies on:  

* `va_start`
* `va_arg`
* `va_copy`
* `va_end`

---

## 🧩 Supported Conversions

The implementation supports the following format specifiers:  

| Specifier | Description                  |
| --------- | ---------------------------- |
| `%c`      | Single character             |
| `%s`      | String                       |
| `%p`      | Pointer address (hex format) |
| `%d`      | Signed decimal integer       |
| `%i`      | Integer                      |
| `%u`      | Unsigned decimal             |
| `%x`      | Hexadecimal (lowercase)      |
| `%X`      | Hexadecimal (uppercase)      |
| `%%`      | Literal percent sign         |

---

## 🔧 Internal Design

### 📌 Parsing Flow

1. Iterate through format string  
2. Detect `%` symbols  
3. Match next character with supported specifier  
4. Dispatch to corresponding handler function  
5. Write output using `write()`  

---

## ⚠️ Constraints

* ❌ No use of standard `printf`  
* ❌ No buffering system (unlike libc implementation)  
* ❌ Must rely only on allowed system functions  
* ✅ Must handle all edge cases (NULL strings, INT_MIN, etc.)  
* ✅ Must be memory safe (no leaks)  

---

## 🧪 Testing

### Basic usage example:

```c
ft_printf("Hello %s, number = %d\n", "world", 42);
```

### Compile test:

```bash
cc main.c libftprintf.a
```

---

## 📬 Contact

GitHub: [https://github.com/wanyingcodes](https://github.com/wanyingcodes)  
