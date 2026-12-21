<div align="center">

# Hi, I'm Skotla Kranov 
### Audio VST/DSP Developer · DSP Math, GNU Octave & Simulation Engineer @ [qware.id](https://qware.id) by  [Fajar Julyana](https://github.com/fajarjulyana)

[![DSP & Audio](https://img.shields.io/badge/Domain-Audio%20DSP%20%26%20VST-111827?style=for-the-badge)](#about-me)
[![GNU Octave](https://img.shields.io/badge/Simulation-GNU%20Octave-0790C0?style=for-the-badge)](#tech-stack)
[![C++](https://img.shields.io/badge/Realtime-C%2B%2B%20%2F%20JUCE-00599C?style=for-the-badge)](#tech-stack)
[![QWare.id](https://img.shields.io/badge/Team-qware.id-0F766E?style=for-the-badge)](#about-me)

</div>

---

## About Me

I'm **Skotla Kranov**, an audio DSP & VST developer working at **[qware.id](https://qware.id)** with a focus on **DSP mathematics, GNU Octave modeling, and numerical simulation**. My workflow bridges mathematical analysis and real-time audio engineering—deriving filter topologies, validating nonlinear behavior in Octave before committing to production code, and turning simulations into low-latency, musical instruments and processors.

-  **Focus:** VST/AU/CLAP audio plugins, analog circuit modeling, nonlinear saturation, convolution & spatial DSP
-  **Research & Simulation:** Transfer functions, pole-zero analysis, impulse response validation, aliasing & oversampling studies
-  **Role:** DSP Math, GNU Octave & Simulation Engineer at **qware.id**
-  **Engineering Priorities:** Deterministic real-time performance, numerical stability, clean gain staging, and perceptual accuracy

---

## How I Work (Math → Simulation → DSP)

1. **Mathematical Formulation:** Derive difference equations, bilinear/matched Z-transforms, state-space matrices, and wave-digital formulations.
2. **Offline Prototyping (GNU Octave):** Verify frequency/phase response, THD/IMD curves, transient settling, and quantization noise floors.
3. **Real-Time Translation:** Port verified algorithms to lock-free, SIMD-friendly audio buffers with anti-aliasing and parameter smoothing.
4. **Listening & Regression:** Cross-check sweep measurements against null tests and A/B blind listening.

---

## Tech Stack

| Layer | Tools & Languages |
| :--- | :--- |
| **DSP Math & Simulation** | GNU Octave, Linear Algebra, Z-Transform, State-Space, Wave Digital Filters (WDF), FFT/Spectral Analysis |
| **Real-Time Audio** | C++, JUCE, Lock-Free Buffers, Oversampling, IIR/FIR Filters, Nonlinear Waveshaping |
| **Verification & Tooling** | Python (NumPy/SciPy), Git, CMake, Automated Null & Sweep Testing |

---

## Featured Areas (qware.id & Personal R&D)

- **Analog & Nonlinear Modeling:** Diode clippers, transformer saturation, and dynamic EQ curves validated via Octave scripts.
- **Filter & EQ Architectures:** Zero-delay feedback (ZDF) topologies, phase-coherent crossovers, and low-CPU oversampled stages.
- **Simulation Suites:** Reproducible `.m` scripts for THD sweeps, step responses, denormal/stability checks, and IR benchmarking.

---

## Repository Conventions

- `octave/` — Mathematical derivations, plots, sweep generators, and reference vectors.
- `dsp/` — Core header-only or modular processing blocks (allocation-free in `processBlock`).
- `tests/` — Unit tests, impulse/null comparisons, and stability checks.



- 🌐 Organization: [qware.id](https://qware.id)
- 💻 GitHub: [@skotlakranov](https://github.com/skotlakranov) *(ganti sesuai username asli)*
