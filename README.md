<p align="center">
  <img src="./fpga-header.png" width="100%" alt="Shashank — FPGA / RTL Design Engineer at N Space Tech. Digital signal processing and embedded systems." />
</p>
<p align="center">
  <strong>FPGA design for defence and aerospace</strong> · Real-time DSP · Hardware integration
</p>
<p align="center">
  <a href="https://shashank194.github.io/">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/shashank-c-r-924b83254/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="#featured-engineering-projects">Projects</a> &nbsp;·&nbsp;
  <a href="#professional-experience">Experience</a> &nbsp;·&nbsp;
  <a href="#education">Education</a> &nbsp;·&nbsp;
  <a href="#connect-with-me">Contact</a>
</p>

## About me

I’m **Shashank C R**, an FPGA Design Engineer working on **defence and aerospace projects** at [N Space Technology Pvt. Ltd.](https://www.nspacetech.in/). I design digital systems for video telemetry, telemetry boresight transmitters, gated integration and digital frequency synthesis.

I turn signal processing algorithms into synthesizable RTL and integrate them with data converters, memory and network interfaces. Two questions guide my verification work: Do the output samples match the reference model? What happens when the next stage stops accepting data?

## Featured engineering projects

### 10× polyphase FIR interpolator

I implemented a 100-tap filter in Verilog using ten phases of ten taps each. It raises the sample rate from **10 MSPS to 100 MSPS**.

- **Simulation:** All 5,400 RTL output samples matched the Python and C models across single-tone, mixed-tone, golden-vector and impulse tests.
- **Hardware:** I captured input and output waveforms, valid signals and saturation events on a ZC702 using the Vivado Integrated Logic Analyzer.

[View the FIR design and hardware results on LinkedIn](https://www.linkedin.com/posts/shashank-c-r-924b83254_fpga-veriloghdl-python-activity-7523427307206946816-mkfT)

### Four-channel AD9653 acquisition on Zynq-7000

I built an LVDS receiver that combines four 16-bit samples into a 64-bit AXI4-Stream transfer. An asynchronous FIFO connects the ADC and DMA clock domains.

**RTL simulation:** All 12 ADC-to-FIFO checks passed at 125 MSPS, including backpressure, overflow detection and reset recovery.

### RTL and analog IC design

- [**16-bit Verilog ALU**](https://www.linkedin.com/posts/shashank-c-r-924b83254_fpga-vlsi-rtldesign-activity-7398780430684082176-AGEG) — I simulated and synthesized arithmetic, logic and shift operations in Vivado, with flags for zero, carry, negative results and overflow.
- [**CMOS differential amplifier**](https://www.linkedin.com/posts/shashank-c-r-924b83254_differentialpairamplifierreportshashank-activity-7462422801472294912-LyuJ) — I designed an NMOS differential pair with a PMOS active load in Cadence Virtuoso. I checked the layout against the schematic and ran post-layout simulations with extracted parasitics.

## Professional experience

### FPGA Design Engineer · N Space Technology Pvt. Ltd.

**Defence and aerospace electronics** · Sep 2026 – Present

- **RTL development:** I write Verilog and SystemVerilog for pipelined datapaths, state machines and FIFOs, including the control logic for resets and clock domain crossings.
- **Signal processing:** I implement FIR filters, decimation, interpolation, FFT processing and Golay sequence correlation. I compare fixed-point results with MATLAB models to assess quantization error.
- **System integration:** I connect ADCs, DACs and STM32 controllers to FPGA logic, integrate Ethernet and UDP interfaces, and buffer samples in FIFOs and DDR3 memory.
- **Verification and implementation:** I build testbenches in QuestaSim and Vivado Simulator, check sample counts and data rates, review timing and utilization after implementation, and debug hardware with ILA captures.
- **Technical reviews:** I translate customer specifications into interface requirements, review schematics and component choices with hardware teams, and write design documents and test reports.

### VLSI Analyst · [Capgemini Engineering](https://www.capgemini.com/about-us/who-we-are/our-brands/capgemini-engineering/)

**Bengaluru** · Nov 2025 – May 2026

My focus was **RTL design and design verification**.

- **RTL design:** I implemented addition, subtraction, bitwise AND, OR and XOR, and logical shifts in synthesizable Verilog.
- **Design verification:** I simulated the RTL in Vivado and checked the result and status flags (zero, carry, negative and overflow) against the expected behaviour for each operation.
- **Debugging and synthesis:** I traced signals in testbench waveforms and inspected the synthesized netlist to see how Vivado mapped the RTL into hardware.

### System Design Engineer · Traxmic Solutions Pvt. Ltd.

**Bengaluru** · Dec 2024 – May 2025

I contributed to a **wearable biosignal acquisition prototype** that combined forehead EEG electrodes with a MAX30102 optical sensor for pulse monitoring (PPG).

- **Signal conditioning:** Our team used amplification and filtering to separate weak EEG signals from noise.
- **Embedded integration:** We assembled the prototype and interfaced the sensors with a microcontroller for real-time data acquisition.
- **Testing and documentation:** We reviewed EEG and PPG waveforms, investigated signal distortion and documented test results for design reviews.

### Java Intern · VaultofCodes

Oct 2023 – Nov 2023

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
| RTL design | Verilog, SystemVerilog, synchronous logic, pipelining, clock domain crossings and reset architecture |
| Digital verification | RTL testbenches, waveform debugging, synthesis and netlist inspection |
| Custom IC design | CMOS schematics, transistor matching, analog layout, DC and voltage corner analysis |
| Physical verification | Design rule checks (DRC), layout versus schematic (LVS), electrical rule checks (ERC), parasitic extraction and post-layout simulation |
| FPGA platforms | Zynq-7000 PS–PL integration, AXI4, AXI4-Lite, AXI4-Stream and DMA |
| Signal processing | Fixed-point arithmetic, multirate FIR filters, FFTs, power spectral density and correlation |
| Hardware interfaces | ADCs, DACs, LVDS, DDR3, STM32, UART, SPI, I²C, RS-422, Ethernet and UDP |
| FPGA IP | FIR Compiler, DDS Compiler, Clocking Wizard, FIFO Generator and Integrated Logic Analyzer |
| Software and modelling | C, Embedded C, Python and MATLAB |

## Engineering tools

- **RTL implementation and simulation** · Vivado, Quartus, XSim, QuestaSim
- **DSP modeling** · MATLAB / Simulink
- **Custom IC design and verification** · Cadence Virtuoso, Spectre, Assura/PVS, Quantus QRC
- **Schematic design and circuit simulation** · EasyEDA, LTspice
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
