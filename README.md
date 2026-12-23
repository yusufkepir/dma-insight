# DMA-Insight 📊🔬

An open-source, **zero-installation, 100% browser-based Dynamic Mechanical Analysis (DMA)** plotting, parameter extraction, and **first-time student interpretation tool**.

Drop raw `.csv` / `.txt` exports from **TA Instruments (TRIOS)**, **NETZSCH (Proteus)**, **Mettler Toledo (STARe)**, or **PerkinElmer** directly into your browser — your data never leaves your computer.

---

## ✨ Why DMA-Insight?

Most open-source thermal analysis tools require Python/R setup and only draw curves. **DMA-Insight** is designed specifically for **materials science & polymer engineering students running DMA for the first time** as well as researchers comparing composite formulations:

- **Universal Smart Parser:** Automatically detects delimiters (`,`, `;`, tab, spaces), European decimal commas (`1234,56`), vendor metadata headers, and missing `tan δ` or `E''` columns (auto-calculates $\tan\delta = E''/E'$ or $E'' = E' \cdot \tan\delta$). Includes a manual column mapper fallback.
- **Multi-Sample Overlay & Publication Export:** Plot $E'$ (Log or Linear), $E''$, and $\tan\delta$ simultaneously across multiple samples, inspect exact crosshair values, switch to **Paper White PNG** mode, and export high-DPI **PNG figures** + **CSV summary tables**.
- **Automatic Standard DMA Metrics (ASTM D7028 / ISO 6721):**
  - Glassy ($E'_g$) and Rubbery ($E'_r$) storage modulus plateaus
  - All three standard glass transition conventions: $T_g(E'_{\text{onset}})$, $T_g(E''_{\max})$, and $T_g(\tan\delta_{\max})$
  - Peak damping height ($\tan\delta_{\max}$) and relaxation breadth (**FWHM**, °C)
  - **Reinforcement Effectiveness ($C$-factor)** and **Kubát Interfacial Adhesion Parameter ($A$)** relative to your chosen reference matrix (`REF`)
- **First-Time Student Interpretation Assistant:** Explains *why* the three $T_g$ methods differ, interprets $T_g$ shifts, damping suppression, $C$-factor, and FWHM broadening, checks signal noise, and generates a **ready-to-copy lab report / paper summary paragraph** in **English or Turkish (`TR / EN`)**.

---

## 📐 Equations Implemented

1. **Damping Factor ($\tan\delta$):**
   $$\tan\delta = \frac{E''}{E'}$$

2. **Effectiveness Coefficient ($C$-factor):**
   $$C = \frac{(E'_g / E'_r)_{\text{composite}}}{(E'_g / E'_r)_{\text{matrix}}}$$
   *(Lower $C < 1$ indicates stronger reinforcement effectiveness in the rubbery region.)*

3. **Interfacial Adhesion Parameter ($A$-factor, Kubát et al.):**
   $$A = \frac{1}{1 - V_f} \cdot \frac{\tan\delta_{\text{composite}}}{\tan\delta_{\text{matrix}}} - 1$$
   *(Lower $A$ indicates stronger fiber–matrix interfacial adhesion and restricted segmental mobility.)*

---

## 🚀 Quick Start

1. Open `index.html` directly in Chrome, Edge, or Firefox *(zero build, zero dependencies, 100% offline)* — or deploy via **GitHub Pages** (`Settings → Pages → main / root`).
2. Test immediately with the built-in **3-Sample Polymer Composite Demo**, or drag-and-drop any `.csv` from [`sample-data/`](sample-data/) or your own DMA instrument.

---

## 📄 License & Citation

Released under the [MIT License](LICENSE). Please cite via [`CITATION.cff`](CITATION.cff) if used in coursework, theses, or publications.
