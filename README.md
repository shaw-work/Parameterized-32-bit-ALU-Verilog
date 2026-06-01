# Parameterized 32-bit ALU using Verilog HDL

## Overview

This project implements a parameterized Arithmetic Logic Unit (ALU) using Verilog HDL and verifies its functionality using a self-checking testbench in Xilinx Vivado.

## Features

- Addition
- Subtraction
- AND
- OR
- XOR
- NOR
- NOT
- Shift Left
- Shift Right
- Signed Comparison

## Status Flags

- CarryOut
- Zero
- Overflow

## Verification

- Directed Test Cases
- Self-Checking Testbench
- Randomized Testing
- Waveform Analysis
- VCD Generation

## Synthesis Results

### Resource Utilization

- LUTs Used: 428
- Available LUTs: 20800
- Utilization: 2.06%

### Timing

- Failing Endpoints: 0
- TNS: 0 ns

## Tools Used

- Verilog HDL
- Xilinx Vivado
- Vivado Simulator

## Project Structure

src/ -> RTL Design

tb/ -> Testbench

waveforms/ -> Simulation Results

synthesis/ -> Synthesis Reports

docs/ -> Project Report

## Learning Outcomes

- RTL Design
- Functional Verification
- FPGA Synthesis
- Timing Analysis
- Parameterized Hardware Design
