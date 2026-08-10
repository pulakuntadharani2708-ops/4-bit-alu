# 4-Bit ALU Using Verilog

## Overview

This project implements a 4-bit Arithmetic Logic Unit (ALU) using Verilog HDL.

An ALU is a digital circuit used to perform arithmetic and logical operations on binary data. The ALU in this project accepts two 4-bit inputs and uses a 3-bit opcode to select one of eight operations.

## Features

* 4-bit input operands
* 3-bit operation selection
* 8 arithmetic and logical operations
* Carry/Borrow flag
* Zero flag
* Synthesizable Verilog RTL
* Self-checking/simulation-oriented testbench
* VCD waveform generation
* Compatible with Icarus Verilog and GTKWave

## Block Diagram

```text
                 +-------------------+
        A[3:0] ->|                   |
        B[3:0] ->|      4-BIT ALU    |-> RESULT[3:0]
                 |                   |
 OPCODE[2:0] --->|                   |-> CARRY
                 |                   |-> ZERO
                 +-------------------+
```

## Operations

| Opcode | Operation | Description |
| ------ | --------- | ----------- |
| 000    | ADD       | A + B       |
| 001    | SUB       | A - B       |
| 010    | AND       | A & B       |
| 011    | OR        | A | B       |
| 100    | XOR       | A ^ B       |
| 101    | NOT       | ~A          |
| 110    | INC       | A + 1       |
| 111    | DEC       | A - 1       |

## Input and Output Signals

### Inputs

| Signal | Width | Description        |
| ------ | ----- | ------------------ |
| A      | 4-bit | First operand      |
| B      | 4-bit | Second operand     |
| opcode | 3-bit | Operation selector |

### Outputs

| Signal | Width | Description                |
| ------ | ----- | -------------------------- |
| result | 4-bit | ALU operation result       |
| carry  | 1-bit | Carry or borrow indication |
| zero   | 1-bit | Indicates zero result      |

## Project Structure

```text
4-bit-ALU/
│
├── README.md
├── .gitignore
│
├── rtl/
│   └── alu_4bit.v
│
├── testbench/
│   └── alu_4bit_tb.v
│
└── simulation/
    └── waveform.vcd
```

## Software Requirements

The following tools can be used:

* Icarus Verilog
* GTKWave
* Git
* GitHub

## Running the Simulation

### Step 1: Compile

```bash
iverilog -o alu_sim rtl/alu_4bit.v testbench/alu_4bit_tb.v
```

### Step 2: Run

```bash
vvp alu_sim
```

### Step 3: Open Waveform

```bash
gtkwave simulation/waveform.vcd
```

## Example Test Cases

### Addition

```text
A = 0011
B = 0010
Opcode = 000

Result = 0101
```

Therefore:

```text
3 + 2 = 5
```

### Subtraction

```text
A = 0101
B = 0011
Opcode = 001

Result = 0010
```

Therefore:

```text
5 - 3 = 2
```

### AND

```text
A = 1100
B = 1010
Opcode = 010

Result = 1000
```

### OR

```text
A = 1100
B = 1010
Opcode = 011

Result = 1110
```

### XOR

```text
A = 1100
B = 1010
Opcode = 100

Result = 0110
```

## Simulation

The testbench generates a Value Change Dump (VCD) file.

The waveform can be viewed using GTKWave.

The important signals to observe are:

* A
* B
* opcode
* result
* carry
* zero

## Learning Outcomes

This project demonstrates:

* Verilog HDL fundamentals
* Combinational logic design
* Arithmetic operations
* Bitwise logic operations
* Opcode-based operation selection
* Testbench development
* Digital simulation
* Waveform analysis
* Git and GitHub project organization

## Future Improvements

Possible extensions include:

* 8-bit ALU
* 16-bit ALU
* Overflow flag
* Negative/sign flag
* Shift operations
* Rotate operations
* FPGA implementation
* Seven-segment display output

## Author

**4-Bit ALU Verilog Project**

This project was developed as a digital logic / HDL design project.
