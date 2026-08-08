<div align="center">

# Sanuka Nethmira Amarasekara

### Digital IC / RTL Design Engineer
**CPU Microarchitecture · AI Accelerators · Networks-on-Chip · Memory Subsystems · FPGA Implementation**

*Designing, verifying and timing-closing silicon-ready hardware — from microarchitecture
specification to post-route sign-off.*

[![Flagship](https://img.shields.io/badge/flagship-LOTUS%20OMNI-blueviolet)](https://github.com/Sanuka-cmd-net/lotus-omni)
[![Timing](https://img.shields.io/badge/timing-closed%20%40%2080%20MHz-success)](https://github.com/Sanuka-cmd-net/lotus-omni)
[![RTL](https://img.shields.io/badge/RTL-SystemVerilog-blue)]()
[![FPGA](https://img.shields.io/badge/FPGA-Xilinx%20Artix--7-orange)]()
[![License](https://img.shields.io/badge/license-MIT-green)](https://github.com/Sanuka-cmd-net/lotus-omni)

</div>

---

## Contents

- [About](#about)
- [Featured Project — LOTUS OMNI](#featured-project--lotus-omni)
- [Timing-Closure Case Study](#timing-closure-case-study)
- [Breadth of Work](#breadth-of-work)
- [Skills Matrix](#skills-matrix)
- [Design & Verification Philosophy](#design--verification-philosophy)
- [Toolchain](#toolchain)
- [Journey](#journey)
- [Currently Exploring](#currently-exploring)
- [Contact](#contact)

---

## About

I am a **self-taught digital design engineer** who builds complete hardware systems
end-to-end. My focus is the intersection of **general-purpose CPU design** and
**AI acceleration**: superscalar out-of-order RISC-V pipelines, systolic tensor engines,
on-chip interconnects, and the memory hierarchies that feed them.

Everything I publish is **real, tool-proven hardware** — synthesised, simulated and
timing-closed with Xilinx Vivado, and documented to tape-out standard (per-module
mathematics, worked numerical examples, and full fix histories).

---

## Featured Project — LOTUS OMNI

A 4-wide superscalar **out-of-order RISC-V (RV64I)** processor fused with a dual 8×8
**systolic tensor accelerator** (BF16 / INT8), 2:4 structured sparsity, **TAGE** branch
prediction, a 3-level cache hierarchy, and a congestion-aware **2-D mesh NoC** —
implemented and **timing-closed @ 80 MHz** on a Xilinx Artix-7 FPGA.

**Microarchitecture at a glance**

| Subsystem | Implementation |
|---|---|
| Front-end | 16-wide fetch · L1I · TAGE (bimodal + T1–T3 + BTB + GHR-snapshot FIFO) |
| Out-of-order core | Checkpointed renamer (8 snapshots) · partitioned RS · 32-entry ROB · 128×64b 8R/4W PRF |
| Execution | 4 issue ports: ALU · Branch · AGU/LSQ · Tensor/CSR, 4-port CDB |
| Memory | L1I + write-back L1D (full 512-bit line) + PLRU L2 · stride prefetcher |
| Tensor | Dual 8×8 outer-product systolic arrays (BF16+INT8) · 2:4 sparsity · CPU-priority arbiter |
| Interconnect | 5-port XY-mesh NoC · credit-based flow gates · PID throttle |

**Verified results (post-route)**

| Metric | Value |
|---|---|
| Timing | WNS **+0.141 ns** · WHS +0.020 ns · **0 failing / 157,103 endpoints** |
| Tensor | 8×8 MATMUL **PASS 64/64** (self-checking simulation) |
| Resources | 55.4k LUT · 38.2k FF · 17 BRAM · 64 DSP · **0 latches** |

🔗 [Repository](https://github.com/Sanuka-cmd-net/lotus-omni) ·
[Architecture Document](https://github.com/Sanuka-cmd-net/lotus-omni/blob/main/Docs%20and%20Reports/Architecture.md)

---

## Timing-Closure Case Study

A documented campaign took LOTUS OMNI from deeply negative slack to timing-closed:

| Stage | WNS (ns) | Dominant fix |
|---|---|---|
| Baseline | −7.019 | PRF combinational priority arbitration |
| +PRF | −4.304 | Registered one-hot grant arbitration |
| +ALU | −3.345 | EX1/EX2 pipeline split (register the operands) |
| +Renamer/TAGE | −2.282 | Renamer output registration · pipelined TAGE training |
| +RS | −1.739 | Pure-arithmetic occupancy (removed comparator clamps) |
| +ROB/PMU/LSQ | −0.952 | Registered CDB→ROB · counter pipelining · registered drain |
| **Final** | **+0.141** | Tensor subsystem + L1D full-line absorbed, still positive |

---

## Breadth of Work

| Domain | Representative work |
|---|---|
| CPU microarchitecture | OoO/superscalar pipelines · renaming · ROB/RS · TAGE |
| AI acceleration | Systolic arrays · BF16/INT8 MACs · sparsity engines · GEMM tiling |
| Interconnect | 2-D mesh NoC · flit protocols · credit-based flow control |
| Memory | L1/L2 caches · write-back policies · prefetchers · arbiters |
| Verification | Self-checking testbenches · SVA/formal assertions |
| Implementation | Synthesis · P&R · STA · timing closure · DSP/BRAM/LUTRAM inference |

---

## Skills Matrix

| Category | Skills |
|---|---|
| **HDL** | SystemVerilog (RTL + testbench + SVA) |
| **Microarchitecture** | OoO execution · register renaming · branch prediction · memory hierarchy · NoC |
| **Arithmetic** | Saturating MAC · BF16 exp/mantissa pipelines · sequential dividers |
| **Timing** | STA · pipeline-register insertion · arithmetic decoupling · registered arbitration |
| **ASIC-portable style** | Synchronous resets · reset-free SRAM · one-hot arbitration · latch-free coding |
| **Tools** | Vivado (synth/P&R/STA) · XSim · Git/GitHub · Mermaid/draw.io |

---

## Design & Verification Philosophy

1. **Verify first.** Every block ships with a self-checking testbench or formal assertions.
2. **Close timing by design.** Critical paths are budgeted and registered, not fixed after the fact.
3. **Document like tape-out.** Each module carries its mathematics, a worked example and a fix history.
4. **Build for silicon.** FPGA is the prototype; the RTL remains ASIC-portable.

---

## Toolchain

Xilinx Vivado 2025.2 (synthesis / implementation / STA) · XSim · SystemVerilog ·
Git / GitHub · Mermaid & draw.io for architecture documentation

---

## Journey

| Period | Milestone |
|---|---|
| 2025 | Began self-study of RISC-V ISA and digital design |
| 2025–26 | Built front-end, OoO back-end, memory hierarchy, tensor subsystem |
| 2026 | Timing-closure campaign (−7.019 → +0.141 ns) · tensor verified 64/64 |
| 2026 | Open-sourced LOTUS OMNI with full documentation and reports |

---

## Currently Exploring

- Decoder-driven tensor issue (compiler → tensor ISA)
- Multi-outstanding tensor memory and a pipelined arbiter
- 2→4 issue scaling and multi-core NoC topologies

---

## Contact

- **Email:** ______________________
- **LinkedIn:** ______________________
- **Portfolio:** ______________________

<div align="center">

*Open to internships, junior RTL / digital-design roles, and FPGA / AI-accelerator collaborations.*

</div>