# 5G PHY Link-Level Simulation: MATLAB & NVIDIA Sionna Benchmark

[![License: MIT](https://shields.io)](https://opensource.org)
[![Python 3.10+](https://shields.io)](https://python.org)
[![NVIDIA Sionna](https://shields.io)](https://github.io)
[![MATLAB](https://shields.io)](https://mathworks.com)

An open-source, reproducible physical-layer (PHY) link-level benchmark suite for **5G NR and 6G wireless communications research**. 

This repository bridges the gap between classical communications engineering and AI-native wireless research by providing **side-by-side, bit-exact Monte Carlo verification** across **MATLAB** and GPU-accelerated **NVIDIA Sionna (TensorFlow)**—alongside upcoming **PyTorch** ports and neural receiver baselines.

---

##  Why This Project Exists
Most open-source 5G/6G repositories either rely exclusively on proprietary MATLAB scripts or jump directly into deep-learning wireless models without a transparent physical-layer baseline. 

This project provides students, IEEE researchers, and wireless engineers with:
1. **Verified Baselines:** Cross-validated Bit Error Rate (BER) and Block Error Rate (BLER) curves under identical channel and coding assumptions.
2. **Framework Parity:** Clean, modular implementations comparing classical MATLAB workflows against modern TensorFlow/Sionna GPU graphs.
3. **Educational Clarity:** Well-documented signal processing blocks—from 5G LDPC encoding and Gray-coded 16-QAM mapping to Soft-Decision LLR demapping and Belief Propagation decoding.

---

##  Current Baseline Architecture

The initial benchmark validates an end-to-end **Rate-1/2 5G LDPC Coded 16-QAM Link** over an **AWGN Channel**:

```text
[Binary Source] ──► [5G LDPC Encoder (R=1/2)] ──► [16-QAM Mapper] ──► [AWGN Channel (Eb/N0)]
                                                                               │
[BER / BLER]    ◄── [LDPC BP Decoder]         ◄── [Max-Log LLR]   ◄────────────┘
```

### Key Simulation Parameters

| Parameter | Specification |
| :--- | :--- |
| **Forward Error Correction (FEC)** | 5G NR LDPC (Code Rate R = 1/2) |
| **Modulation Scheme** | 16-QAM (Gray-mapped, unit average power) |
| **Demapping** | Soft-decision Log-Likelihood Ratio (LLR) |
| **Channel Model** | Complex Baseband AWGN (\(E_b/N_0\) sweep) |
| **Validation Metric** | Uncoded vs. Coded Bit Error Rate (BER) |

*(Tip: Upload your generated BER comparison plot to `docs/ber_comparison.png` and uncomment the line below)*
<!-- ![5G LDPC 16-QAM BER Benchmark](docs/ber_comparison.png) -->

---

##  Repository Structure

```text
5g-sionna-link-simulation/
├── matlab/                  # Classical MATLAB 5G PHY reference scripts
├── sionna/                  # GPU-accelerated TensorFlow / NVIDIA Sionna scripts
├── docs/                    # Simulation plots, math derivations & diagrams
├── requirements.txt         # Python dependencies
├── LICENSE                  # MIT License
└── README.md                # Project documentation
```

---

##  Quickstart

### 1. Python / NVIDIA Sionna Environment
```bash
# Clone the repository
git clone https://github.com
cd 5g-sionna-link-simulation

# Create a virtual environment and install dependencies
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Run the Link-Level Simulation
```bash
python sionna/run_awgn_ldpc_16qam.py
```

---

##  Open-Source Roadmap

- [x] **Phase 1: AWGN Reference Baseline** — Rate-1/2 LDPC + 16-QAM verified in MATLAB & NVIDIA Sionna.
- [ ] **Phase 2: 3GPP Multipath Fading & OFDM** — Add OFDM resource grids, pilot insertion, LS/LMMSE channel estimation, and 3GPP TDL (Tapped Delay Line) channel models.
- [ ] **Phase 3: PyTorch Parity** — Modular PyTorch implementation of the link-level pipeline for cross-framework accessibility.
- [ ] **Phase 4: AI-Native Neural Receiver** — Open-source Convolutional Neural Receiver replacing traditional channel estimation, equalization, and demapping blocks.

---

##  Contributing & Citation

Contributions, bug reports, and cross-framework benchmarks are welcome! Feel free to open an issue or submit a pull request.

If you use this benchmark in your coursework or wireless research, please cite:
```bibtex
@misc{cheruiyot2026sionna5g,
  author       = {Kelvin Cheruiyot},
  title        = {5G PHY Link-Level Simulation: MATLAB and NVIDIA Sionna Benchmark},
  year         = {2026},
  publisher    = {GitHub},
  journal      = {GitHub repository},
  howpublished \(= {\url{https://github.com}} \)}
```

---

##  License
This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
