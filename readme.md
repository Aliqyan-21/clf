# My Personal clang-format config file

This repository contains my master `.clang-format` configuration used across all my personal C++ projects, from now on.

## Install

```bash
curl -o .clang-format https://raw.githubusercontent.com/aliqyan-21/clf/main/.clang-format
```

## Key Style Features

### 1. Vertical Alignment

Assignments, declarations, and macros are aligned to create a table-like structure. This is especially helpful for opcode tables or hardware registers.

```cpp
#define MEM_START 0x200
#define FONT_BASE 0x050
#define ROM_LIMIT 0xFFF
```

### 2. Modern Bracing

Braces are always attached and mandatory. Even single line if statements get them! Because I'm a person hurt by GDB "one line skips."
If I can't see the debugger jump twice on that line, I don't trust the logic. iykyk.

```cpp
if (is_running) { execute_cycle(); }
```

### 3. Pointer & Reference Alignment

Pointers and references align to the **right** (variable side).

```cpp
uint8_t *memory_ptr;
CPU &ref;
```

### 4. Conservative Wrapping

A strict **80-column limit** is enforced. If a line exceeds this, it wraps with a 2-space continuation indent, ensuring code remains readable on all devices.
