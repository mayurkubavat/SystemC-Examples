# SystemC Learning Repository

A progressive learning path through SystemC and UVM-SystemC, from basic modules to complete verification environments with Verilator RTL co-simulation. Includes an APB3 slave testbench and a DMA engine testbench with AXI4-Lite master interface.

## Prerequisites

- **SystemC 3.0+** — [Accellera download](https://systemc.org/downloads/standards/)
- **UVM-SystemC 1.0-beta6 or later** — [GitHub](https://github.com/accellera-official/uvm-systemc) (required for `projects/`)
- **CMake 3.14+**
- **C++17 compiler** (g++ or clang++)
- **CRAVE** *(optional)* — [GitHub](https://github.com/accellera-official/crave), constrained-random stimulus (`projects/crave_rand`)
- **FC4SC** *(optional)* — [GitHub](https://github.com/accellera-official/fc4sc), functional coverage (`projects/fc4sc_cov`)
- **Verilator 5+** *(optional)* — for RTL co-simulation
- **GTKWave** *(optional)* — for viewing VCD waveforms

> **macOS ARM64 note:** build UVM-SystemC with its CMake flow; that needs no patch on Apple Silicon. Only the older autotools `configure` flow needs the change described in [accellera-official/uvm-systemc#346](https://github.com/accellera-official/uvm-systemc/issues/346).

## Build

### Examples only (no UVM required)

```bash
mkdir build && cd build
cmake .. -DSYSTEMC_HOME=/path/to/systemc
make
```

### With UVM testbench (SystemC model DUT)

```bash
cmake .. -DSYSTEMC_HOME=/path/to/systemc -DUVM_SYSTEMC_HOME=/path/to/uvm-systemc
make
```

### With constrained-random and coverage examples

```bash
cmake .. -DSYSTEMC_HOME=/path/to/systemc -DUVM_SYSTEMC_HOME=/path/to/uvm-systemc \
         -DCRAVE_HOME=/path/to/crave -DFC4SC_HOME=/path/to/fc4sc
make
```

Each of `projects/crave_rand` and `projects/fc4sc_cov` is built only when its library is found.

### Run the regression

Every example and testbench that was built is registered as a ctest test. A UVM testbench fails its test when the report summary counts a `UVM_ERROR` or `UVM_FATAL`.

```bash
ctest --test-dir build --output-on-failure
```

### With RTL DUT (via Verilator)

```bash
cmake .. -DSYSTEMC_HOME=/path/to/systemc -DUVM_SYSTEMC_HOME=/path/to/uvm-systemc -DUSE_RTL=ON
make
```

The same UVM testbench runs against either the SystemC behavioral model or the Verilated RTL — controlled by the `USE_RTL` flag.

## Learning Progression

### 1. Hello World (`examples/01_hello_world`)

Your first SystemC program. Introduces `SC_MODULE`, `SC_CTOR`, and `sc_main`.

```bash
./build/examples/01_hello_world/hello_world
```

### 2. OR Gate (`examples/02_or_gate`)

Combinational logic with `SC_METHOD`, port binding, sensitivity lists, and VCD waveform tracing.

```bash
./build/examples/02_or_gate/or_gate
gtkwave orGate.vcd   # view waveforms
```

### 3. AND Gate (`examples/03_and_gate`)

Introduces `sc_logic` (4-state: 0, 1, X, Z) instead of `bool`, important for modeling uninitialized hardware values.

```bash
./build/examples/03_and_gate/and_gate
```

### 4. APB Slave Verification (`projects/apb`)

A complete UVM-SystemC testbench verifying an AMBA APB3 slave with a 16x32-bit register file. Demonstrates transaction-level verification methodology: driver, monitor, scoreboard, sequences, and config_db-based virtual interface passing.

```bash
./build/projects/apb/sim
gtkwave apb_slave.vcd   # view APB bus waveforms
```

**APB testbench architecture:**

```
sc_main (top.cpp)
 +-- clk, resetn, reset_gen
 +-- apb_if (signal-level interface)
 +-- apb_slave DUT (SystemC model or Verilated RTL)
 +-- uvm::run_test("apb_rw_test")
      +-- apb_env
           +-- apb_master_agent
           |    +-- apb_sequencer
           |    +-- apb_master_driver  --> drives apb_if
           |    +-- apb_monitor        --> observes apb_if
           +-- apb_scoreboard         <-- analysis port from monitor
```

### 5. DMA Engine Verification (`projects/dma`)

A single-channel DMA engine with APB3 slave (register programming) and AXI4-Lite master (data transfers) interfaces. The UVM-SystemC testbench reuses the APB agent from `projects/apb` and adds a reactive AXI4-Lite slave agent with memory model. Extensively commented for DV engineers and students learning SystemC.

```bash
# SystemC behavioral model
./build/projects/dma/dma_sim

# Verilator RTL co-simulation (rebuild with -DUSE_RTL=ON)
./build/projects/dma/dma_sim

gtkwave dma_engine.vcd   # view AXI + APB waveforms
```

**DMA register map:**

| Offset | Register   | Description                           |
|--------|-----------|---------------------------------------|
| 0x00   | SRC_ADDR  | Source address for DMA read           |
| 0x04   | DST_ADDR  | Destination address for DMA write     |
| 0x08   | XFER_LEN  | Number of 32-bit words to transfer    |
| 0x0C   | CTRL      | bit 0: START, bit 1: IRQ_EN          |
| 0x10   | STATUS    | bit 0: BUSY, bit 1: DONE, bit 2: ERR |

**DMA testbench architecture:**

```
sc_main (top.cpp)
 +-- clk, resetn, reset_gen
 +-- apb_if (APB signal interface)
 +-- axi_lite_if (AXI4-Lite signal interface)
 +-- dma_engine DUT (SystemC model or Verilated RTL)
 +-- uvm::run_test("dma_simple_xfer_test")
      +-- dma_env
           +-- apb_master_agent (reused from projects/apb)
           |    +-- apb_sequencer
           |    +-- apb_master_driver  --> drives apb_if (register writes)
           |    +-- apb_monitor        --> observes apb_if
           +-- axi_lite_slave_agent (reactive — no sequencer)
           |    +-- axi_lite_slave_driver  --> responds to AXI requests
           |    +-- axi_lite_monitor       --> observes AXI bus
           +-- memory_model               <-- backing store for AXI slave
           +-- dma_scoreboard             <-- verifies AXI writes vs expected
```

**Key SystemC concepts demonstrated:**
- SC_METHOD vs SC_THREAD process types and when to use each
- Delta cycle semantics and `wait(SC_ZERO_TIME)` for process alignment
- Reactive (responder) agent pattern without a sequencer
- AXI4-Lite valid/ready handshake protocol
- Cross-project component reuse (APB agent shared between projects)

### 6. Constrained-Random Stimulus with CRAVE (`projects/crave_rand`)

UVM-SystemC has no `randomize()`. CRAVE adds a constraint solver, and its `crave2uvm` adapter provides `uvm_randomized_sequence_item`. The ALU transaction declares `crv_variable` fields (SV `rand`) and `crv_constraint` members (SV `constraint`), for example "never divide by zero" and "no underflow on SUB". One sequence uses `randomize()`, another adds inline constraints with `randomize_with()` (SV `` `uvm_do_with``). The driver acts as a reference model and flags any item that breaks a constraint.

```bash
./build/projects/crave_rand/crave_rand_sim        # random seed
./build/projects/crave_rand/crave_rand_sim 1234   # reproducible seed
```

### 7. Functional Coverage with FC4SC (`projects/fc4sc_cov`)

FC4SC brings SV-style covergroups to C++: `COVERPOINT`, `bin`, `bin_array`, `illegal_bin`, and `cross`. A `uvm_subscriber` samples a covergroup for every bus transaction, checks a 100% coverage goal in `report_phase`, and writes the results as UCIS XML, the Accellera coverage interchange format.

```bash
./build/projects/fc4sc_cov/fc4sc_cov_sim [seed] [num_items] [goal]
# writes fc4sc_cov_results.xml in the working directory
```

**Coverage regression.** One long run is not how coverage is closed in practice: many short runs with different seeds are merged. `scripts/cov_regress.py` runs the simulation once per seed, merges the UCIS XML files with [pyucis](https://github.com/fvutils/pyucis) (`pip install pyucis`) and prints the merged report. FC4SC itself cannot merge runs.

```bash
scripts/cov_regress.py build                      # 16 seeds, 8 items each
scripts/cov_regress.py build --seeds 4 --items 6  # too few: reports the holes, exits 1
# writes build/cov_regress/seed_<n>/fc4sc_cov_results.xml and build/cov_regress/merged.xml
```

The covergroup sets `cross_num_print_missing`, so the cross bins which were not hit are written as well. Cross coverage is only right with an FC4SC that names the cross bins in the XML file (the `development` branch of [mayurkubavat/fc4sc](https://github.com/mayurkubavat/fc4sc)); upstream FC4SC writes them without names, and UCIS tools then count the whole cross as one bin.

### 8. Full-Stack RTL Closure (`projects/verilator_apb_timer`)

Combines Verilator SystemC RTL co-simulation (`apb_timer.sv`), UVM-SystemC RAL with automatic FC4SC register/bit/address-map covergroups (`uvm_fc4sc_reg_block`), CRAVE constrained-random sequence items (`uvm_randomized_sequence_item` + `analyse_contradiction()` / `inactive_soft_constraints()`), typed Verilator C++ register backdoors (`uvm_cpp_reg_backdoor`), and strict UCIS 1.0 XML output. Optional fault-injected RTL binaries (`verilator_apb_timer_bug1..3`) evaluate bug-detection latency across W1C, prescaler, and periodic-reload defects.

```bash
./build/projects/verilator_apb_timer/verilator_apb_timer_sim --mode crave --seed 1
./build/projects/verilator_apb_timer/verilator_apb_timer_sim --mode unconstrained --seed 1
```

## Project Structure

```
examples/                Progressive SystemC examples
  01_hello_world/        SC_MODULE basics
  02_or_gate/            Combinational logic, VCD tracing
  03_and_gate/           4-state logic (sc_logic)
projects/
  apb/                   APB3 slave UVM verification environment
    rtl/                 SystemC DUT model + signal interface
    rtl/verilog/         Verilog RTL DUT (for Verilator)
    agents/              Master driver, monitor, agent
    env/                 Environment, scoreboard, transactions
    sequences/           Write/read stimulus sequences
    test/                UVM test classes
    top/                 Top-level entry point (sc_main)
  dma/                   DMA engine UVM verification environment
    rtl/                 SystemC DUT model + AXI4-Lite interface
    rtl/verilog/         Verilog RTL DUT (for Verilator)
    agents/              AXI4-Lite slave driver, monitor, agent
    env/                 Environment, scoreboard, memory model
    sequences/           DMA transfer sequences (reuses APB transactions)
    test/                UVM test classes
    top/                 Top-level entry point (sc_main)
  crave_rand/            CRAVE constrained-random stimulus (uvm_randomized_sequence_item)
  fc4sc_cov/             FC4SC functional coverage with UCIS XML output
  verilator_apb_timer/   Full-stack Verilator RTL + UVM RAL + CRAVE + FC4SC closure
cmake/                   CMake modules (FindSystemC)
docs/plans/              Design and implementation documents
```


## Companion Tutorial Series

Step-by-step explanations for these modules, TLM-2.0 patterns, and UVM-SystemC testbenches are published on [Architecture & Design Verification](https://dvhandbook.blogspot.com/):

- [SystemC Tutorial Series Hub (25 Parts)](https://dvhandbook.blogspot.com/p/systemc.html) — Foundations, RTL Patterns, TLM-2.0, and UVM-SystemC.
- [Part 1: Modules, Ports & Signals](https://dvhandbook.blogspot.com/2026/03/1-systemc-tutorial-modules-ports-signals.html) — Starting point for the series.
