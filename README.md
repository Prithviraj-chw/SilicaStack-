# SilicaStack

**A full-stack semiconductor-to-ISA simulation platform — from raw sand to running programs, in one connected workspace.**

![Status](https://img.shields.io/badge/status-active%20development-blue) ![License](https://img.shields.io/badge/license-MIT-green) ![Focus](https://img.shields.io/badge/domain-EDA%20%7C%20VLSI%20%7C%20Computer%20Architecture-orange)

> **Suggested GitHub Repo:** `silicastack` (`github.com/<your-username>/silicastack`)\
> **One-line GitHub Description:** *End-to-end educational EDA workspace connecting wafer fabrication physics to digital logic, microarchitecture, and software execution.*

---

## Vision

Existing educational tools each cover a single slice of the computing stack:

* **Nand2Tetris** (gates → software)
* **Logisim / CircuitVerse** (digital logic)
* **SPICE tools** (analog/circuit simulation)
* **OpenLane + SkyWater PDK** (RTL → physical layout)

**SilicaStack** bridges the missing link by connecting **physical layers directly to logical layers** inside one unified environment—combining the feel of MATLAB, a schematic editor, and a virtual cleanroom.

### The "Golden Thread"

Every layer consumes the output of the layer below it:

```text
Worse lithography setting
  → Transistors print with greater dimension variation
    → Gates become slower and leakier
      → CPU maximum clock speed drops
        → The exact same program runs slower
```

---

## The 8-Layer Stack

| Layer | What the student does | Simulation approach | Output passed upward |
| :--- | :--- | :--- | :--- |
| **1. Materials** | Sand → polysilicon → ingot | Purity & crystal-growth models | Wafer quality, defect density |
| **2. Wafer Fab** | Oxidation, lithography, etching, doping | Process models, FFT-based optics | Transistor dimensions, yield |
| **3. Device Physics** | Characterize resulting transistors | MOSFET equations ($I\text{–}V$ curves, $V_{th}$) | Transistor model parameters |
| **4. Circuits** | Build inverters, NAND, flip-flops | SPICE-style solver | Gate delay, dynamic/static power |
| **5. Digital Logic** | ALU, registers, multiplexers | Event-driven logic simulator | Functional blocks with timing |
| **6. Microarchitecture** | Datapath, control unit, pipeline, cache | Cycle-accurate simulator | Working CPU design |
| **7. ISA & Assembler** | Define instructions, write assembler | Simple RISC-V-like ISA | Machine code |
| **8. Software** | Run programs (tiny OS, demos, games) | Instruction-set simulator (ISS) | Performance, power, & cost report |

---

## Current Focus: Minimum Viable Product (Vertical Slice)

Rather than building all 8 layers to full depth at once, our first 3–4 month milestone is a **thin, complete vertical slice** through the stack:

1. **Lithography simulator** that prints a transistor gate pattern.
2. **Simple MOSFET model** whose parameters depend on the printed gate length.
3. **NAND gate** whose propagation delay is derived from that transistor.
4. **4-bit adder** built from those gates, reporting its maximum clock frequency.

*Goal:* Move one lithography slider and immediately watch the 4-bit adder's maximum speed change.

---

## Planned Workspace Features

* **Schematic & Layout Editor:** Interactive circuit and simplified chip layout views.
* **Scripting Console (Python):** Automate sweeps, extract parameters, and plot curves.
* **Cross-Layer Waveform Viewer:** Inspect signals from transistor currents up to CPU registers.
* **Single Project File:** One portable file capturing the entire stack configuration.
* **Report Panel:** Live summary of yield, estimated cost, max clock speed, power, and IPC.
* **Challenge Mode:** Design constraints such as *"Build a CPU under \$X with 80% yield"* or *"Maximize clock speed under a fixed power budget."*

---

## Tech Stack

| Component | Technology |
| :--- | :--- |
| **Frontend** | React, Canvas/WebGL, Three.js (3D wafer cross-sections) |
| **Core Engines** | Python (NumPy/SciPy) for rapid prototyping → Rust / C++ compiled to WebAssembly (WASM) |
| **Reused Open-Source Tools** | `ngspice` (circuits), `Verilator` / `Yosys` (digital), SkyWater PDK parameters (realistic baselines) |
| **Backend (Planned)** | User accounts, saved project files, classroom dashboards |

---

## Roadmap

* **Year 1:** Lithography simulator → MOSFET behavior. Prove the "golden thread."
* **Year 2:** Circuits and logic layers — build gates and an ALU from simulated transistors.
* **Year 3:** Microarchitecture and simple ISA — a working 8/16-bit CPU running real programs.
* **Year 4:** Early layers (sand → wafer), yield & cost modeling, and Challenge Mode.
* **Year 5:** Classroom release — curriculum packs, teacher dashboards, open-source ecosystem, optional AI tutor.

---

## ECE Subjects Covered

Semiconductor physics • Device physics • VLSI fabrication • Analog & digital electronics • Signals & systems (optics as Fourier filtering) • Computer architecture • Assembly & embedded software • Probability & statistics (yield) • Optimization & ML

---

## Design Principles & Honest Trade-offs

* **Educational Approximations:** Real fab/foundry data is proprietary; simplified physics models will be clearly labeled.
* **Intentional Scale:** Target tiny CPUs (a few thousand transistors) to keep simulation interactive in the browser/desktop.
* **Contract-First Interfaces:** Strict JSON/schema boundaries between every layer (e.g., *lithography outputs a feature-size distribution; device physics consumes it*).
* **Vertical Before Horizontal:** Keep every layer thin and connected before deepening individual solvers.

---

## Suggested Repository Layout

```text
silicastack/
├── core/          # Python prototypes & future Rust/C++ WASM solvers
│   ├── litho/
│   ├── device/
│   ├── circuit/
│   └── logic/
├── web/           # React + Three.js workspace frontend
├── schemas/       # Cross-layer data interface specifications
├── examples/      # Vertical slice demos (e.g., litho-to-4bit-adder)
└── docs/          # Architecture notes, physics assumptions, curriculum
```

---

## Contributing

SilicaStack is an ambitious, multi-year effort and welcomes contributors across semiconductor physics, EDA tooling, frontend graphics, and ECE education.

1. Fork the repository
2. Create a feature branch (`git checkout -b feat/litho-optics`)
3. Commit your changes (`git commit -m "Add FFT gate pattern model"`)
4. Open a Pull Request

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
