<p align="center">
  <img src="./fpga-header.png" width="100%" alt="Shashank — FPGA / RTL Design Engineer at N Space Tech. Digital signal processing and embedded systems." />
</p>
<p align="center">
  <strong>From sampled signals to cycle-accurate RTL.</strong>
</p>
<p align="center">
  <a href="https://github.com/shashank194">GitHub</a> &nbsp;·&nbsp;
  <a href="#featured-engineering-projects">Projects</a> &nbsp;·&nbsp;
  <a href="#connect-with-me">Contact</a>
</p>

## About me

I’m Shashank, an FPGA / RTL Design Engineer at **N Space Tech**. My interests span digital electronics, embedded systems, and signal processing for digital communications.

I’m particularly interested in what happens between an ADC sample and a usable result. How many bits should a filter keep? What happens when the next stage stalls? Those questions shape how I think about RTL and verification.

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
| Programming languages | Verilog and SystemVerilog for hardware description; MATLAB for signal modeling |

## Featured engineering projects

**Proposed designs** · Each brief describes a design goal and a question to test. These are not published implementations or measured results.

<table width="100%">
  <tr>
    <td>
      <strong><code>01</code> &nbsp; FPGA-based FIR filter design</strong><br />
      Compare a direct-form pipeline with a folded implementation for symmetric coefficients.<br />
      <em>Verification question:</em> How many multipliers can coefficient symmetry save at the same sample rate, and what happens to latency?
      <!-- <br /><a href="FIR_REPO_URL">Repository</a> -->
    </td>
  </tr>
  <tr>
    <td>
      <strong><code>02</code> &nbsp; DSP decimation and interpolation</strong><br />
      Explore polyphase FIR structures for changing sample rates.<br />
      <em>Verification question:</em> Do tones near the band edge meet the alias and image rejection targets after conversion?
      <!-- <br /><a href="MULTIRATE_REPO_URL">Repository</a> -->
    </td>
  </tr>
  <tr>
    <td>
      <strong><code>03</code> &nbsp; Golay complementary sequence processing</strong><br />
      Correlate each sequence in a Golay pair with its own reference, then sum the aligned outputs.<br />
      <em>Verification question:</em> Do the nonzero-lag sidelobes cancel in the ideal case? What remains when the two paths have different gains?
      <!-- <br /><a href="GOLAY_REPO_URL">Repository</a> -->
    </td>
  </tr>
  <tr>
    <td>
      <strong><code>04</code> &nbsp; UART / SPI / AXI interface development</strong><br />
      Connect UART and SPI peripherals to an AXI4-Lite register bank with status flags and FIFOs.<br />
      <em>Verification question:</em> If the AXI write address and data arrive on different cycles, does each accepted write enqueue exactly one word?
      <!-- <br /><a href="INTERFACES_REPO_URL">Repository</a> -->
    </td>
  </tr>
  <tr>
    <td>
      <strong><code>05</code> &nbsp; ADC data acquisition and processing</strong><br />
      Buffer continuous ADC samples before streaming them into an FPGA processing pipeline.<br />
      <em>Verification question:</em> How long can the downstream logic stall before the FIFO fills, and how should software detect sample loss?
      <!-- <br /><a href="ADC_REPO_URL">Repository</a> -->
    </td>
  </tr>
</table>

## Engineering tools

- **RTL implementation and simulation** · Xilinx Vivado, QuestaSim
- **DSP modeling** · MATLAB / Simulink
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
  <!-- <br /><strong>LinkedIn:</strong> <a href="https://www.linkedin.com/in/YOUR_HANDLE/">Shashank</a> -->
</p>

<img src="https://komarev.com/ghpvc/?username=shashank194&amp;label=Profile%20views&amp;color=135BA5&amp;style=flat-square" alt="Estimated profile views, not unique visitors" />
