<p align="center">
  <img src="./fpga-header.png" width="100%" alt="Shashank — FPGA / RTL Design Engineer at N Space Tech. Digital signal processing and embedded systems." />
</p>
<p align="center">
  <strong>From sampled signals to cycle-accurate RTL.</strong>
</p>
<p align="center">
  <a href="https://www.linkedin.com/in/shashank-c-r-924b83254/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="#featured-engineering-projects">Projects</a> &nbsp;·&nbsp;
  <a href="#professional-experience">Experience</a> &nbsp;·&nbsp;
  <a href="#education">Education</a> &nbsp;·&nbsp;
  <a href="#connect-with-me">Contact</a>
</p>

## About me

I’m **Shashank C R**, an FPGA Design Engineer at **N Space Tech**. I work on digital signal processing and RTL design, from capturing ADC samples to moving data through FPGA pipelines.

Two questions guide my verification work: Does the hardware produce the same samples as the reference model? What happens when the next stage stops accepting data?

## Featured engineering projects

### 10× polyphase FIR interpolator

I implemented a 100-tap filter in Verilog using ten phases of ten taps each. It raises the sample rate from **10 MSPS to 100 MSPS**.

- **Simulation:** All 5,400 RTL output samples matched the Python and C models across single-tone, mixed-tone, golden-vector and impulse tests.
- **Hardware:** I captured input and output waveforms, valid signals and saturation events on a ZC702 using the Vivado Integrated Logic Analyzer.

[View the FIR design and hardware results on LinkedIn](https://www.linkedin.com/posts/shashank-c-r-924b83254_fpga-veriloghdl-python-activity-7523427307206946816-mkfT)

### Four-channel AD9653 acquisition on Zynq-7000

I built an LVDS receiver that combines four 16-bit samples into a 64-bit AXI4-Stream transfer. An asynchronous FIFO connects the ADC and DMA clock domains.

**Verification status:** All 12 ADC-to-FIFO simulation checks passed at 125 MSPS, including backpressure, overflow detection and reset recovery. The design routed in Vivado 2026.1, but input hold timing remains open. I haven’t tested it on hardware.

### RTL and analog IC design

- [**16-bit Verilog ALU**](https://www.linkedin.com/posts/shashank-c-r-924b83254_fpga-vlsi-rtldesign-activity-7398780430684082176-AGEG) — I simulated and synthesized arithmetic, logic and shift operations in Vivado, with flags for zero, carry, negative results and overflow.
- [**CMOS differential amplifier**](https://www.linkedin.com/posts/shashank-c-r-924b83254_differentialpairamplifierreportshashank-activity-7462422801472294912-LyuJ) — I designed an NMOS differential pair with a PMOS active load in Cadence Virtuoso. I checked the layout against the schematic and ran post-layout simulations with extracted parasitics.

## Professional experience

| Role | Organization | Period |
| :--- | :--- | :--- |
| FPGA Design Engineer | N Space Tech | Sep 2026 – Present |
| Analyst · VLSI | Capgemini Engineering | Nov 2025 – May 2026 |
| System Design Engineer | Traxmic Solutions | Dec 2024 – May 2025 |
| Java Intern | VaultofCodes | Oct 2023 – Nov 2023 |

## Education

**Bachelor of Engineering in Electronics and Communication Engineering**<br />
New Horizon College of Engineering, Bengaluru · 2021–2025

## Technical expertise

<p>
  <img src="https://img.shields.io/badge/RTL-SystemVerilog-125BA4?style=flat-square&amp;labelColor=0C223C" alt="RTL: SystemVerilog" />
  <img src="https://img.shields.io/badge/SoC-Zynq-125BA4?style=flat-square&amp;labelColor=0C223C" alt="SoC: Zynq" />
  <img src="https://img.shields.io/badge/DSP-Multirate-125BA4?style=flat-square&amp;labelColor=0C223C" alt="DSP: Multirate" />
</p>

| Area | Engineering focus |
| :--- | :--- |
| HDL &amp; RTL design | Synchronous logic, state machines, pipelining, simulation and verification |
| FPGA platforms | Xilinx Zynq SoC, processing system (PS) and programmable logic (PL) partitioning |
| DSP &amp; signal processing | Fixed-point arithmetic, FIR filters, decimation, interpolation, ADC/DAC interfacing |
| Communication protocols | AXI4, AXI4-Lite, AXI4-Stream, UART, SPI, I²C, Ethernet |
| EDA &amp; development tools | FPGA synthesis and implementation, RTL simulation, signal modeling and circuit analysis |
| Programming languages | Verilog and SystemVerilog for hardware design; Python, C and MATLAB for reference models |

## Engineering tools

- **RTL implementation and simulation** · Vivado, XSim, QuestaSim
- **DSP modeling** · MATLAB / Simulink
- **Schematic design and circuit simulation** · Cadence Virtuoso, Spectre, EasyEDA, LTspice
- **Development environment** · Git, Linux

## GitHub statistics

<p align="center">
  <a href="https://github.com/shashank194?tab=overview"><img src="https://streak-stats.demolab.com/?user=shashank194&amp;background=071527&amp;border=1A3959&amp;ring=408CFF&amp;fire=58DEEE&amp;currStreakNum=EAF6FF&amp;sideNums=EAF6FF&amp;currStreakLabel=58DEEE&amp;sideLabels=58DEEE&amp;dates=BCD2EA" alt="GitHub contributions and current and longest contribution streaks" /></a>
</p>

<details>
<summary>Most-used languages in public repositories</summary>

<p align="center">
  <a href="https://github.com/shashank194?tab=repositories"><img src="https://github-readme-stats.vercel.app/api/top-langs/?username=shashank194&amp;layout=compact&amp;bg_color=071527&amp;title_color=58DEEE&amp;text_color=BCD2EA&amp;icon_color=408CFF&amp;border_color=1A3959" alt="Language distribution based on public repository code" /></a>
</p>

Language share reflects published code, not proficiency. The card needs public source files to display a breakdown.

</details>

## Current focus

- **Fixed-point DSP** — choosing coefficient widths and accumulator guard bits, then comparing the RTL output with a numerical reference.
- **Zynq architecture** — deciding which control tasks belong in the PS and which sample-rate operations belong in the PL.
- **Stream verification** — checking that each AXI4-Stream transfer occurs only when `TVALID` and `TREADY` are high, with data held stable during stalls.

## Connect with me

I’m interested in exchanging design notes on FPGA signal chains, RTL verification, and hardware interfaces.

<p>
  <strong>Email:</strong> <a href="mailto:shashankcr194@gmail.com">shashankcr194@gmail.com</a><br />
  <strong>Phone:</strong> <a href="tel:+919019756643">+91 90197 56643</a><br />
  <strong>GitHub:</strong> <a href="https://github.com/shashank194">@shashank194</a>
  <br /><strong>LinkedIn:</strong> <a href="https://www.linkedin.com/in/shashank-c-r-924b83254/">Shashank C R</a>
</p>

<img src="https://komarev.com/ghpvc/?username=shashank194&amp;label=Profile%20views&amp;color=135BA5&amp;style=flat-square" alt="Estimated profile views, not unique visitors" />
