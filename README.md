<div align="center">

# 🧭 Current Triangle — CTS Plotter & Simulator

**A single-file, 100% offline 2D HTML5 Canvas maritime navigation tool for solving, plotting, and simulating Course to Steer (CTS) current triangles.**

<p>
  <a href="https://oakbulut-dev.github.io/Current-triangle/"><img src="https://img.shields.io/badge/LAUNCH%20LIVE%20PLOTTER-GITHUB%20PAGES-0f2942?style=for-the-badge&logo=github" alt="Launch Plotter"></a>
  <a href="https://github.com/oakbulut-dev/Current-triangle"><img src="https://img.shields.io/badge/VERSION-v2.0-0284c7?style=for-the-badge" alt="Version"></a>
  <a href="#quick-start"><img src="https://img.shields.io/badge/100%25%20OFFLINE-SINGLE%20HTML%20FILE-059669?style=for-the-badge" alt="Offline"></a>
  <a href="#overview"><img src="https://img.shields.io/badge/DEPENDENCIES-ZERO%20(VANILLA%20CANVAS%202D)-ea580c?style=for-the-badge" alt="Dependencies"></a>
  <a href="#key-features"><img src="https://img.shields.io/badge/UI-EN%20%2F%20TR-9b3d87?style=for-the-badge" alt="Language"></a>
</p>

<p>
  <a href="#key-features">Features</a> ·
  <a href="#7-step-plot-mode">7-Step Plot Mode</a> ·
  <a href="#mathematical-model">Mathematical Model</a> ·
  <a href="#preset-scenarios">Preset Scenarios</a> ·
  <a href="#controls-export">Controls &amp; Export</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#disclaimer">Disclaimer</a>
</p>

</div>

---

<a id="overview"></a>
## 🧭 Overview

**Current Triangle (CTS Plotter & Simulator)** is an interactive maritime chartwork and vector-navigation application built for maritime cadets, deck officers, and navigation instructors. Everything—dynamic true-north compass rose, animated drafting ruler and navigational dividers, real-time vessel passage simulation with propeller wake, collision-free label placement, and a 1600×1020 PNG report generator—runs inside **one self-contained `index.html` file** with zero external libraries, CDNs, or backend servers.

Given an **Intended Track (COG / CMG)**, **Tidal Stream / Current (Set & Rate)**, and **Speed Through Water (STW)**, the application computes the required **Course to Steer (CTS)**, **Current Allowance (Crab / Leeway Angle)**, **Speed Over Ground (SOG / SMG)**, **Distance Made Good (NM)**, **Drift Distance (NM)**, and **East/North (`ΔE / ΔN`) velocity components**.

---

<a id="key-features"></a>
## ✨ Key Features

### 📐 Dual Visualization Modes (Live & Plot)
- **Live Simulation Mode:** Displays the complete current triangle in real time with standard maritime vector symbology—**Water Track / CTS (`>`)**, **Intended Ground Track / CMG (`>>`)**, and **Current / Set & Rate (`>>>`)**—overlaid with animated ambient current flow lines.
- **Top-Down Vessel & Wake Simulation:** Animates a detailed vessel silhouette (forecastle, cargo hatches, bridge wings, port/starboard navigation lights, funnel, and lifeboats) angled along **CTS** while advancing smoothly along the **Intended Track (COG)**, complete with a dynamic Kelvin/propeller wake, foam ripples, heading guide line, and toggleable **Departure Ghost** reference silhouette.
- **Step-by-Step Plot Mode (7 Steps):** Reconstructs classical paper-chart vector plotting on a compass rose with animated **drafting ruler & pencil** and **navigational dividers**, highlighting the active input pane in sync with each construction step.

### 🧭 High-Precision Compass Rose & Smart Layout
- **True North Scale (`000°–360°`):** Crisp degree graduations (`1°`, `5°`, `10°`), True North star (`★`), dynamic knot-scale rings (`2 / 5 / 10 / 15 kn` intervals), and offscreen-cached static rendering for smooth 60 FPS animation.
- **OBB Collision-Free Labels:** Uses Oriented Bounding Box (OBB) overlap detection and segment-distance scoring to automatically position rotated vector labels without colliding with each other, vector lines, or the compass ring.
- **Interactive Zoom & Pan (`100%–450%`):** Supports mouse-wheel zoom, two-finger pinch-to-zoom, click/touch drag panning, double-click/double-tap zoom toggle, and toolbar zoom controls.

### ⚠️ Edge-Case Validation & Navigation Safeguards
- Automatically detects and explains physically impossible or boundary cases:
  - Cross-track current exceeding vessel STW ($|\sin \beta| > 1$)
  - Adverse current resulting in negative net headway ($\text{SOG} < 0$)
  - Stationary equilibrium where adverse current exactly cancels headway ($\text{SOG} = 0.00\text{ kn}$)
  - Zero STW drift-only conditions (along-track vs. unattainable track)

### 🌐 Bilingual & Responsive Ergonomics
- **Instant EN / TR Switch:** Translates all UI controls, 16-point compass cardinals (`N/NNE/...` and `K/KKD/...`), Port/Starboard allowance labels, step captions, alerts, canvas annotations, and exported PNG reports.
- **Multi-Device Adaptive Layout:** Optimized for desktop split-pane, tablet portrait, mobile portrait, compact mobile landscape (with floating zoom bar), coarse-pointer touch targets, and Fullscreen API with CSS pseudo-fullscreen fallback.

---

<a id="7-step-plot-mode"></a>
## 📏 7-Step Chartwork Construction (Plot Mode)

