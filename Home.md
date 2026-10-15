# 📡 Welcome to the N7SIX Developer Wiki

> **N7SIX** is a developer hub focused on embedded C development, specialized firmware modifications for RF hardware, and practical amateur radio toolchains.

---

## ⚡ Quick Links & Navigation

| 📖 Section | 🛠️ Focus Area | 📂 Repositories |
| :--- | :--- | :--- |
| **[Firmware Projects](#-apex-edition-firmware-series)** | Embedded C, BK4819 RF DSP, UI/UX | `UV-K5Series_ApeX-Edition`<br>`UV-K1Series_ApeX-Edition` |
| **[Web & Utilities](#-ham-antenna-calculator)** | Radio calculations, physical/electrical modeling | `ham-antenna-calculator` |
| **[Diagnostics](#-rf-bench--hardware-tooling)** | Spectrum analyzers, Vector Network Analyzers | `tinySA-Ultra` |

---

## 🚀 ApeX Edition Firmware Series

The **ApeX Edition** is an ultra-lean, high-feature open-source firmware distribution engineered for the **Quansheng UV-K1 and UV-K5** series transceivers. 

### Key Innovations & Features

* **🎨 Grayscale Visualizations:** 4×4 Bayer 16-level dithered waterfall rendering for high-clarity spectrum analysis on low-resolution displays.
* **⚡ Precision Power Controls (`SetPwr`):** Fine-tuned power output presets from ultra-low (<20 mW) through high (~5 W).
* **📻 Advanced Signaling & Telemetry:** Integrated MDC-1200 PTT-ID burst encoder/decoder routines.
* **📊 S-Meter Alignment:** Calibrated signal metering in accordance with IARU Region 1 standards.
* **🛠️ System Diagnostics (`SysInf`):** Real-time battery curve linearity, RF chip registers, and live internal metric tracking.