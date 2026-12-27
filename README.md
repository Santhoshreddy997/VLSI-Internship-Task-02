# Task 02 - Write Verilog

## Project Overview
This project implements a small synthesizable digital controller using Verilog.

## Tools Used
- AMD Vivado
- Verilog HDL

## Input Signals
- reset: Disables the output when high.
- enable: Enables the circuit.
- input_a: First binary input.
- input_b: Second binary input.

## Output Signal
- out: Logic output of the controller.

## Logic Expression
out = ~reset & enable & input_a & input_b

## Simulation
The testbench verifies all 16 possible binary input combinations using behavioral simulation in AMD Vivado.

## Validation Results
- Normal case: Passed
- Missing input case: Passed
- Constraint violation case: Passed

## How to Run
1. Open AMD Vivado.
2. Create an RTL project.
3. Add controller.v as the design source.
4. Add testbench.v as the simulation source.
5. Run Behavioral Simulation.
6. Check the waveform and Tcl Console results.

## Assumptions
All valid inputs are single-bit binary values (0 or 1).

## Limitations
This is a simple combinational circuit without clock-based or sequential logic. Invalid input values are checked by the testbench.

## Conclusion
The controller was successfully implemented and simulated. All 16 binary input combinations matched the expected results, and additional edge cases were tested.
