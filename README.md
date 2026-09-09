# Hotcode Reload

A lightweight C library for hot-reloading shared libraries at runtime, enabling you to modify code without restarting your application.


Hotcode Reload is a minimal hot-reloading system for C applications using dynamic library loading (`dlopen`/`dlsym`). It allows you to reload shared objects (`.so` files) while your program is running, making it ideal for rapid development cycles, game development, and any scenario where quick iteration is valuable.

The library provides:
- Dynamic library loading and unloading
- Support for basic types (integers, floats, strings, bytes)
- Struct reloading capabilities

## Why You Need It

- **Faster Development**: See changes immediately without restarting your application
- **State Preservation**: Maintain application state while reloading code
- **Rapid Prototyping**: Test changes in real-time during development
- **Game Development**: Modify game logic, physics, or AI without restarting the game engine
- **Server Applications**: Update business logic without taking services offline

## Installation

### Prerequisites

- GCC
- Linux
- Make

### Building

```bash
make
```

This will compile:
- `Hotreload` - The main executable
- `shared.so` - Example shared library

### Cleaning Build Artifacts

```bash
make clean
```

## Usage


```bash
make run
```

This will:
1. Load `shared.so` containing a variable `val`
2. Print the value every second
3. Reload the library each iteration
4. Update the symbol reference

### Modifying the Example

While the program is running, you can modify `shared.c`:

```c
#include <stdio.h>

int val = 42;  // Change this value
void print_val() { printf("val : %d\n", val); }
```

Then recompile the shared library:

```bash
gcc -fPIC -shared -O2 -Wall -Wextra -pedantic -std=c2x -g shared.c -o shared.so
```

The running program will automatically pick up the new value on the next reload cycle.

### API Reference

```c
i8 init_handle(char *file);
```
Initializes the hot-reload system with the specified shared library file.

#### Updating

```c
i8 update_handle(void);
```
Reloads the shared library, picking up any changes made since the last load.

#### Cleanup

```c
void clean_handle(void);
```
Closes the library handle and cleans up resources.

#### Reloading Variables

The library provides macros for type-safe variable reloading:

```c
RELOAD(variable_name, new_value);
```

Supported types:
- `f32`, `f64` - Floating point numbers
- `i32`, `i64`, `int` - Integers
- `char *`, `i8 *`, `s8 *` - Strings
- `byte`, `char`, `signed char` - Bytes

#### Manual Reloading Functions

```c
void reload_float(char *symbol_name, f64 value);
void reload_int(char *symbol_name, i64 value);
void reload_string(char *symbol_name, char *value);
void reload_byte(char *symbol_name, byte value);
void reload_struct(char *symbol_name, void *data, size_t size);
```

#### Symbol Refreshing

```c
void reload_sym(char *symbol_name);
```
Refreshes a symbol reference after reloading the library.

## Examples

### Example 1: Reloading a Configuration Variable

```c
#include "Hotreload.h"

int main() {
    init_handle("./config.so");
    
    while (1) {
        // Reload the library
        update_handle();
        
        // Update the symbol reference
        reload_sym("max_connections");
        
        // Use the reloaded value
        printf("Max connections: %d\n", max_connections);
        
        sleep(1);
    }
    
    clean_handle();
    return 0;
}
```

### Example 2: Using the RELOAD Macro

```c
#include "Hotreload.h"

int main() {
    init_handle("./game_logic.so");
    
    while (1) {
        // Reload and update in one step
        RELOAD(player_speed, 5.5f);
        RELOAD(gravity, 9.8f);
        
        // Game loop continues...
        sleep(1);
    }
    
    clean_handle();
    return 0;
}
```

## Project Structure

```
Hotcode-Reloader/
├── Hotreload.h      # Header file with type definitions and macros
├── Hotreload.c      # Main implementation
├── shared.h         # Example shared library header
├── shared.c         # Example shared library implementation
├── Makefile         # Build configuration
└── README.md        # This file
```

## Technical Details

### Type Definitions

The library uses custom type definitions for consistency:
- `i8`, `i16`, `i32`, `i64` - Unsigned integers
- `s8` - Signed byte
- `f32`, `f64` - Floating point numbers
- `byte` - Unsigned byte

## Contributing

Contributions are welcome! Please ensure:
- Code follows the existing style
- All warnings are resolved
- Changes are tested on Linux
- Documentation is updated accordingly
