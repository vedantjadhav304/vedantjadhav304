<div align="center">

<!-- Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:0f3460,100:00b4d8&height=180&section=header&text=Vedant%20Jadhav&fontSize=52&fontColor=ffffff&fontAlignY=38&desc=Embedded%20Systems%20%7C%20Edge%20AI%20%7C%20Industrial%20IoT%20%7C%20Hardware%20Security&descAlignY=60&descSize=16" width="100%" alt="Vedant Jadhav Banner"/>

<!-- Self-hosted Contact Badges (100% reliable) -->
<p>
  <a href="https://www.linkedin.com/in/vedantjadhavembedded">
    <img src="./assets/linkedin.svg" height="32" alt="LinkedIn: vedantjadhavembedded"/>
  </a>
  &nbsp;
  <a href="mailto:vedantjadhav304@gmail.com">
    <img src="./assets/email.svg" height="32" alt="Email: vedantjadhav304@gmail.com"/>
  </a>
  &nbsp;
  <img src="./assets/location.svg" height="32" alt="Pune, India"/>
</p>

<!-- Animated Typing Summary -->
<a href="https://github.com/vedantjadhav304">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=3000&pause=1000&color=00B4D8&center=true&vCenter=true&width=720&lines=Industry-Grade+Embedded+Firmware+%26+Board+Bring-Up;Edge+AI+%26+NPU+Inference+on+STM32N6+%26+Raspberry+Pi+5;Government+%26+Research+Deployments+(CWPRS%2C+Pune);FPGA+Hardware+Security%2C+RTOS+%26+Industrial+IoT" alt="Typing SVG"/>
</a>

</div>

---

### About Me

I'm an **Embedded Systems & Edge AI Engineer** specializing in the full hardware-to-firmware lifecycle—from **KiCad schematic capture and silicon bring-up** to **production bare-metal/RTOS firmware, NPU-accelerated Edge AI, and rugged Industrial IoT deployments**.

- **Industry-Grade Products:** Architected market-deployed **ISO 9001:2015 STM32L053 flowmeters** (`<2.5 µA`, 5+ year battery life), production **ESP32-S3 LVGL HMIs**, and secured **ESP32-P4** field firmware (`RSA-2048` + `AES-256-CTR` + `HMAC`).
- **Government & Research Collaboration:** Built an embedded **LSPIV computer vision** system with **Central Water and Power Research Station (CWPRS), Pune** for real-time river surface velocity and discharge estimation.
- **Edge AI & Signal Processing:** Deployed quantized **YOLO inference (`165 ms`)** on **STM32N6 (Cortex-M55 + Neural-ART NPU)**, cut boot-to-first-frame latency **11.4× (`1,493 ms → 130 ms`)**, and engineered DMA bioacoustics DSP pipelines (**+39%** positive detections).
- **Hardware Security & Recognition:** Researched FPGA **Physically Unclonable Functions (PUFs)** on Vicharak Shrike boards; ranked **11th globally out of 630+ projects** on ElectronicWings for an air-gapped Industry 4.0 SCADA & AR Digital Twin.

---

### Selected Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Industry-Grade Product Engineering</h4>
      <ul>
        <li><b>ISO 9001:2015 Digital Flowmeter</b> — Bare-metal STM32L053 (Cortex-M0+), <code>&lt;2.5 µA</code> LPTIM1 pulse counting, zero-leakage GPIO watchdog (<code>80 µA → 0.00 µA</code>), 2-layer KiCad PCB for export certification.</li>
        <li><b>Production Capacitive Touch HMI</b> — ESP32-S3 with ESP-IDF (FreeRTOS), LVGL, robust UART framing with Nuvoton MCU, and centralized BLE Mesh telemetry.</li>
        <li><b>LoRa/FLRC Field Telemetry</b> — Zephyr RTOS image transfer over Semtech LR2021 with custom SPI HAL, CRC &amp; NACK repair (<code>400 KB</code> across <code>3 km</code>).</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Gov't Research &amp; Edge AI Systems</h4>
      <ul>
        <li><b>CWPRS River Velocity Estimation (LSPIV)</b> — 1080p 60 FPS video processing on Raspberry Pi 5 with interrogation windowing, 2D cross-correlation, and turbulence noise filtering.</li>
        <li><b>STM32N6 Edge-AI Camera Trap</b> — Cortex-M55 + Neural-ART NPU ISP capture → quantized YOLO → best-frame selection → SD logging (JPEG, H.264, audio).</li>
        <li><b>ESP32-P4 Firmware Hardening</b> — Security audit, encrypted SD storage, FreeRTOS bug fixes, and Linux-based ESP-IDF CI/CD pipeline.</li>
      </ul>
    </td>
  </tr>
</table>

---

### Featured Open-Source Repositories

