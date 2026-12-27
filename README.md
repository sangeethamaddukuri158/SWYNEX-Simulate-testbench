# VLSI DESIGN INTERNSHIP – SWYNEX

## TASK 3: SIMULATE TESTBENCH

### 1. Project Details

**Project Name:** Simulated Digital Controller  
**Task:** Simulate Testbench  
**Language:** Verilog HDL / SystemVerilog  
**Simulation Tool:** EDA Playground  
**Simulator:** Icarus Verilog  
**Task Status:** Completed (reported simulation results)


### 2. Objective

The objective of this task is to simulate the digital controller developed in Task 2, verify its functionality using all 16 possible binary input combinations, compare the actual output with the expected output, and validate its behavior using additional unknown (`X`) and high-impedance (`Z`) input states.

Waveform generation is also included to visually observe the input and output signals during simulation.

---

### 3. Design Under Test (DUT)

**File Name:** `digital_controller.v`

**Module Name:** `digital_controller`

The digital controller consists of four inputs and one output.

#### Input Signals

- `reset` – Reset input
- `enable` – Enable input
- `input_a` – First data input
- `input_b` – Second data input

#### Output Signal

- `output_y` – Controller output

#### Boolean Expression

output_y = (~reset) & enable & input_a & input_b

The output becomes HIGH (`1`) only when reset is LOW (`0`), enable is HIGH (`1`), input A is HIGH (`1`), and input B is HIGH (`1`). For all other binary input combinations, the output remains LOW (`0`).
####4.EDA Playground Reproduction

1. Open [EDA Playground](https://www.edaplayground.com/).
2. Select **Icarus Verilog** as the simulator.
3. Paste `digital_controller.v` into the design editor.
4. Paste `testbench.sv` into the testbench editor.
5. Enable **Open EPWave after run** for waveform visualization.
6. Click **Run**.
7. Review the console output and confirm the test results.
8. Observe the generated waveforms in EPWave.
9. Capture the simulation console screenshot.
10. Capture the waveform screenshot for project evidence.

## 5. Limitations

- The testbench uses generated input vectors rather than automatically reading `practice-data.csv` at simulation runtime.
- The four-state logic tests are simulation-based checks and do not represent physical hardware fault verification.
- The reported simulation results are based on the supplied project information and have not been independently verified.
- The T01–T16 test cases are assumed to follow ascending binary input order and should be checked against the supplied practice dataset.
- The generated waveform provides visual verification of the tested input and output conditions.
---

