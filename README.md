# 🔬 Real-Time Multiband Hybrid Equalizer via MATLAB & ASIO Protocol

### Executive Summary
This repository contains the official implementation and research report for a software-defined, low-latency **Real-Time Multiband Equalizer** designed for high-fidelity audio engineering (such as electric guitar processing). Developed by Group 9 at the University of Indonesia, this system bridges theoretical Digital Signal Processing (DSP) concepts with live hardware deployment.

By implementing a serial hybrid architecture combining a parallel-bank **64th-order FIR filter** and a **4th-order Butterworth IIR filter**, the system achieves dynamic acoustic tone-shaping and noise mitigation with a theoretical filter latency of just **~6.5 ms**.

---

### 1. Engineering Specifications & Hardware Pipeline
To guarantee seamless audio streaming without dropouts or cracking, the physical and digital architecture is configured as a continuous, unified serial chain:

* **Signal Flow:** [Analog Guitar Signal] -> [6.5mm Audio Interface] -> [USB Data Ingestion] -> [MATLAB Real-Time Core] -> [AUX 3.5mm Output] -> [Speaker/Amplifier].
* **Sampling Parameters:** Operates at an industry-standard sampling rate ($f_s$) of $44100\text{ Hz}$ to perfectly reconstruct audio frequencies up to the human hearing threshold ($20\text{ kHz}$) without aliasing, adhering to the Nyquist-Shannon theorem ($f_s \ge 2f_{max}$).
* **Kernel Bypass via ASIO:** Standard OS audio drivers introduce severe latency and mixer abstraction risks. This system enforces native **ASIO protocol streaming (`ASIO4ALL v2`)**.
* **Buffer Configuration:** Implements a tight buffer size of **128 samples per frame**. At $44100\text{ Hz}$, this guarantees a baseline processing window of **2.9 ms**, rendering delay imperceptible to the human ear.

---

### 2. Multi-Stage Filter Design & Data-Driven Risk Control
The core algorithm drops the traditional, computationally heavy 512-order FIR requirement down to a highly optimized **64th-order execution** to balance real-time stability and tonal precision through a multi-layered defensive design:

* **Stage 1 (FIR Parallel-Bank Tone Shaping):** The spectrum is divided across five central frequency nodes ($1000\text{ Hz}$, $3000\text{ Hz}$, $5000\text{ Hz}$, $8000\text{ Hz}$, and $16000\text{ Hz}$). Instead of running separate convolutions for each band, the algorithm utilizes a mathematical accumulator (`b_total`) to blend all independent gains into a single FIR coefficient array at runtime.
* **Stage 2 (IIR Butterworth Bandwidth Restriction):** To eliminate high-frequency digital noise and pickup hiss, the signal is cascaded through a 4th-order Butterworth Low-Pass Filter with a strict cut-off frequency ($F_c$) of $8\text{ kHz}$. Coefficients ($b_{\text{iir}}$ and $a_{\text{iir}}$) are derived dynamically relative to the Nyquist frequency ($f_s/2$).
* **System Safeguard (Hard Limiter):** To mitigate the risk of severe digital clipping and speaker damage caused by unpredictable instrument volume spikes, a defensive programming guard clamps the streaming matrix amplitudes strictly within the $[-0.99, 0.99]$ boundary.


### 3. Quantitative Verification & Acoustic Presets
[cite_start]The system evaluates acoustic response using automated complex frequency analysis ($H_{\text{total}} = H_{\text{fir}} \times H_{\text{iir}}$) and phase unwrapping to deliver four distinct real-time profiles[cite: 75, 230]:

* [cite_start]**Mode Flat:** Features a linear $0\text{ dB}$ magnitude baseline up to $8\text{ kHz}$ before initiating a sharp low-pass rolloff, ensuring pure, uncolored signal reproduction ideal for reference monitoring[cite: 330, 332].
* [cite_start]**Mode Rock:** Implements an extreme "V-shaped" or scooped profile, attenuating mid-range frequencies ($1\text{-}3\text{ kHz}$) while aggressively boosting low-end punch and high-end bite for powerful distortion dynamics[cite: 232, 233, 358].
* [cite_start]**Mode Jazz:** Smooths out high-frequency transients with a gradual roll-off and a mild $+4\text{ dB}$ boost on the low-end to deliver a round, warm traditional jazz tone while eliminating harshness[cite: 234, 235, 384, 385].
* [cite_start]**Mode Pop:** Amplifies low-to-mid frequencies by $+5\text{ dB}$ to thicken vocal and rhythmic performance, creating a modern, crisp, and prominent audio profile that stands out in the mix[cite: 236, 237, 410].
* [cite_start]**Phase Integrity Note:** The FIR-driven tone stage guarantees a linear phase response across active working frequencies[cite: 241]. [cite_start]This eliminates time-smearing and preserves transient string attack vectors, outperforming conventional analog equivalent circuitry[cite: 242].

*(Note: Please refer to the `/results` directory to view the generated Magnitude and Phase response verification plots for each mode.)*
```matlab
% Hard Limiter Amplitude Guard
audioOut(audioOut > 0.99) = 0.99;
audioOut(audioOut < -0.99) = -0.99;
