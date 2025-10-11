# RISC-V-Tapeout-RTL2GDS-WEEK3
This document provides an end‑to‑end, reproducible walkthrough of performing Gate‑Level Simulation (GLS) after synthesis, validating functional equivalence against the RTL (functional) simulation, and introducing core Static Timing Analysis (STA) concepts.

**Note:** Click the sections below to expand.

---

<details>
<summary><strong>Part 1 – Post-Synthesis GLS <strong></summary>

<details>
<summary><strong> Yosys Synthesis</strong></summary>
  
## Sythesis of VSDbabysoc

**Stub files are empty Verilog modules that define only the port interface of analog IPs without any internal logic. This allows Yosys to recognize the module's connections during synthesis without attempting to synthesize the non-synthesizable behavioral code.**

### Stub Modules (Analog Black Boxes)

avsddac_stub.v
```
// avsddac - 10-bit Digital-to-Analog Converter (Analog IP)
// Synthesis placeholder: Port interface only
// Physical implementation provided through LEF/GDS

module avsddac (
   output OUT,           // Analog output signal
   input [9:0] D,        // 10-bit digital input
   input VREFH,          // High reference voltage
   input VREFL           // Low reference voltage
);

   // Blackbox - no internal logic required

endmodule
```

avsdpll_stub.v
```
// Stub module for the avsdpll analog IP.
// This is a black box for synthesis. Do not add logic here.

module avsdpll (
   output reg  CLK,
   input  wire VCO_IN,
   input  wire ENb_CP,
   input  wire ENb_VCO,
   input  wire REF
);

// Intentionally empty

endmodule
```
<img width="1919" height="659" alt="image" src="https://github.com/user-attachments/assets/156514cd-d644-4272-9d9b-6b95bd1761b7" />
<img width="1919" height="646" alt="image" src="https://github.com/user-attachments/assets/5e74ddc5-425d-428e-9f92-47318764b452" />

### Locating script file for synthesis

```

Locate the yosys.ys script in ~/VSDBabySoC/src/script

ls
Desktop    magic         ngspice-45.2.tar.gz  Public     Videos      yosys
Documents  Music         OpenLane             snap       vsd
Downloads  ngspice-45.2  Pictures             Templates  VSDBabySoC
ketan@ketan:~$ cd VSDBabySoC/
ketan@ketan:~/VSDBabySoC$ ls
images  LICENSE  Makefile  README.md  simulation  src
ketan@ketan:~/VSDBabySoC$ cd src
ketan@ketan:~/VSDBabySoC/src$ ls
gds  gls_model  include  layout_conf  lef  lib  module  script  sdc
ketan@ketan:~/VSDBabySoC/src$ cd script
ketan@ketan:~/VSDBabySoC/src/script$ ls
sta.conf  verilog_to_lib.pl  yosys.ys
ketan@ketan:~/VSDBabySoC/src/script$ gedit yosys.ys

```

<img width="1919" height="651" alt="image" src="https://github.com/user-attachments/assets/edc33989-9adb-4ff0-ae56-3d266ad80dc5" />

## Open yosys.ys file

```
read_verilog ./module/vsdbabysoc.v
read_verilog -I./include ../output/compiled_tlv/rvmyth.v
read_verilog -I./include ./module/clk_gate.v
read_liberty -lib ./lib/avsdpll.lib
read_liberty -lib ./lib/avsddac.lib
read_liberty -lib ./lib/sky130_fd_sc_hd__tt_025C_1v80.lib
synth -top vsdbabysoc
dfflibmap -liberty ./lib/sky130_fd_sc_hd__tt_025C_1v80.lib
opt
abc -liberty ./lib/sky130_fd_sc_hd__tt_025C_1v80.lib -script +strash;scorr;ifraig;retime;{D};strash;dch,-f;map,-M,1,{D}
flatten
setundef -zero
clean -purge
rename -enumerate
stat
write_verilog -noattr ../output/synth/vsdbabysoc.synth.v
```

<img width="1919" height="653" alt="image" src="https://github.com/user-attachments/assets/020cdb90-8811-4703-ae47-3225cd1e5348" />

## Modified Script

