# Multithreaded Sudoku Validator

A C++ application that uses the Pthreads library to validate a Sudoku puzzle solution. The validator utilizes a multithreaded approach to check rows, columns, and 3x3 subgrids concurrently.

## Features
- **Multithreading**: Sparks 27 separate threads for validation:
    - 9 threads for 9 rows.
    - 9 threads for 9 columns.
    - 9 threads for 9 subgrids (3x3).
- **Thread Synchronization**: Uses Pthread join to ensure all worker threads complete before the parent thread reports the final result.
- **Detailed Validation**: Reports whether a solution is valid or invalid, and identifies specific errors in rows, columns, or squares.
- **Cross-Platform (POSIX)**: Built for POSIX-compliant systems using standard C/C++ multithreading headers.

## Project Structure
- `project_phase1.cpp`: Implementation of the validation logic using Pthreads.
- `project_phsae2.cpp`: Implementation of the solution logic (Phase 2).
- `README.md`: Project documentation.

## How to Compile and Run

### Prerequisites
- A C++ compiler (e.g., `g++`)
- POSIX threads library (`lpthread`)

### Compilation
```bash
g++ project_phase1.cpp -lpthread -o sudoku_validator
```

### Execution
```bash
./sudoku_validator
```

## How it Works
1. **Parent Thread**: Initializes the Sudoku grid and creates 27 worker threads.
2. **Worker Threads**: Each thread is passed a `parameters` struct containing the starting row and column for its assigned region.
3. **Data Sharing**: Results are stored in a global `valid` array, where each index corresponds to a specific thread's result (1 for valid, 0 for invalid).
4. **Validation**: Each thread checks if its region contains all digits from 1 to 9 exactly once.
5. **Final Result**: The parent thread joins all workers and checks the `valid` array to determine if the entire Sudoku solution is correct.

---
**Author:** Ijaz Ahmad
