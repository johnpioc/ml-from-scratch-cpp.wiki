# Getting Started

Integrating this library as a Git Submodule is the recommended approach for C++ projects. This ensures that the library remains part of your repository's version control without cluttering your main commit history.

### Prerequisites

Before starting, ensure your environment meets the following requirements:

- **Compiler**: A C++20 compatible compiler (e.g. GCC 11+, Clang 13+, MSVC 19.29+)
- **Build System**: CMake 3.15 or higher
- **Git**: Installed and configured on your local machine

### 1. Adding the library to your project

Navigate to your project's root directory and run the following commands to add the library as a submodule. It is standard practice to place external dependencies in folder named `external/`.

```shell
# Create the directory if it doesn't exist
mkdir -p external

# Add this repository as a submodule
git submodule add https://github.com/johnpioc/ml-from-scratch-cpp external/jmll

# Initialise and pull the source code
git submodule update --init --recursive
```