```
# Load technology libraries for timing and area constraints
read_liberty -lib ../../src/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
read_liberty -lib ../../src/lib/avsddac.lib
read_liberty -lib ../../src/lib/avsdpll.lib

# Read top-level digital design and submodules
read_verilog ../../src/module/vsdbabysoc.v
read_verilog -I ../../src/include ../../src/module/rvmyth.v
read_verilog -I ../../src/include ../../src/module/clk_gate.v

# Load analog IP stub modules (blackbox treatment)
read_verilog ../../src/module/avsddac_stub.v
read_verilog ../../src/module/avsdpll_stub.v

# Execute generic RTL synthesis on the top module
synth -top vsdbabysoc

# Map flip-flops to target standard cell library
dfflibmap -liberty ../../src/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
opt

# Technology mapping using ABC for combinational logic optimization
abc -liberty ../../src/lib/sky130_fd_sc_hd__tt_025C_1v80.lib

# Remove hierarchy to create flat netlist
flatten

# Define undriven signals as logic zero
setundef -zero

# Remove unused cells and wires from design
clean -purge

# Assign systematic enumerated names to all objects
rename -enumerate

# Write synthesized gate-level netlist
write_verilog -noattr ../../reports/vsdbabysoc_netlist.v

# Generate statistics report with cell area and count information
stat -liberty ../../src/lib/sky130_fd_sc_hd__tt_025C_1v80.lib

# Display graphical schematic of synthesized design
show vsdbabysoc
```

<img width="1919" height="989" alt="image" src="https://github.com/user-attachments/assets/e3cc3a1b-b49e-4b1f-a808-5744fb4f0c06" />

### Run synthesis command

``` 
yosys -s yosys.ys
```

## Synthesis Logs

<img width="1919" height="988" alt="image" src="https://github.com/user-attachments/assets/f2aa2f3b-aa94-48ef-b124-c346e8fe8b82" />
<img width="1919" height="1021" alt="image" src="https://github.com/user-attachments/assets/b65e51b5-64b7-4e95-af1e-41b2e4df0717" />

</details>

<details>
<summary><strong> Gate Level Simulation </strong></summary>

## Now Post Synthesis Simulation 

### Gate-Level Simulation

```bash
iverilog -o simulation/post_synth_sim.out \
  src/gls_model/primitives.v \
  src/gls_model/sky130_fd_sc_hd.v \
  reports/vsdbabysoc_netlist.v \
  src/module/testbench.v \
  src/module/avsddac.v \
  src/module/avsdpll.v
./simulation/post_synth_sim.out
gtkwave simulation/dump.vcd
```

## Waveform

## GLS
<img width="1919" height="708" alt="Screenshot 2025-10-04 173037" src="https://github.com/user-attachments/assets/b63ade97-f85a-4f74-832e-bd21e1eacde6" />
<img width="1919" height="1016" alt="image" src="https://github.com/user-attachments/assets/dea6fd5c-989e-407d-8271-014720d5d943" />

## Functional Output
<img width="1919" height="704" alt="image" src="https://github.com/user-attachments/assets/0f062d44-2c1a-4599-8442-b3616ce1664e" />

## Summary
- The gate-level simulation (GLS) waveforms match the functional (RTL) simulation for the testbench `vsdbabysoc_tb`.
- Under the same stimulus, the following signals exhibit identical logical behavior:
  - `ENb_CP`, `ENb_VCO`: Enable windows align across simulations.
  - `reset`: Deassertion timing and effect are consistent.
  - `REF`, `VCO_IN`: Clock activity shows the same frequency and phase relationship.
  - `OUT`: Transitions, duty cycle, and frequency match between RTL and GLS.

## Conclusion
GLS = Functional outputs.

## Evidence (Screenshots)
- The screenshots below show matching waveforms across the same time intervals (e.g., tens of microseconds), confirming equivalence modulo expected gate delays.



</details>

</details>

</details>

---

<details>
<summary><strong>Part 2 – Fundamentals of STA (Static Timing Analysis) <strong></summary>

## STA Key Notes

### Objective
- Understand and perform Gate‑Level Simulation (GLS), validate functionality against RTL, and learn Static Timing Analysis (STA) essentials with OpenSTA.
- Focus areas: Setup/Hold checks, Slack, Clock definitions, and Path‑based analysis.

### Timing Paths (startpoint → endpoint)
- Typical startpoints: input ports, a flop’s Q (launched by a clock edge).
- Typical endpoints: output ports, a flop’s D (captured by a clock edge).
- Canonical path classes:
  1) In2Reg (input → flop D)
  2) Reg2Reg (flop Q → flop D)
  3) Reg2Out (flop Q → output)
  4) In2Out (input → output)
- Special paths: Clock‑gating checks, recovery/removal (async set/reset), latch‑based timing (transparency, time‑borrowing).

<img width="975" height="514" alt="image" src="https://github.com/user-attachments/assets/7ef195cb-ae44-4081-b82e-f17d3865f7f1" />

