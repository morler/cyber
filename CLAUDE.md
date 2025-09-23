# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Cyber is a fast, efficient, and concurrent scripting language written in Zig and C. It can be embedded into applications, games, or engines, and comes with a CLI for general scripting. The project uses Zig 0.12.0 as the build system and primary language.

## Build Commands

### Basic Build Commands
```bash
# Build CLI (optimized for ReleaseFast)
zig build cli -Doptimize=ReleaseFast

# Build CLI (debug)
zig build cli

# Build as library
zig build lib -Doptimize=ReleaseFast

# Build for web/WASM
zig build web-lib -Doptimize=ReleaseFast
```

### Testing Commands
```bash
# Run all tests
zig build test

# Run unit tests only
zig build unit-test

# Run behavior tests only
zig build behavior-test

# Run trace tests only
zig build trace-test

# Test with specific filter
zig build test -Dtest-filter="pattern"

# Test WASM target
zig build build-test -Doptimize=ReleaseFast -Dtarget=wasm32-wasi
wasm3 zig-out/test/test.wasm
```

### Build Options
```bash
# Cross-platform build example
zig build cli -Doptimize=ReleaseFast -Dtarget=aarch64-macos-none

# For SELinux systems (e.g. Fedora)
zig build cli -Dselinux

# Override allocator
zig build cli -Dmalloc=mimalloc  # or malloc, zig

# Override VM engine
zig build cli -Dvm=c  # or zig

# Enable/disable FFI
zig build cli -Dffi=true

# Enable tracing
zig build cli -Dtrace=true
```

## Architecture Overview

### Core Components
- **src/main.zig**: CLI entry point
- **src/lib.zig**: Library API entry point with C exports
- **src/cyber.zig**: Main module exports and public API
- **src/vm.zig** & **src/vm.c**: Virtual machine implementation (Zig and C versions)
- **src/compiler.zig**: Compiler pipeline
- **src/parser.zig**: Parser implementation
- **src/sema.zig**: Semantic analysis
- **src/bytecode.zig**: Bytecode generation and representation

### Module Structure
- **src/builtins/**: Built-in functions and types (string, math, cy module)
- **src/std/**: Standard library modules (os, fs, test)
- **src/stdx/**: Extended standard utilities
- **src/jit/**: JIT compilation support (x64, a64)
- **lib/**: External dependencies (mimalloc, tcc, linenoise)

### Build System Features
- Dual VM implementation: Zig VM (`-Dvm=zig`) and C VM (`-Dvm=c`, default)
- Memory allocator options: mimalloc (default for optimized builds), zig allocator, system malloc
- FFI support via TCC integration (disabled for WASM)
- Cross-compilation support for multiple targets
- WASM builds with special configuration for web deployment

### Key Architectural Decisions
1. **Hybrid Zig/C Implementation**: Core VM can be built in either Zig or C, with C being default for performance
2. **Modular Allocator System**: Configurable memory allocation strategy based on target and optimization level
3. **Optional FFI**: Foreign Function Interface through TCC, automatically disabled for WASM targets
4. **Multiple Test Types**: Separate unit tests, behavior tests, and trace tests for comprehensive coverage

## Development Workflow

### Testing Strategy
- **Unit Tests**: Low-level component testing in `src/unit_test.zig`
- **Behavior Tests**: High-level language feature testing in `test/main_test.zig`
- **Trace Tests**: Memory and execution tracing validation in `test/trace_test.zig`

### Performance Considerations
- Use ReleaseFast optimization for performance testing
- mimalloc is used for optimized builds, zig allocator for debug
- Trace builds include additional debugging and profiling features

### Platform-Specific Notes
- Windows: Console encoding is automatically managed for UTF-8 output
- Linux: Dynamic library paths are configured for runtime loading
- macOS: Appropriate rpath settings for library loading
- WASM: Special configuration with export table and disabled stack protector

## File Locations
- Built executables: `./zig-out/cyber`
- Built libraries: `./zig-out/lib/`
- Test binaries: `./zig-out/test/`

- **主动使用CodeIndex工具进行代码分析、搜索、读取和编辑工作**