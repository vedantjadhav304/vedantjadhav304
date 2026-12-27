<div align="center">

<!-- Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:0f3460,100:00b4d8&height=180&section=header&text=Vedant%20Jadhav&fontSize=52&fontColor=ffffff&fontAlignY=38&desc=Embedded%20Systems%20%7C%20Edge%20AI%20%7C%20Industrial%20IoT%20%7C%20Hardware%20Security&descAlignY=60&descSize=16" width="100%" alt="Vedant Jadhav Banner"/>

<!-- Social & Contact Badges -->
<p>
  <a href="https://www.linkedin.com/in/vedantjadhavembedded">
    <img src="https://img.shields.io/badge/LinkedIn-vedantjadhavembedded-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:vedantjadhav304@gmail.com">
    <img src="https://img.shields.io/badge/Email-vedantjadhav304%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  <img src="https://img.shields.io/badge/Location-Pune%2C%20India-1f6feb?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Pune, India"/>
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

**Firmware, RTOS & Edge AI**
<p>
  <img src="https://img.shields.io/badge/Embedded_C-A8B9CC?style=flat-square&logo=c&logoColor=000000" alt="C"/>
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/FreeRTOS-2F855A?style=flat-square" alt="FreeRTOS"/>
  <img src="https://img.shields.io/badge/Zephyr_OS-7929D2?style=flat-square&logo=zephyr&logoColor=white" alt="Zephyr OS"/>
  <img src="https://img.shields.io/badge/Embedded_Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux"/>
  <img src="https://img.shields.io/badge/Yocto-0073B7?style=flat-square&logo=yoctoproject&logoColor=white" alt="Yocto"/>
  <img src="https://img.shields.io/badge/Buildroot-1F2937?style=flat-square" alt="Buildroot"/>
  <img src="https://img.shields.io/badge/LVGL-00A8E8?style=flat-square" alt="LVGL"/>
  <img src="https://img.shields.io/badge/DSP_%26_Computer_Vision-0F3460?style=flat-square" alt="DSP & CV"/>
</p>

**Hardware, MCUs & Protocols**
<p>
  <img src="https://img.shields.io/badge/STM32_(N6_/_L053)-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white" alt="STM32"/>
  <img src="https://img.shields.io/badge/ARM_Cortex--M-0091BD?style=flat-square&logo=arm&logoColor=white" alt="ARM"/>
  <img src="https://img.shields.io/badge/ESP32_(S3_/_C3_/_C6_/_P4)-E7352C?style=flat-square&logo=espressif&logoColor=white" alt="ESP32"/>
  <img src="https://img.shields.io/badge/Raspberry_Pi_5-A22846?style=flat-square&logo=raspberrypi&logoColor=white" alt="Raspberry Pi 5"/>
  <img src="https://img.shields.io/badge/RP2040_%2F_AVR_%2F_NXP-334155?style=flat-square" alt="MCUs"/>
  <img src="https://img.shields.io/badge/LoRa_%2F_FLRC-0077B6?style=flat-square" alt="LoRa"/>
  <img src="https://img.shields.io/badge/BLE_Mesh_%2F_ESP--NOW-0082FC?style=flat-square&logo=bluetooth&logoColor=white" alt="BLE"/>
  <img src="https://img.shields.io/badge/SPI_%2F_I2C_%2F_UART_%2F_RS--485_%2F_CAN-1E293B?style=flat-square" alt="Protocols"/>
  <img src="https://img.shields.io/badge/MQTT_%2F_TCP%2FIP-660066?style=flat-square&logo=eclipse-mosquitto&logoColor=white" alt="MQTT"/>
</p>

**Tools & Bring-Up**
<p>
  <img src="https://img.shields.io/badge/KiCad-314CB0?style=flat-square&logo=kicad&logoColor=white" alt="KiCad"/>
  <img src="https://img.shields.io/badge/ESP--IDF-E7352C?style=flat-square&logo=espressif&logoColor=white" alt="ESP-IDF"/>
  <img src="https://img.shields.io/badge/STM32CubeIDE-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white" alt="STM32CubeIDE"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/QEMU-FF6600?style=flat-square&logo=qemu&logoColor=white" alt="QEMU"/>
  <img src="https://img.shields.io/badge/Git_%26_CI%2FCD-F05032?style=flat-square&logo=git&logoColor=white" alt="Git"/>
  <img src="https://img.shields.io/badge/JTAG%2FSWD_%26_Logic_Analyzers-0F766E?style=flat-square" alt="Debugging"/>
</p>

---

### GitHub Activity

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=vedantjadhav304&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=00b4d8&icon_color=00b4d8" alt="Vedant's GitHub Stats"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=vedantjadhav304&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=00b4d8" alt="Top Languages"/>
</div>

<div align="center">
  <br/>
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00b4d8,50:0f3460,100:0d1117&height=100&section=footer" width="100%" alt="Footer Banner"/>
</div>
