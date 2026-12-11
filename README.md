# 5G Link-Level Simulation: 16-QAM with LDPC Coding over AWGN

A physical-layer (PHY) link-level simulation built with **NVIDIA Sionna** to evaluate **Bit Error Rate (BER)** versus **Signal-to-Noise Ratio ($E_b/N_0$)** performance using **16-QAM** modulation and **5G NR LDPC** forward error correction over an **Additive White Gaussian Noise (AWGN)** channel.

##  Overview
This repository explores modern 5G/6G wireless communication chain modeling using GPU-accelerated tensor operations. The simulation demonstrates the coding gain achieved by 5G Low-Density Parity-Check (LDPC) channel coding compared to uncoded 16-QAM transmission.

## ⚙️ Simulation Parameters
* **Framework:** NVIDIA Sionna (v2.2.1) & TensorFlow
* **Modulation Scheme:** 16-QAM (4 bits per symbol)
* **Channel Coding:** 5G NR LDPC Encoder / Belief Propagation Decoder
* **Channel Model:** AWGN (Additive White Gaussian Noise)
* **Hardware Runtime:** Google Colab (NVIDIA Tesla T4 GPU)

##  Repository Structure
* `Sionna1_16qam_lpdc.ipynb` — Main Jupyter/Colab notebook containing the end-to-end transceiver pipeline, Monte Carlo BER loop, and BER vs. $E_b/N_0$ visualization.

##  How to Run
1. Click **Open in Colab** or upload `Sionna1_16qam_lpdc.ipynb` to [Google Colab](https://google.com).
2. Enable GPU acceleration via **Runtime → Change runtime type → T4 GPU**.
3. Run the cells sequentially to install Sionna and generate the BER vs. SNR plot.

##  Technologies Used
* **Python**
* **NVIDIA Sionna**
* **TensorFlow**
* **Matplotlib / NumPy**
*
