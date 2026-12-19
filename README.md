# Mini GNU C Library

![Language: x86-64 Assembly](https://img.shields.io/badge/language-x86--64%20assembly-555555)
![Assembler: NASM](https://img.shields.io/badge/assembler-NASM-1d4ed8)
![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue)

A small reimplementation of twelve memory and string functions of the GNU C Library, written in x86-64 assembly with NASM and built as a shared library, `libasm.so`, that can replace the glibc versions in a program.

## Implemented functions

| Function | Prototype | Source |
| -------- | --------- | ------ |
| [memcpy(3)](https://man7.org/linux/man-pages/man3/memcpy.3.html) | `void *memcpy(void *dest, const void *src, size_t n);` | [`memcpy.S`](memcpy.S) |
| [memmove(3)](https://man7.org/linux/man-pages/man3/memmove.3.html) | `void *memmove(void *dest, const void *src, size_t n);` | [`memmove.S`](memmove.S) |
| [memset(3)](https://man7.org/linux/man-pages/man3/memset.3.html) | `void *memset(void *s, int c, size_t n);` | [`memset.S`](memset.S) |
| [rindex(3)](https://man7.org/linux/man-pages/man3/rindex.3.html) | `char *rindex(const char *s, int c);` | [`rindex.S`](rindex.S) |
| [strcasecmp(3)](https://man7.org/linux/man-pages/man3/strcasecmp.3.html) | `int strcasecmp(const char *s1, const char *s2);` | [`strcasecmp.S`](strcasecmp.S) |
| [strchr(3)](https://man7.org/linux/man-pages/man3/strchr.3.html) | `char *strchr(const char *s, int c);` | [`strchr.S`](strchr.S) |
| [strcmp(3)](https://man7.org/linux/man-pages/man3/strcmp.3.html) | `int strcmp(const char *s1, const char *s2);` | [`strcmp.S`](strcmp.S) |
| [strcspn(3)](https://man7.org/linux/man-pages/man3/strcspn.3.html) | `size_t strcspn(const char *s, const char *reject);` | [`strcspn.S`](strcspn.S) |
| [strlen(3)](https://man7.org/linux/man-pages/man3/strlen.3.html) | `size_t strlen(const char *s);` | [`strlen.S`](strlen.S) |
| [strncmp(3)](https://man7.org/linux/man-pages/man3/strncmp.3.html) | `int strncmp(const char *s1, const char *s2, size_t n);` | [`strncmp.S`](strncmp.S) |
| [strpbrk(3)](https://man7.org/linux/man-pages/man3/strpbrk.3.html) | `char *strpbrk(const char *s, const char *accept);` | [`strpbrk.S`](strpbrk.S) |
| [strstr(3)](https://man7.org/linux/man-pages/man3/strstr.3.html) | `char *strstr(const char *haystack, const char *needle);` | [`strstr.S`](strstr.S) |

## How it works

- **Target.** 64-bit x86 Linux. Every source file starts with `[BITS 64]` and is assembled with `nasm -f elf64`. The files use the `.S` extension but contain NASM (Intel syntax) code, not GNU `as` code.
- **Calling convention.** The functions follow the System V AMD64 ABI used by GCC on Linux: arguments arrive in `rdi`, `rsi` and `rdx`, the result is returned in `rax`, and each function sets up a standard `rbp` stack frame.
- **Exported symbols.** Each function is declared with `global <name>:function`, so it is exported as an ELF function symbol with the same name as its glibc counterpart.
- **Shared library.** The object files are linked with `gcc -shared` into `libasm.so`. Functions built on other functions call them through the PLT (`call ... wrt ..plt`), which keeps the library position independent:
  - `strcasecmp` lowercases its arguments, then calls `strcmp`;
  - `strstr` uses `strlen` and `strncmp`;
  - `strcspn` and `strpbrk` compare one character at a time with `strncmp`;
  - `rindex` uses `strlen` and scans the string backwards;
  - `memmove` copies the source into a temporary buffer from `malloc` with `memcpy`, copies it to the destination, then releases it with `free`.

## Requirements

- Linux on x86-64
- [NASM](https://www.nasm.us/)
- GCC (used as the linker) and GNU Make

On Debian or Ubuntu:

```bash
sudo apt-get install nasm gcc make
```

## Build

```bash
make all
```

This assembles each `.S` file into an object file and links them into `libasm.so`. Other targets: `make clean` (object files), `make fclean` (objects and library) and `make re` (full rebuild).

## Usage

Because the symbols have the same names as in glibc, a program uses these implementations as soon as `libasm.so` comes before the C library in the dynamic linker's search order.

**Link against the library.** Compile your program with `-fno-builtin` so that GCC emits real calls instead of inlining its own versions of these functions:

```bash
gcc -fno-builtin -o my_program my_program.c -L. -lasm
LD_LIBRARY_PATH=. ./my_program
```

**Preload it into an existing program.** `LD_PRELOAD` makes the dynamic linker resolve these functions from `libasm.so` first:

```bash
LD_PRELOAD=./libasm.so ./my_program
```

Preloading affects every call made by the program and by the libraries it loads, so it is best kept for small test programs.

## Project structure

```text
.
├── memcpy.S      memmove.S     memset.S
├── rindex.S      strcasecmp.S  strchr.S
├── strcmp.S      strcspn.S     strlen.S
├── strncmp.S     strpbrk.S     strstr.S
└── Makefile      Builds libasm.so
```

## License

Distributed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0). See [`LICENSE`](LICENSE) for more information.
