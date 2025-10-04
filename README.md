# RISC-V-Tapeout-RTL2GDS-WEEK3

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
gtkwave simulation/post_synth_sim.vcd
```

## Waveform

<img width="1919" height="708" alt="Screenshot 2025-10-04 173037" src="https://github.com/user-attachments/assets/b63ade97-f85a-4f74-832e-bd21e1eacde6" />

</details>

</details>

---
