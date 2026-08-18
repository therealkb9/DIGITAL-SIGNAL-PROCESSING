# DIGITAL-SIGNAL-PROCESSING


# 🎧 Audio Acquisition & Noise Reduction Using FIR Filters

> **Digital Signal Processing — DSR117V**
> Tshwane University of Technology — Department of Computer Systems Engineering

##  Overview

This project implements a **digital audio noise-reduction system in MATLAB** using **Finite Impulse Response (FIR) filters** designed with the **Hamming window method**.

A noisy speech recording was acquired in an indoor environment and analysed in both the time and frequency domains. Spectral analysis techniques, including **spectrograms and periodograms**, were used to identify the characteristics of the speech and unwanted noise.

A cascade of **Low-Pass and High-Pass FIR filters** was then designed and optimised to preserve the important speech frequencies while suppressing broadband noise, low-frequency interference and unwanted components.

The project achieved a maximum measured **SNR improvement of 12.1 dB** with a subjective voice clarity score of **9/10** using a 51-tap filter configuration.

---

##  Project Objectives

The main objectives were to:

* Acquire a real-world noisy speech signal.
* Analyse the signal in the time and frequency domains.
* Investigate the frequency characteristics of speech and noise.
* Use spectrograms and periodograms for spectral analysis.
* Design FIR filters using the Fourier Transform/windowing method.
* Apply a Hamming window to the FIR filter design.
* Investigate different filter orders and cutoff frequencies.
* Optimise the filtering configuration for noise reduction.
* Evaluate the resulting audio using SNR and voice clarity.
* Compare the signal before and after filtering.

---

## 🧠 DSP Concepts Used

The project applies several fundamental Digital Signal Processing concepts:

### Sampling and Aliasing

The speech signal was sampled at:

```text
Fs = 44,100 Hz
```

This sampling frequency satisfies the Nyquist criterion for the frequency range considered for human speech, reducing the risk of aliasing.

### Finite Impulse Response (FIR) Filters

FIR filters were selected because they can provide:

* Linear phase characteristics
* Stable implementation
* Predictable frequency responses
* Good suitability for audio applications

The filter output follows the FIR convolution relationship:

```text
y[n] = Σ b[k]x[n-k]
```

### Hamming Window

The Hamming window was used to truncate the ideal filter response while reducing spectral ripple and the Gibbs phenomenon.

The window is defined as:

```text
w[n] = 0.54 - 0.46cos(2πn/(N-1))
```

### Spectrogram

A spectrogram was used to visualise how the frequency content of the speech signal changes over time.

### Periodogram

A periodogram was used to estimate the power spectral density and identify dominant frequency components.

### Signal-to-Noise Ratio

SNR was used as a quantitative measure of the quality of the filtered signal.

A higher SNR indicates a cleaner signal relative to the remaining noise.

---

## 🎙️ Audio Acquisition

A **10–15 second noisy speech recording** was captured using a smartphone in a noisy indoor environment.

The recording contained:

* Human speech
* TV-related noise
* Ambient background noise
* Low-frequency interference
* Broadband noise

The recording was saved as an MP3 file and imported into MATLAB for processing.

The final test recording had:

| Property           |      Value |
| ------------------ | ---------: |
| Sampling frequency |   44.1 kHz |
| Duration           | 15 seconds |
| Number of samples  |    661,500 |
| Bit depth          |     16-bit |

---

## 🔬 Signal Analysis

The original recording was analysed using:

1. Time-domain waveform
2. Spectrogram
3. Periodogram / Power Spectral Density

The analysis showed that speech energy was concentrated primarily below approximately **4 kHz**, while broadband noise extended over a much wider frequency range.

A two-stage filtering strategy was therefore implemented:

```text
Noisy Audio
     │
     ▼
┌──────────────┐
│   Low-Pass   │
│    Filter    │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│  High-Pass   │
│    Filter    │
└──────┬───────┘
       │
       ▼
 Cleaned Speech
```

The LPF was used to suppress high-frequency noise while the HPF attenuated low-frequency rumble and DC components.

---

## ⚙️ Filter Design

The FIR filters were designed using MATLAB's `fir1()` function with a Hamming window.

```matlab
b_lpf = fir1(n_taps - 1, fc_lpf/(Fs/2), ...
            'low', hamming(n_taps));

b_hpf = fir1(n_taps - 1, fc_hpf/(Fs/2), ...
            'high', hamming(n_taps));
```

Frequency responses were evaluated using `freqz()`.

---

## 🧪 Parameter Optimisation

Multiple filter configurations were tested.

### Low-Pass Cutoff Frequencies

```text
1500 Hz
2500 Hz
3000 Hz
3400 Hz
4000 Hz
5000 Hz
```

### High-Pass Cutoff Frequencies

```text
50 Hz
80 Hz
100 Hz
120 Hz
150 Hz
200 Hz
```

### Filter Tap Counts

```text
21 taps
31 taps
51 taps
101 taps
```

This resulted in **144 different filter configurations** being evaluated.

For each configuration, the filters were cascaded and the resulting SNR was calculated.

---

## 🏆 Best Configuration

The optimal configuration was:

