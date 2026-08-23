# 32-bit RISC-V Single-Cycle Processor - Physical Design

**Author:** Muhammad Saleem
**Domain:** Digital IC Design & Verification 

This repository contains the physical design (ASIC layout) for a 32-bit RISC-V Single-Cycle Processor. The design was synthesized, placed, routed, and signed off using the **OpenLane 2** (LibreLane) RTL-to-GDSII flow targeting the **Skywater 130nm (sky130_fd_sc_hd)** standard cell library.

## Project Objective
The primary goal of this run was to find the absolute Pareto optimal balance between silicon area and clock frequency for a non-pipelined architecture. The flow was intentionally constrained using an area-first synthesis strategy to establish the physical limitations of the 130nm node for this specific RTL.

## Key Physical Metrics
* **Target Frequency:** 100 MHz (10 ns clock period)
* **Achieved Frequency (Typical/Nominal):** ~101.7 MHz (+0.17 ns Setup Slack at 
om_tt_025C_1v80)
* **Achieved Frequency (Worst-Case):** ~48.2 MHz (-5.74 ns Setup Slack at max_ss_100C_1v60)
* **Die Area:** 310.0 um x 310.0 um (96,100 um^2)
* **Core Area:** ~300.0 um x ~299.2 um (83,555.1 um^2)
* **Instance Count:** 14,339 standard cells
* **Core Utilization:** 66.89%

## Implementation Strategy
To push the layout to its absolute physical density limits, the following configuration was applied:
1. **Synthesis Strategy (`AREA 0`):** Prioritized the smallest possible standard cells to minimize the overall footprint of the logic.
2. **Absolute Floorplanning:** The die area was strictly bounded to 310x310 um to enforce a highly dense physical layout, reducing the physical distance between sequential elements.
3. **Resizer Optimizations:** To combat the signal degradation caused by the dense `AREA 0` logic, OpenROAD's timing optimizations (`PL_RESIZER_TIMING_OPTIMIZATIONS`) were enabled, dynamically inserting buffers to maintain signal integrity.

## Sign-Off Details
The design successfully passed physical verification and sign-off checks:
* **DRC (Design Rule Checks):** `0` Errors (Passed Magic and KLayout DRC)
* **LVS (Layout vs Schematic):** `0` Errors 
* **Antenna Violations:** `0` Violations
* **Max Slew Violations:** `0` Violations 
* **Max Capacitance Violations:** `0` Violations
* **Hold Timing (Worst Case):** `0` Violations (+0.26 ns Hold Slack)
* **Max Fanout Violations:** `36` Violations (Minor, non-critical)

## Architectural Limits
While the physical layout is structurally clean, the multi-corner Static Timing Analysis (STA) reported a **Worst Negative Slack (WNS) of -5.74 ns** in the slow-silicon worst-case corner (`max_ss_100C_1v60`). 

This establishes a maximum reliable frequency limit of roughly **48.2 MHz** across all conditions. In a single-cycle core, every instruction must traverse the entire processor (PC -> Memory -> Decode -> ALU -> Writeback) in a single clock tick. In 130nm technology, the electrical propagation delay through this specific area-optimized logic chain requires approximately ~20.7 nanoseconds. To safely break the 100 MHz barrier across all process corners, the RTL architecture must be updated to a pipelined design.
