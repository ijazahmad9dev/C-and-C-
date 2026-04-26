# MapReduce MPI Emulator

A C implementation that emulates the MapReduce framework using the Message Passing Interface (MPI). This project demonstrates parallel processing by performing matrix multiplication across multiple processes (master, mappers, and reducers).

## Features
- **Parallel Computing**: Utilizes MPI for inter-process communication.
- **Dynamic Role Assignment**: Processes are dynamically assigned as Master, Mapper, or Reducer based on the rank.
- **Matrix Multiplication**: Implements matrix multiplication in a distributed manner using MapReduce logic.
- **Master-Slave Architecture**: Process 0 acts as the Master (NodeManager), coordinating tasks between mappers and reducers.

## Project Structure
- `code.c`: Main MPI implementation for MapReduce.
- `code1.c`: Alternative or supporting implementation.
- `gen.c`: Utility to generate random matrices for testing.
- `README.md`: Project documentation.

## How to Compile and Run

### Prerequisites
- MPI library (e.g., OpenMPI or MPICH)
- C compiler (e.g., `mpicc`)

### Compilation
Compile the MPI code:
```bash
mpicc code.c -o mapreduce_mpi
```

### Execution
Run the emulator with a specific number of processes:
```bash
mpirun -np 11 ./mapreduce_mpi
```
*(Note: 11 processes are recommended for the default configuration of 1 master, 5 mappers, and 5 reducers).*

## How it Works
1. **Master (Rank 0)**: Reads input matrices, broadcasts data, and assigns tasks.
2. **Mappers**: Split input data into key-value pairs and notify the master.
3. **Reducers**: Aggregate the mapped data to produce the final result.
4. **Finalization**: Master collects results from reducers and writes the final matrix.

---
**Author:** Ijaz Ahmad
