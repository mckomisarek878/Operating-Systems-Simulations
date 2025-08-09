# RAID 5 Simulator

This project simulates a simplified RAID 5 system using a single data stripe and parity. The simulation distributes input words across 5 disks, calculates parity using XOR, and supports user-specified disk failure and recovery.

## Features

- Simulates RAID 5 striping with distributed parity
- Supports **single disk failure** and full **data restoration**
- Accepts **16 input words** via redirected input 3-4 letters long
- Displays disk layout, parity, and restored data in formatted output

## Compilation

Use the provided `Makefile`:

```bash
make
```

This compiles `raid5.c` into an executable named `raid5`.

## Usage

```bash
./raid5 < in
```

- Input must be redirected from a file using `< input.txt`.

### Example

```bash
./raid5 < in
```

## Input File Format

The input should contain exactly **16 words**, each 3–4 characters long, separated by spaces or newlines.

Example (`in` or `in.txt`):
```
cat dog sun bed pen pad fan hat bat cow pig owl fox log run bug
```

## Output

This program will 
- print the disk contents 
- ask the user which disk to fail (0 - 4)
- null the contents of the specified disk
- print the contents of the disk
- restore the contents of the failed disk using parity
- print the restored disk contents

Output is formatted for clarity, showing each disk's contents line-by-line.

## Notes

- Only **one stripe** (16 words) is simulated per run.
- The system uses **5 disks**, with one block containg the parity of the corresponding row of disks
- Parity is calculated using binary XOR across corresponding characters of words.

## Cleaning Up

```bash
make clean
```

Removes the compiled `raid5` binary.
