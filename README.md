# Digital-Circuit SIMATS
This Code for Digital Circuits Practiclas

---

> Historical README content is retained above. The following section is the current repository guide, added without removing existing material.

## Current repository guide (2026-12-02)

A collection of digital-circuit laboratory examples and reference documents. The repository currently includes VHDL source files, simulator project artefacts and course PDFs.

## Source examples

| File or folder | Subject |
|---|---|
| `1st And Gate/` | AND-gate practical material |
| `1st- 2nd Part OR GATE.vhd` | OR-gate VHDL example |
| `HALF ADDER .vhd` | Half-adder VHDL source |
| `FULL ADDER.vhd` | Full-adder VHDL source |

## Reference and simulator files

- `ECA02 Digital Lab Record.pdf` — laboratory record.
- `ECA02 Digital MANUAL_final.pdf` — course manual.
- `SIMULATION OF ... .mpf` and `.cr.mti` files — ModelSim project/session files.
- `vsim.wlf` and `work/` — simulator-generated waveform/work artefacts.

## Working with the examples

1. Open a VHDL source file in a VHDL-capable simulator such as ModelSim/Questa.
2. Create or open a simulator project and add the required source files.
3. Compile the design and create a testbench before running a simulation.
4. Record simulator version, testbench inputs and observed outputs when documenting results.

The repository index documents the files currently present; it does not claim that every source has been independently compiled or simulated in this update.
