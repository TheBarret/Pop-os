# Pop!_OS Version History & GPU Support
*Developed by System76 | Based on Ubuntu | Open Source*

**!! OUT DATED DATA !! OLD, DON'T USE BLINDLY !!**

---

## 17.10 — October 27, 2017 *(Initial Release)*
- **Base:** Ubuntu 17.10
- **Desktop:** GNOME
- **GPU Support:** AMD & Intel (open-source Mesa/X drivers only)
- **Notes:** First release. No dedicated NVIDIA ISO yet. Focused on establishing defaults, theme, and app selection.

---

## 18.04 LTS — April 2018
- **Base:** Ubuntu 18.04 LTS
- **Desktop:** GNOME
- **GPU Support:**
  - AMD & Intel (open-source drivers)
  - NVIDIA — introduced GPU switching support, especially for NVIDIA Optimus laptops
- **Notes:** Major release. Added power profiles, HiDPI support, full-disk encryption, and easy GPU switching between integrated and NVIDIA discrete GPUs. First real NVIDIA support milestone.

---

## 18.10 — October 2018
- **Base:** Ubuntu 18.10
- **Desktop:** GNOME
- **GPU Support:**
  - AMD & Intel
  - NVIDIA (updated graphic stack)
- **Notes:** Updated Linux kernel and graphics stack. Introduced Repoman for repository management. Improved CUDA/TensorFlow install (`sudo apt install tensorflow-cuda-latest`).

---

## 19.04 — April 2019
- **Base:** Ubuntu 19.04
- **Desktop:** GNOME
- **GPU Support:**
  - AMD & Intel
  - NVIDIA
- **Notes:** Incremental release. Added Refresh Install (reinstall OS while keeping home data). First dark mode appearance. No major GPU changes.

---

## 19.10 — October 2019
- **Base:** Ubuntu 19.10
- **Desktop:** GNOME
- **GPU Support:**
  - AMD & Intel
  - NVIDIA + **CUDA GPU compute** (via new Tensorman tool)
- **Notes:** Introduced **Tensorman**, a TensorFlow/CUDA toolchain manager for GPU-accelerated AI/ML workloads (`tensorman run --gpu python -- ./script.py`). First GUI OS upgrade tool.

---

## 20.04 LTS — April 30, 2020
- **Base:** Ubuntu 20.04 LTS
- **Desktop:** GNOME + Pop!_Shell (tiling)
- **GPU Support:**
  - AMD & Intel (standard ISO)
  - NVIDIA — separate ISO with proprietary drivers pre-installed
  - **Hybrid Graphics** introduced: run NVIDIA dGPU for specific apps while iGPU handles the rest — *no restart required*
- **Notes:** Landmark release. Flatpak/Flathub added. Auto-tiling via Pop!_Shell. Automatic firmware updates (LVFS). Hybrid graphics was a major leap for laptop users.

---

## 20.10 — October 2020
- **Base:** Ubuntu 20.10
- **Desktop:** GNOME + Pop!_Shell
- **GPU Support:**
  - AMD & Intel
  - NVIDIA (proprietary ISO)
- **Notes:** Window stacking in Pop!_Shell. Fractional scaling returned. No major GPU changes beyond incremental driver updates.

---

## 21.04 — April 2021
- **Base:** Ubuntu 21.04
- **Desktop:** GNOME + COSMIC (first appearance — GNOME-based)
- **GPU Support:**
  - AMD & Intel
  - NVIDIA (driver ~470 series)
  - 4 GPU modes via GUI: **Hybrid, Discrete, Integrated, Compute**
- **Notes:** Debut of the **COSMIC** desktop (Computer Operating System Main Interface Components), built on GNOME extensions. GPU mode switching available from the system menu. Improved keyboard/mouse/trackpad workflows.

---

## 21.10 — October 2021
- **Base:** Ubuntu 21.10
- **Desktop:** GNOME + COSMIC
- **GPU Support:**
  - AMD & Intel
  - NVIDIA (proprietary ISO, driver ~470–495 series)
- **Notes:** Application Library added. **Pop!_Pi** released for Raspberry Pi 4 (ARM, no dGPU). NVIDIA ISO available for download alongside standard ISO.

---

## 22.04 LTS — April 25, 2022
- **Base:** Ubuntu 22.04 LTS
- **Desktop:** GNOME + COSMIC (GNOME-based, last GNOME version)
- **GPU Support:**
  - AMD & Intel (standard ISO)
  - NVIDIA GTX/RTX series (NVIDIA ISO — driver ~515–525 series available)
  - Older NVIDIA drivers also available via repo (e.g., 470.x)
- **Notes:** System76 Scheduler for performance optimization. Optional automatic updates. This is the **last GNOME-based** release. 22.10 was intentionally skipped to focus on rebuilding COSMIC in Rust.

---

## ⛔ 22.10 — SKIPPED
- System76 intentionally skipped this release to focus engineering resources entirely on rebuilding COSMIC as a standalone Rust-based desktop environment.

---

## 24.04 LTS — December 11, 2025
- **Base:** Ubuntu 24.04 LTS
- **Desktop:** COSMIC DE (standalone, Rust-based, Wayland-only)
- **Kernel:** Linux 7.0.9
- **NVIDIA Driver:** 585 (bundled)
- **Mesa:** 25.1.5-1

### Four ISO Downloads:
| ISO | Architecture | GPU Support |
|-----|-------------|-------------|
| Standard | x86-64 | Intel & AMD GPUs + NVIDIA 10 Series and older (GTX 1060 and prior) |
| NVIDIA | x86-64 | NVIDIA 16 Series and newer (GTX 16xx → RTX 6xxx) |
| ARM | ARM64 | Intel/AMD equivalent (no NVIDIA) — Tow-Boot supported |
| ARM + NVIDIA | ARM64 | NVIDIA 16 Series+ — includes Thelio Astra support |

- **Notes:** **Hybrid graphics fully automatic** — no more manual mode switching or reboots. Apps request the dGPU automatically; manual override available via right-click. ARM64 officially supported on System76 Thelio Astra. Refresh Install now built into boot process. GNOME apps replaced by COSMIC equivalents (Files, Terminal, Text Editor, Store, Media Player).

---

## GPU Support Summary by ISO Type (All Versions)

| Version | Standard ISO GPUs | NVIDIA ISO GPUs |
|---------|-------------------|-----------------|
| 17.10 | AMD, Intel | ❌ None |
| 18.04 | AMD, Intel + Optimus switching | NVIDIA (basic) |
| 18.10 | AMD, Intel | NVIDIA + CUDA |
| 19.04 | AMD, Intel | NVIDIA + CUDA |
| 19.10 | AMD, Intel | NVIDIA + CUDA (Tensorman) |
| 20.04 LTS | AMD, Intel | NVIDIA + Hybrid mode |
| 20.10 | AMD, Intel | NVIDIA |
| 21.04 | AMD, Intel | NVIDIA ~470 (4 GPU modes) |
| 21.10 | AMD, Intel | NVIDIA ~470–495 |
| 22.04 LTS | AMD, Intel | NVIDIA GTX/RTX (~515–525) |
| 22.10 | ⛔ Skipped | ⛔ Skipped |
| 24.04 LTS | AMD, Intel + NVIDIA 10 Series & older | NVIDIA 16 Series → RTX 6xxx (driver 585) |

---
*Sources: system76.com, blog.system76.com, support.system76.com, Wikipedia*
