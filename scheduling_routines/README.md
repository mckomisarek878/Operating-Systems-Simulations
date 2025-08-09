# CPU Scheduling Simulator

This project simulates a CPU scheduler using either non-preemptive or preemptive priority-based scheduling. It takes an input file containing task information and prints the scheduling timeline per clock tick. The simulation supports various runtime options for customization.

## Features

- Supports **non-preemptive** and **preemptive** priority scheduling
- Uses **linked lists** to manage the ready queue
- Simulates per-clock-tick CPU execution with optional context switching overhead
- Accepts tasks from a structured **input file** via `< in` or `< in.txt`

## Compilation

Use the provided `Makefile`:

```bash
make
```

This compiles `sched.c` into an executable named `sched`.

## Usage

```bash
./sched -i <start_id> -o <overhead> -t <time_quantum> -p <policy> < input.txt
```

### Arguments

| Option | Description |
|--------|-------------|
| `-i`   | Starting task ID (integer, usually 0) |
| `-o`   | Overhead time (in clock ticks) for context switches |
| `-t`   | Time quantum (used only in preemptive mode) |
| `-p`   | Policy type: `1` = non-preemptive, `2` = preemptive |

### Example

```bash
./sched -i 0 -o 1 -t 4 -p 2 < in
```

This runs the scheduler with:
- Task IDs starting from 0
- 1-tick context switch overhead
- Preemptive scheduling with a 4-tick time quantum

## Input File Format

Each line in the input file represents a task with the following format:

```
<priority> <service_time>
```

Example:
```
2 5
1 3
3 4
```

All tasks are read into memory before the simulation begins. There is no concept of task arrival time — all tasks are available to be scheduled at time 0.

## Output

The program prints the execution timeline per clock tick, indicating:
- Task execution
- Context switches
- Preemptions or completions

## Notes

- Lower priority values indicate **higher priority** (e.g., priority 1 > priority 2).
- In **preemptive mode**, tasks are ran in a Round Robin Queue scheduled by priority, then remaining time, then by task ID
- Linked lists are used to dynamically manage the ready queue.
- if -i is not specified, the summary will not show expected output
- this was made using ubuntu linux so it may not perform as expected in another environment without minor tweaks

## Cleaning Up

```bash
make clean
```

Removes the compiled `sched` binary.