Switching to **Plot** mode guides the user through classical maritime current-triangle construction:

| Step | Construction Element | Drafting Tool & Action |
| :---: | :--- | :--- |
| **1** | **Compass Rose & Origin (`O`)** | Aligns origin `O` and the `000°–360°` true compass ring. |
| **2** | **Intended Track (`CMG / COG`)** | Draws the dashed intended track bearing from `O` using ruler & pencil. |
| **3** | **Current Set Line (`Set`)** | Draws the dotted current direction ray from `O` using ruler & pencil. |
| **4** | **Current Rate (`O → P`)** | Swings dividers (`R = Rate`) to mark the distance along `Set`, then plots current vector `O → P` (`>>>`). |
| **5** | **STW Intercept Arc (`P → B`)** | Centers dividers at `P` with radius `R = STW` and strikes an arc intersecting the track at `B` (flags unreachable tracks in red). |
| **6** | **Course to Steer (`P → B`)** | Connects `P` to `B` with ruler & pencil to form the water track vector `CTS` (`>`). |
| **7** | **Ground Track & Passage (`O → B`)** | Draws the resultant ground vector `CMG / SMG` (`>>`) with quarter-distance ticks and launches the live vessel simulation. |

---

<a id="mathematical-model"></a>
## 🧮 Mathematical Model

All bearings are measured clockwise from True North (`000°–360°`). Let $\theta_{\text{COG}}$ be the intended track, $\theta_{\text{set}}$ the current direction, $V_{\text{cur}}$ the current rate, and $V_{\text{stw}}$ the vessel speed through water:

$$\alpha = \theta_{\text{set}} - \theta_{\text{COG}}$$

$$V_{\perp} = V_{\text{cur}} \sin(\alpha) \quad \text{(Cross-Track Current)}, \qquad V_{\parallel} = V_{\text{cur}} \cos(\alpha) \quad \text{(Along-Track Current)}$$

$$\beta = \arcsin\!\left(\frac{-V_{\perp}}{V_{\text{stw}}}\right) \quad \text{(Current Allowance / Crab Angle)}$$

$$\text{CTS} = (\theta_{\text{COG}} + \beta) \bmod 360^\circ, \qquad \text{SOG} = V_{\text{stw}} \cos(\beta) + V_{\parallel}$$

$$\text{Distance Made Good} = \text{SOG} \times \frac{t_{\min}}{60}, \qquad \text{Drift Distance} = V_{\text{cur}} \times \frac{t_{\min}}{60}$$

---

<a id="preset-scenarios"></a>
## 🗂️ Preset Scenarios

Click **Sample** (`Örnek`) in the header to cycle through four built-in training scenarios:

| # | STW | Current Rate | Current Set | Intended COG | Duration |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | `10.0 kn` | `3.0 kn` | `135.0° (SE)` | `180.0° (S)` | `60 min` |
| **2** | `12.0 kn` | `3.5 kn` | `020.0° (NNE)` | `270.0° (W)` | `60 min` |
| **3** | `9.5 kn` | `7.1 kn` | `135.0° (SE)` | `180.0° (S)` | `60 min` |
| **4** | `14.0 kn` | `4.0 kn` | `195.0° (SSW)` | `110.0° (ESE)` | `90 min` |

---

<a id="controls-export"></a>
## 📤 Controls & Offline Export

### High-Resolution PNG Report (`1600 × 1020`)
Click **Save PNG** to generate a publication-ready calculation report entirely client-side:
- **KPI Summary Cards:** Highlighted **CTS** (with cardinal & Port/Starboard allowance) and **SOG** (with Distance Made Good in NM).
- **Structured Tables:** Complete input parameters and computed outputs including `ΔE / ΔN` velocity components and drift distance.
- **Embedded Vector Plot:** Renders the current Live or Plot diagram (`694 × 694`) with timestamp, step/progress badge, and vector legend.
- **Mobile-Friendly Saving:** Automatically uses the native **Web Share API** on touch devices, with seamless direct download and new-tab fallbacks.

### Canvas & Viewport Controls

| Interaction | Action |
| :--- | :--- |
| `Mouse Wheel` / `Pinch` | Zoom in / out around cursor or pinch midpoint (`100%–450%`) |
| `Drag` (when zoomed) | Pan across the compass diagram |
| `Double-Click` / `Double-Tap` | Quick toggle between `100%` and `220%` zoom |
| `−` / `100%` / `+` buttons | Stepwise zoom out, reset view, zoom in |
| `Fullscreen` / `Esc` | Toggle fullscreen mode (with CSS pseudo-fullscreen fallback) |

---

<a id="quick-start"></a>
## 🚀 Quick Start

### Use Online
Open directly via GitHub Pages: **👉 [https://oakbulut-dev.github.io/Current-triangle/](https://oakbulut-dev.github.io/Current-triangle/)**

### Use 100% Offline
Download `index.html` and open it directly in any modern browser—no build step, local server, or internet connection required.

```bash
git clone [https://github.com/oakbulut-dev/Current-triangle.git](https://github.com/oakbulut-dev/Current-triangle.git)
cd Current-triangle
# Open index.html directly in your browser
```

---

<a id="disclaimer"></a>
## ⚠️ Disclaimer

This application is built strictly for maritime education, chartwork training, and vector visualization. It is not a certified navigational instrument and must never be used as a primary source for real-world voyage planning or ship navigation.

---

<div align="center">
  <sub>Made by Dokuz Eylül University Maritime Transportation Management Engineering student <strong>Osman Akbulut</strong> · Class of 2030.</sub>
</div>
