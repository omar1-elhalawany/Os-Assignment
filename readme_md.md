# CSE233 - Assignment 2: Basic Forks and C Style Development

This repository contains the C code examples and Makefile from Lab-5 for the Operating Systems course (CSE233) at Alamein International University, along with explanations of the code, Linker, and Loader.

## Description

This project covers basic C development on Linux, including:
- Writing and compiling a simple C program (`simple_program.c`).
- Splitting C code across multiple files and linking them together (`file1.c` and `file2.c`).
- Creating child processes using the `fork()` system call and checking process IDs with `getpid()` (`process_creation.c`).
- Automating compilation and cleanup using a `Makefile`.

## Project Structure

- `simple_program.c`: Prints a basic message to the terminal.
- `file1.c` & `file2.c`: Demonstrates multi-file C compilation by defining `hello()` in `file1.c` and calling it in `file2.c`.
- `process_creation.c`: Creates a parent and child process using `fork()` and prints each process's PID.
- `Makefile`: Automates compiling all C programs and cleaning up the generated executables.
- `txt.txt`: Detailed line-by-line explanations of the code examples, along with the roles of the Linker and Loader.
- `LICENSE`: Open-source license for this repository.

## Installation

Make sure you have `gcc` and `make` installed on your Linux system:

```bash
sudo apt update
sudo apt install build-essential
```

Clone the repository and navigate into the project directory:

```bash
git clone <your-repository-url>
cd <repository-folder>
```

## Usage

### 1. Build all programs
Use the `Makefile` to compile all the C programs at once:

```bash
make
```

This generates three executable files: `simple_program`, `output_program`, and `process_creation`.

### 2. Run the programs

```bash
./simple_program
./output_program
./process_creation
```

### 3. Clean generated files
To remove the compiled executable files:

```bash
make clean
```

## License

This project is open source and available under the [MIT License](LICENSE).