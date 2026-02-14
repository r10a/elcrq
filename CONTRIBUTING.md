# Contributing to ELCRQ

Thank you for your interest in contributing to ELCRQ! This document provides guidelines and information for contributors.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [How to Contribute](#how-to-contribute)
- [Development Setup](#development-setup)
- [Coding Standards](#coding-standards)
- [Testing](#testing)
- [Submitting Changes](#submitting-changes)

## Code of Conduct

Please be respectful and constructive in all interactions. We welcome contributors of all backgrounds and experience levels.

## Getting Started

1. Fork the repository
2. Clone your fork:
   ```bash
   git clone https://github.com/YOUR_USERNAME/elcrq.git
   cd elcrq
   ```
3. Add the upstream remote:
   ```bash
   git remote add upstream https://github.com/r10a/elcrq.git
   ```

## How to Contribute

### Reporting Bugs

- Check existing issues to avoid duplicates
- Use a clear, descriptive title
- Include:
  - Steps to reproduce
  - Expected behavior
  - Actual behavior
  - System information (OS, CPU, compiler version)
  - Relevant code snippets or error messages

### Suggesting Features

- Open an issue describing the feature
- Explain the use case and benefits
- Discuss potential implementation approaches

### Code Contributions

1. Create a feature branch:
   ```bash
   git checkout -b feature/your-feature-name
   ```
2. Make your changes
3. Test thoroughly
4. Submit a pull request

## Development Setup

### Prerequisites

- Linux x86-64 system
- GCC or Clang with C++11 support
- CMake 3.x+
- Boost libraries (for C++ implementation)

### Building

```bash
# C++ implementation
cd c++
cmake .
make

# C implementation
cd c
cmake .
make
```

### Running Tests

```bash
# Run the benchmark (requires multi-core system)
./main   # C++
./c      # C
```

## Coding Standards

### General Guidelines

- Keep code readable and well-documented
- Use meaningful variable and function names
- Add comments for complex algorithms
- Follow existing code style in each file

### C++ Specific

- Use C++11 features where appropriate
- Prefer `std::atomic` over compiler intrinsics where possible
- Use RAII for resource management
- Document all public APIs with comments

### C Specific

- Use `static inline` for header-only functions
- Document function parameters and return values
- Use `const` where appropriate

### Memory Ordering

When working with atomic operations:

```cpp
// Document the memory ordering choice
val_.fetch_add(1, std::memory_order_acq_rel);  // Need acquire-release for synchronization
```

### Cache Line Alignment

Maintain cache-line alignment for performance:

```cpp
struct Node {
    std::atomic<int64_t> head __attribute__ ((aligned (128)));
    std::atomic<int64_t> tail __attribute__ ((aligned (128)));
    // ...
};
```

## Testing

### Manual Testing

Since this is a concurrent data structure, testing requires:

1. **Correctness testing**: Verify queue semantics (FIFO order, no lost items)
2. **Stress testing**: Run with many threads for extended periods
3. **Memory testing**: Use tools like Valgrind or AddressSanitizer

### Test Scenarios

- Single producer, single consumer
- Multiple producers, single consumer
- Single producer, multiple consumers
- Multiple producers, multiple consumers
- Inter-process communication

### Performance Testing

- Measure throughput (operations/second)
- Measure latency (enqueue-to-dequeue time)
- Compare blocking vs spin variants

## Submitting Changes

### Pull Request Process

1. Update documentation if needed
2. Ensure all tests pass
3. Write a clear PR description:
   - What changes were made
   - Why the changes are needed
   - Any breaking changes
4. Reference related issues

### PR Title Format

```
type: brief description

Examples:
- fix: resolve memory leak in LCRQueue
- feat: add timeout support to dequeue
- docs: improve API documentation
- perf: optimize CAS operations
```

### Review Process

- Maintainers will review your PR
- Address any feedback
- Once approved, your PR will be merged

## Questions?

Feel free to open an issue for any questions about contributing.

Thank you for contributing to ELCRQ!
