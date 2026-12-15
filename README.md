# CSCI 440 Final Project

**C vs Python IPC Performance** - Comparison of pipe-based IPC between C and Python

## Description

The project have two IPC programs, an automated benchmark and analyzing the results

### Implemented Programs
- **C IPC** (`ipc_c.c`): Uses `pipe()`, `fork()`, `read()`, `write()` and `waitpid()` to transfer data between a parent and child process
- **Python IPC** (`ipc_python.py`): Performs the same transfer using functions from Python's `os` module
- **Benchmark** (`benchmark.py`): Runs both programs 150 times at each of three data sizes
- **Analysis** (`analysis.py`): Calculates the mean, standard deviation, 95% confidence interval and margin of error
- **Comparison** (`compare.py`): Compares C and Python execution times for corresponding runs
- **Graph** (`graph.py`): Creates a bar chart of average execution times

### Data Files
- `results.csv`: Contains 900 benchmark measurements
- `ipc_comparison.png`: Bar chart generated from the benchmark results

## Prerequisites
- Linux environment with support for POSIX pipes and `fork()` (tested on Ubuntu using WSL2)
- GCC compiler
- Python 3
- Matplotlib (used to generate the graph)

Install Matplotlib if needed:

```bash
python3 -m pip install matplotlib
```

## Quick Start

Compile the C program:

```bash
gcc -Wall -Wextra -o ipc_c ipc_c.c
```

Run the C program (remember to enter the number of bytes, for example: 1000 bytes):

```bash
./ipc_c 1000
```

Run the Python program (remember to enter the number of bytes, for example: 1000 bytes):

```bash
python3 ipc_python.py 1000
```

Run the benchmark:

```bash
python3 benchmark.py
```

**Note:** Running `benchmark.py` overwrites `results.csv` so remember to make a copy of the original results before running a new benchmark

Analyze the saved results:

```bash
python3 analysis.py
python3 compare.py
```

Generate the graph:

```bash
python3 graph.py
```

## Output Example

C program:

```text
$ ./ipc_c 4097
Elapsed time: 0.000162292 seconds
Transfer successful
```

Python program:

```text
$ python3 ipc_python.py 4097
Elapsed time: 0.000500696 seconds
Transfer successful
```

Execution times vary between runs so both programs will check that the child process receives the requested number of bytes and that the data is correct

## Benchmark Results

The experiment tested 1,024 bytes (1 KiB), 65,536 bytes (64 KiB), and 1,048,576 bytes (1 MiB), with 150 measurements per language and data size

### Average Execution Time
- **1 KiB:** C = 0.153 ms; Python = 0.282 ms.
- **64 KiB:** C = 0.175 ms; Python = 0.306 ms.
- **1 MiB:** C = 0.506 ms; Python = 0.715 ms.

C had a lower average execution time at all three data sizes in this experiment

## Testing Environment

The project was tested on Ubuntu 22.04.3 LTS using WSL2.

- C Compiler: GCC 11.4.0
- Python: 3.10.12

## Testing Notes

- Both programs send repeated `a` bytes through a pipe using 4,096-byte chunks
- Timing starts before the parent writes to the pipe and ends after the child completes
- The measurements include data transfer, data verification, and process synchronization, but not pipe creation or `fork()`
- Tests were run on Ubuntu 22.04.3 LTS under WSL2, on an Intel Core i5-13500HX with 20 logical CPUs visible to Linux and 11 GiB of memory
- System scheduling, short execution times, and running C before Python in each pair may affect the results

## References

- https://stackoverflow.com/questions/34315470/ipc-between-c-application-and-python
- https://forum.dronebotworkshop.com/components/c-vs-python/
- https://www.geeksforgeeks.org/c/difference-between-c-and-python/
- https://docs.oracle.com/cd/E26502_01/html/E35299/svipc-posixipc.html
- https://stevengong.co/notes/POSIX-Pipe
- https://stackoverflow.com/questions/363221/piping-as-interprocess-communication

## AI Assistance

ChatGPT was used to help review the overall to check if I miss any rubrics/requirements and help explaining the bugs to make debugging process faster. All of the benchmark measurements were collected by running the programs locally