### Arrival, Required, Slack
- Arrival Time (AT): actual time data reaches the endpoint along a path.
- Required Time (RT): latest/earliest time data is allowed at the endpoint to meet constraints.
- Slack = RT − AT
  - Setup (max) analysis: negative slack ⇒ data arrives too late.
  - Hold (min) analysis: negative slack ⇒ data changes too soon.

<img width="975" height="493" alt="image" src="https://github.com/user-attachments/assets/574e0c3f-4655-4347-a8a6-1177585a1b0a" />

### Setup and Hold Checks (single‑cycle, same clock, quick intuition)
- Setup (max path):
  - Checks latest arrival against the next capture edge.
  - Approx. setup slack ≈ Tclk − (t_clkq_max + t_comb_max + t_setup + uncertainty + skew_effects).
  - Violations fixed by shortening max delay (faster cells, buffering, VT swap), reducing uncertainty/skew, or relaxing constraints (multi‑cycle).
- Hold (min path):
  - Checks earliest arrival against the same capture edge window just after it.
  - Approx. hold slack ≈ (t_clkq_min + t_comb_min) − (t_hold + uncertainty + skew_effects).
  - Violations fixed by increasing min delay (hold buffers), balancing clock skew, or revisiting constraints.
- Corners:
  - Setup worst case at slow/hot/low‑V (max delays).
  - Hold worst case at fast/cold/high‑V (min delays).

### Clock Definitions and Key Clock Concepts
- SDC essentials:
  - create_clock: define period, waveform for primary clocks.
  - create_generated_clock: derive clocks after dividers/MUX/PLL.
  - set_clock_uncertainty: model jitter + margin (affects setup/hold differently).
  - set_clock_latency: source/network latency; impacts skew and checks.
  - set_input_delay / set_output_delay: external timing relative to a reference (often a virtual clock).
- Clock quality checks:
  - Skew: difference in clock arrival between launch and capture. Excess skew hurts setup/hold.
  - Pulse width: min high/low widths at all sinks.
  - Gating checks: ensure enable paths meet timing to avoid glitches.
- Virtual clocks: used to constrain IO when the external source clock does not exist on‑chip.

### Path‑Based vs Graph‑Based Analysis
- Graph‑Based Analysis (GBA): uses pre‑computed worst/best delays across the timing graph; fast but pessimistic.
- Path‑Based Analysis (PBA): re‑evaluates the exact critical path reported; reduces pessimism; often used to confirm true criticality and reclaim slack.
- Max vs Min selection in propagation:
  - Setup uses worst (max) delays on converging branches.
  - Hold uses best (min) delays on converging branches.

### Reading Results and What to Report
- Per‑path slack:
  - Setup Slack < 0 ⇒ setup violation (late data).
  - Hold Slack < 0 ⇒ hold violation (early data).
- Aggregates:
  - WNS (Worst Negative Slack): most negative slack over all paths.
  - TNS (Total Negative Slack): sum of all negative slacks; indicates breadth of violations.
- Grouping:
  - Report by path group (e.g., reg2reg, in2reg, etc.) and by clock domain/crossing.
- Exceptions:
  - set_false_path: ignore paths that are not functionally timed.
  - set_multicycle_path: adjust RT for legitimate multi‑cycle transfers (affects setup and separately hold).

### Practical Notes and Checks
- Ensure identical constraints and clocks when comparing RTL vs GLS STA.
- After building a timing graph, compute Actual Arrival Time (AAT) by accumulating delays; for setup choose the worst branch at merges; for hold choose the earliest.
- For async controls: verify recovery/removal relative to the clock.
- Latch designs: account for transparency and time borrowing (setup on one stage can borrow from the next).

### Minimal OpenSTA flow (for context)
- Read libraries/netlist/constraints, link, and report:
  - read_liberty, read_verilog, link_design
  - read_sdc
  - report_clocks, report_checks -path_delay min_max
  - report_wns, report_tns, report_constraints -all_violators

</details>

## UDEMY Certification for STA course
![UDEMY STA](https://github.com/user-attachments/assets/adf579ca-372c-4ad6-8ac3-dca4a7853021)

## Key Takeaways
- STA proves timing for all paths under constraints; GLS validates functional behavior under gate delays for your test stimulus.
- Keep constraints aligned: clocks, generated clocks, IO delays, and uncertainties in STA should match what SDF/GLS assumes.
- If GLS fails but STA passes, check SDF back‑annotation, cell models/defines, reset/X‑handling, and missing generated/virtual clocks.
- If STA shows violations, expect potential glitches or mismatches in SDF‑GLS near failing paths—use GLS to visualize, STA to quantify and fix.
