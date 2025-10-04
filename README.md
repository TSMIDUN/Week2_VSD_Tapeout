VSDBabySoC – Learning SoC Design Through Hands-On Simulation
What This Project Is About
This repository walks through the complete journey of functional modeling, simulation, and FPGA synthesis for VSDBabySoC—a beginner-friendly RISC-V-based System on Chip. It's designed to help you understand how different components (CPU, PLL, DAC) work together in a real SoC.

# Why VSDBabySoC?

VSDBabySoC isn't just another academic project—it's a practical learning platform that:

Shows how to integrate multiple IP cores (like building blocks)

Demonstrates mixed-signal design (digital + analog)

Teaches industry-standard verification flows

Uses open-source tools anyone can access

The Three Main Building Blocks
Component	What It Does	Why It Matters
RVMYTH	RISC-V CPU core that processes data	The "brain" that runs programs
PLL	Generates stable 8x clock signals	Keeps everything synchronized
DAC	Converts digital data to analog output	Lets the chip talk to real-world devices
Getting Your Hands Dirty: The Simulation Journey



<img width="1919" height="998" alt="image" src="https://github.com/user-attachments/assets/3d29b848-f951-4ecc-92d6-6f053f2eddbc" />


## Step 1: Setting Up Your Workspace
bash
```
# Get the code
git clone https://github.com/manili/VSDBabySoC
cd VSDBabySoC/src/module/

# Compile everything together
iverilog -o ../../output/babysoc_sim.out -I ../include *.v testbench.v
```
```

<img width="979" height="995" alt="image" src="https://github.com/user-attachments/assets/151e6979-0162-4585-b575-452453748b54" />


# Run the simulation
./../../output/babysoc_sim.out

# See what happened visually
gtkwave ../../output/babysoc_sim.vcd

```

## Step 2: What I Observed in the Waveforms
Reset Behavior:

All registers started from a clean state ✅

No unexpected values or floating signals

<img width="1918" height="999" alt="image" src="https://github.com/user-attachments/assets/68a944dd-97b2-4f23-9af6-15a7a055ddaa" />


## Clock Generation:

PLL produced a steady, reliable clock ✅

Perfect timing for driving the CPU and other components

## Data Flow:

Watched data travel from RVMYTH → through the system → to DAC ✅

Digital values successfully converted to analog-ready signals

Taking It Further: FPGA Synthesis with Yosys
Why Synthesis Matters
After proving our design works in simulation, the next step is synthesis—converting our human-readable Verilog into actual hardware gates. Think of it like translating a recipe into cooking instructions.

The Synthesis Recipe
bash
# Load the design files
read_verilog ./src/module/vsdbabysoc.v
read_verilog -I ./src/include ./src/module/rvmyth.v
read_verilog -I ./src/include ./src/module/clk_gate.v

# Load the "parts catalog" (standard cell libraries)
read_liberty -lib ./src/lib/avsdpll.lib
read_liberty -lib ./src/lib/avsddac.lib
read_liberty -lib ./src/lib/sky130_fd_sc_hd__tt_025C_1v80.lib

# Check everything is connected properly
hierarchy -check -top vsdbabysoc

# Do the actual synthesis magic
synth -top vsdbabysoc
dfflibmap -liberty ./src/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
opt
abc -liberty ./src/lib/sky130_fd_sc_hd__tt_025C_1v80.lib -script +strash;scorr;ifraig;retime;{D};strash;dch,-f;map,-M,1,{D}

# Clean up and save the result
flatten
clean -purge
write_verilog -noattr ./output/synth/vsdbabysoc.synth.v
Verifying the Synthesized Design
Here's the critical part—does our synthesized design still work correctly?
```
Post-Synthesis Simulation Steps
bash
# Copy necessary files
cd ~/Desktop/VSDBabySoC/src/module
cp ../gls_model/sky130_fd_sc_hd.v .
cp ../gls_model/primitives.v .
cp ../../output/post_synth_sim/vsdbabysoc.synth.v .
```
# Compile with gate-level models
```
iverilog -o ../../output/post_synth_sim/post_synth_sim.out \
-DPOST_SYNTH_SIM -DFUNCTIONAL -DUNIT_DELAY=#1 \
-I ../include -I . \
testbench.v
```

<img width="1918" height="1000" alt="image" src="https://github.com/user-attachments/assets/09b3ee25-59f4-4fd1-9c36-d2b21eff1476" />


# Run and verify
../../output/post_synth_sim/post_synth_sim.out
gtkwave post_synth_sim.vcd
Key Takeaways
✅ Pre-synthesis simulation confirmed our design logic works correctly
✅ Synthesis successfully converted RTL to gates without errors
✅ Post-synthesis simulation proved the gate-level netlist behaves identically to our original design
✅ Complete verification flow gives confidence for actual chip implementation

What Makes This Project Special
Real-world relevance: Uses the same tools and flows as industry

Complete coverage: From concept to gate-level implementation

Open source: Everything can be reproduced and modified

Educational focus: Perfect stepping stone to advanced SoC design

This hands-on experience with VSDBabySoC provides a solid foundation for understanding how modern chips are designed, verified, and prepared for manufacturing.

<img width="1919" height="998" alt="image" src="https://github.com/user-attachments/assets/8a32b738-9ae4-4410-941d-e4c8fd114da0" />


File Organization:

text
VSDBabySoC/
├── src/module/          # All Verilog source files
├── src/include/         # Header files  
├── lib/                 # Standard cell libraries
└── output/              # Simulation and synthesis results
This cleaner structure makes it much easier to follow and understand the complete design flow!
