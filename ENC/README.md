# 4-to-2 Encoder Using Verilog HDL

## Project Overview

This project implements a 4-to-2 encoder using Verilog HDL.
An encoder is a combinational circuit that converts an active input line
into a binary coded output.

## Design Details

- Input: 4-bit data input
- Output: 2-bit binary output
- Type: Combinational logic circuit
- Language: Verilog HDL

## Truth Table

| D3 | D2 | D1 | D0 | Y1 | Y0 |
|----|----|----|----|----|----|
| 0  | 0  | 0  | 1  | 0  | 0 |
| 0  | 0  | 1  | 0  | 0  | 1 |
| 0  | 1  | 0  | 0  | 1  | 0 |
| 1  | 0  | 0  | 0  | 1  | 1 |

## Tools Used

- Verilog HDL
- Icarus Verilog
- GTKWave

## Simulation

Compile and run:
