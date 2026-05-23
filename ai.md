# AI Assistant Instructions for plai-main

This document provides guidance for AI assistants working on the `plai-main` repository. Please adhere to these instructions to ensure consistency and quality.

## 1. Project Overview

This is an embedded C++ application for an ESP32-based device. It utilizes the ESP-IDF framework and includes a graphical user interface.

- **Hardware:** ESP32 (specific board may vary)
- **Framework:** ESP-IDF
- **Language:** C++
- **Build System:** CMake

## 2. Directory Structure

- `main/`: Contains the main application logic. This is the primary area for new feature development.
- `components/`: Contains ESP-IDF components.
  - `LovyanGFX/`: A third-party graphics library.
  - `Nanopb/`: A third-party Protocol Buffers library for C.
  - `mooncake/`: A custom component for this project.
- `protobufs/`: Contains the `.proto` source files for data serialization.
- `emoji/`, `map/`, `pics/`: Contain image assets for the display.
- `CMakeLists.txt`: The main CMake file for the project.
- `.clang-format`: Defines the code style for the project.

## 3. Build System

This project uses the ESP-IDF build system. To build the project, use the `idf.py` tool:

```bash
idf.py build
```

Before building, ensure you have the ESP-IDF environment set up and the required dependencies installed.

## 4. Coding Style

The project follows a specific coding style defined in the `.clang-format` file.

- **Style:** Based on LLVM.
- **Indentation:** 4 spaces.
- **Column Limit:** 128 characters for C++.
- **Braces:** Allman style (braces on new lines).

**You must format your code changes to match this style.** You can use `clang-format` to format your code before submitting changes.

## 5. Protocol Buffers (Nanopb)

The project uses Protocol Buffers with the Nanopb implementation for data serialization between the device and other services.

- The `.proto` files are located in the `protobufs/meshtastic/` directory.
- When you modify a `.proto` file, you must regenerate the C++ source files.
- To regenerate the files, run the `regen-protos.bat` script from the project root. This script uses `protoc` and the `nanopb` generator to produce the necessary C++ header and source files, placing them in the `main/` directory.

**Important:** Never edit the generated `.pb.c` and `.pb.h` files directly. Only edit the `.proto` files and then regenerate.

## 6. Dependencies

Project dependencies are managed via the ESP-IDF component manager. The `dependencies.lock` file tracks the locked versions of the components.

When adding a new dependency, use the `idf.py` tool:

```bash
idf.py add-dependency <component_name>
```

## 7. Git Workflow

Before making any commits, analyze the existing Git history to understand the conventions for commit messages (e.g., subject line format, use of footers).

```bash
git log -n 10
```

Maintain a clean and descriptive commit history.