| Repository | Focus | Tech |
| :--- | :--- | :--- |
| **[AR-Enabled-Fault-Detection-and-Digital-Twin-Sync-for-Industrial-IoT-Systems](https://github.com/vedantjadhav304/AR-Enabled-Fault-Detection-and-Digital-Twin-Sync-for-Industrial-IoT-Systems)** | Air-gapped IIoT SCADA, 50-byte AES-128 binary protocol (-62% overhead), `<500 ms` self-healing mesh & 3D WebGL / ARCore Digital Twin (**11th / 630+ globally**) | `C++` `ESP32` `Docker` `MQTT` |
| **[SPN-PUF-using-Vicharak-s-Shrike-Lite-](https://github.com/vedantjadhav304/SPN-PUF-using-Vicharak-s-Shrike-Lite-)** | Substitution-Permutation Network Physically Unclonable Function (PUF) on FPGA | `Tcl` `FPGA` `Security` |
| **[FPGA-Bound-Cryptographic-Identity-System-on-the-Shrike-Board](https://github.com/vedantjadhav304/FPGA-Bound-Cryptographic-Identity-System-on-the-Shrike-Board)** | Hardware-bound cryptographic device identity system on Vicharak Shrike | `Tcl` `FPGA` `Crypto` |
| **[TDM-RO-PUF-for-Shrike](https://github.com/vedantjadhav304/TDM-RO-PUF-for-Shrike)** | Time-Division Multiplexed Ring Oscillator PUF implementation | `Tcl` `FPGA` `PUF` |
| **[Atmega32_DEV_BOARD](https://github.com/vedantjadhav304/Atmega32_DEV_BOARD)** | Open-source AVR embedded system development board based on ATmega32 | `Hardware` `AVR` |
| **[HMI_BLE](https://github.com/vedantjadhav304/HMI_BLE)** · **[HMI_onlyui_code](https://github.com/vedantjadhav304/HMI_onlyui_code)** · **[HMI-CODE-WITH-UART](https://github.com/vedantjadhav304/HMI-CODE-WITH-UART)** | Embedded HMI firmware modules with BLE, LVGL UI, and UART transport | `C` `LVGL` `BLE` `UART` |
| **[PBL4_GAME_AIML](https://github.com/vedantjadhav304/PBL4_GAME_AIML)** | AI/ML interactive game project | `Python` `AI/ML` |

---

### Tech Stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=c,cpp,py,linux,raspberrypi,arduino,docker,git,githubactions,vscode,cmake&perline=11" alt="Tech Stack Icons"/>
</div>

<br/>

| Domain | Technologies |
| :--- | :--- |
| **Firmware & RTOS** | Embedded C · C++ · Python · Bare-Metal · FreeRTOS · Zephyr OS · Embedded Linux · Buildroot · Yocto · LVGL · DSP Filtering |
| **Hardware & MCUs** | STM32 (`N6`, `L053`) · ARM Cortex-M (`M0+`, `M4`, `M33`, `M55`) · ESP32 (`S3`, `C3`, `C6`, `P4`) · Raspberry Pi 5 · RP2040 · AVR (`ATmega328P`, `ATmega32`) · NXP MCXN236 · Vicharak Shrike FPGA |
| **Protocols & Wireless** | SPI · I2C · UART · RS-485 · CAN · LIN · 4–20 mA · MIPI CSI-2 · LoRa / FLRC (`LR2021`) · BLE Mesh · ESP-NOW · MQTT · TCP/IP |
| **Tools & Bring-Up** | KiCad · ESP-IDF · STM32CubeIDE · QEMU · Docker · Git & CI/CD · JTAG/SWD · GDB · Logic Analyzers · Oscilloscopes |

#### Core Embedded Fundamentals

| Area | Topics |
| :--- | :--- |
| **Programming & Internals** | Programming · Pointers & Memory Management · Data Structures · Compiler, Linker & Memory Layout |
| **Architecture & Concurrency** | ARM Architecture · Interrupts & Exceptions · RTOS (FreeRTOS, Zephyr) |
| **Hardware & Interfaces** | Microcontrollers & Peripherals · UART, SPI, I2C & CAN |
| **Low-Level Debugging** | Debugging (GDB, JTAG/SWD, HardFaults) |

---

### GitHub Activity

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=vedantjadhav304&theme=tokyonight" width="100%" alt="Vedant's GitHub Profile Summary"/>
  <br/>
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=vedantjadhav304&theme=tokyonight" height="175" alt="Repos per Language"/>
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=vedantjadhav304&theme=tokyonight" height="175" alt="GitHub Stats"/>
</div>

<div align="center">
  <br/>
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00b4d8,50:0f3460,100:0d1117&height=100&section=footer" width="100%" alt="Footer Banner"/>
</div>
