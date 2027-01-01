<div align="center">

![Native Terminal](https://gitascii.com/api/Sanuka-cmd-net?preset=1&template=native)

# Sanuka Nethmira Amarasekara

### FPGA / RTL Design Engineer

**Post-Quantum Cryptography · AI Hardware · RISC-V Microarchitecture**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-connect-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sanuka-nethmira-amarasekara/)
[![Website](https://img.shields.io/badge/Website-visit-111827)](https://sanukanethmiraamarasekara.space-z.ai/)
![Open to work](https://img.shields.io/badge/open%20to-junior%20FPGA%20%2F%20RTL%20roles-success)

</div>

---

## About

I am a Software Engineering undergraduate from Sri Lanka and a self-taught digital design engineer. I build FPGA systems in Verilog and SystemVerilog, from reference model and RTL through verification and timing closure.

## Featured Projects

### 🔐 [ML-KEM Core](https://github.com/Sanuka-cmd-net/mlkem-github): post-quantum key encapsulation (FIPS 203)

KeyGen, Encaps and Decaps for ML-KEM-512, 768 and 1024 on one core with shared engines. Built with AI assistance.

| NIST ACVP sample vectors | Clock | Resources (Artix-7) | ML-KEM-768 Decaps |
|---|---|---|---|
| **240 / 240** in simulation | 100 MHz | 12.5K LUT · 17 DSP · 12 BRAM | 0.42 ms |

### 🧠 [Tiny-LLM-FPGA](https://github.com/Sanuka-cmd-net/tiny-llm-fpga): a transformer language model fully on-chip

A 260K-parameter model in integer Verilog, with weights and KV cache in block RAM. No CPU and no external memory.

| Correctness | Clock | Resources (Artix-7) | Speed |
|---|---|---|---|
| **64 / 64** tokens bit-exact | 100 MHz | 49.7K LUT · 543 DSP · 187 BRAM | ~15,400 cycles per token |

### 🪷 [LOTUS OMNI](https://github.com/Sanuka-cmd-net/lotus-omni): out-of-order RISC-V CPU with a tensor unit

A 4-wide RV64I core with register renaming, TAGE branch prediction, caches, a 2-D mesh network-on-chip and dual 8×8 systolic arrays (BF16 / INT8, 2:4 sparsity).

| Tensor test | Clock | Resources (Artix-7) | Timing |
|---|---|---|---|
| **64 / 64** pass | 80 MHz | 55.4K LUT · 64 DSP · 17 BRAM | WNS +0.141 ns, 0 failing endpoints |

> All results come from simulation and Vivado implementation. These designs have not yet run on a physical board.

## Skills

| Area | Experience |
|---|---|
| **RTL design** | Verilog, SystemVerilog, FSMs, pipelining, latch-free synthesizable coding |
| **CPU architecture** | Out-of-order execution, renaming, reorder buffer, branch prediction, caches |
| **AI hardware** | Systolic arrays, BF16 / INT8 arithmetic, sparsity, integer transformer inference |
| **Cryptography hardware** | ML-KEM, Keccak / SHA-3, NTT, modular arithmetic |
| **Interconnect** | 2-D mesh NoC, XY routing, credit-based flow control, AXI4-Lite |
| **Verification** | Self-checking testbenches, Python reference models, SystemVerilog assertions |
| **Implementation** | Vivado synthesis, place and route, static timing analysis, XDC constraints |

**Tools:** Vivado 2025.2 · XSim · Icarus Verilog · Python · Git

## How I Work

1. **Reference model first.** Know the correct answer before writing the hardware.
2. **Test block by block,** then test the whole system.
3. **Treat timing as part of the design,** not a final clean-up step.
4. **Report limits honestly,** including what has not been tested.

## Research

**Preprint (Zenodo, 2026):** [A Scalable 5 kW Microwave Discharge Plasma (MDPP) Source for Next-Generation EUV Lithography](https://doi.org/10.5281/zenodo.24128822). A concept proposal for further modelling and experiment.

---

<div align="center">

**Open to junior RTL / FPGA roles, internships and collaborations. Remote or relocation.**

</div>