| Parameter            | Optimal Value |
| -------------------- | ------------: |
| Filter type          |           FIR |
| Window               |       Hamming |
| Number of taps       |        **51** |
| LPF cutoff           |   **3400 Hz** |
| HPF cutoff           |    **100 Hz** |
| SNR improvement      |   **12.1 dB** |
| Voice clarity        |      **9/10** |
| Stopband attenuation |    **≈65 dB** |
| Transition width     |   **≈200 Hz** |

The 51-tap configuration was selected because increasing the filter to 101 taps provided negligible additional SNR improvement while increasing processing latency.

---

## 📊 Experimental Results

|   Taps |  LPF Cutoff | HPF Cutoff |         SNR | Voice Clarity |
| -----: | ----------: | ---------: | ----------: | ------------: |
|     21 |     3000 Hz |     100 Hz |      8.3 dB |          6/10 |
|     31 |     3400 Hz |     120 Hz |     11.7 dB |          8/10 |
| **51** | **3400 Hz** | **100 Hz** | **12.1 dB** |      **9/10** |
|    101 |     3400 Hz |     100 Hz |     12.1 dB |          9/10 |

### Why 51 Taps?

The 21-tap filter provided insufficient attenuation, while the 31-tap configuration improved performance but introduced some passband ripple.

The 51-tap configuration provided the best balance between:

* Noise attenuation
* Speech clarity
* Transition bandwidth
* Computational efficiency
* Processing latency

Increasing the order to 101 taps produced practically no improvement in SNR, making the additional computational cost unnecessary.

---

## 📈 Before vs After Filtering

The project compared spectrograms before and after filtering to verify the effectiveness of the proposed solution.

```matlab
figure;

subplot(2,1,1);
spectrogram(audioData, hamming(512), 256, 1024, Fs, 'yaxis');
title('Before Filtering');

subplot(2,1,2);
spectrogram(filtered_final, hamming(512), 256, 1024, Fs, 'yaxis');
title('After Optimal Cascade Filtering');
```

The filtered signal demonstrated a substantial reduction in the noise floor while retaining the primary spectral components associated with the speaker's voice.

---

## 💻 Technologies & Tools

* **MATLAB**
* MATLAB Signal Processing Toolbox
* FIR Digital Filtering
* Hamming Window
* FFT / Frequency-Domain Analysis
* Spectrogram
* Periodogram / Welch PSD
* Signal-to-Noise Ratio Analysis
* Digital Audio Processing


The program will:

1. Load the audio.
2. Convert stereo audio to mono.
3. Analyse the signal.
4. Generate the spectrogram.
5. Calculate the power spectral density.
6. Design FIR filters.
7. Test different filter configurations.
8. Determine the optimal configuration.
9. Apply the optimal cascade.
10. Calculate SNR.
11. Generate comparison plots.
12. Save the filtered audio.

---

## 📤 Output Files

The system generates:

```text
filtered_noise_only.wav
filtered_voice_clear.wav
```

The final filtered recording represents the output of the optimised FIR filtering system.

---

## 📌 Performance

The implementation demonstrated:

| Metric                |  Result |
| --------------------- | ------: |
| Audio duration        |    15 s |
| Processing time       |  0.47 s |
| Memory usage          |  ~12 MB |
| Real-time feasibility |     Yes |
| Complexity            |    O(N) |
| Best SNR              | 12.1 dB |
| Voice clarity         |    9/10 |

---

## 🎓 Academic Context

This project was completed for:

**DSR117V — Digital Signal Processing**

**Department of Computer Systems Engineering**
**Tshwane University of Technology**

The project focused on practical implementation of DSP concepts including signal acquisition, sampling, spectral analysis, FIR filter design, windowing, filtering and performance evaluation.

---

## 👥 Project Team

| Member       | Student Number |
| ------------ | -------------: |
| KL Baloyi    |      220074390 |
| RR Tshotheli |       22272717 |
| S Makani     |      222823293 |
| VB Dlamini   |      218331963 |

---

##References

1. L. Tan and J. Jiang, *Digital Signal Processing: Fundamentals and Applications*, 3rd ed., Academic Press, 2013.
2. A. V. Oppenheim and R. W. Schafer, *Discrete-Time Signal Processing*, 3rd ed., Pearson, 2010.
3. J. G. Proakis and D. K. Manolakis, *Digital Signal Processing: Principles, Algorithms, and Applications*, 4th ed., Pearson, 2014.
4. J. O. Smith, *Spectral Audio Signal Processing*, W3K Publishing.
5. The MathWorks, *FIR Filter Design*, MATLAB Documentation.
6. The MathWorks, *Spectrogram and Periodogram Analysis*, MATLAB Documentation.

---

## ⭐ Key Result

The project successfully demonstrated that **Hamming-windowed FIR filtering can effectively reduce noise from a real-world speech recording while preserving important speech characteristics**.

The optimal configuration of:

```text
51 taps
3400 Hz LPF
100 Hz HPF
Hamming window
```

achieved a measured **12.1 dB SNR improvement** and **9/10 voice clarity**, providing a practical balance between filtering performance and computational efficiency.

---

## 📄 License

This project was developed for academic purposes as part of the DSR117V Digital Signal Processing course at Tshwane University of Technology.
