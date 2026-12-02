# RF-Signal-Processing-Pipeline-Functional-Architecture
Excited to share a recent engineering project where I built a full 5-stage RF (Radio Frequency) Signal Processing Pipeline running completely client-side in JavaScript and HTML5 Canvas! 
RF Signal Processing Pipeline
A single-file, zero-dependency browser application that simulates complex IQ (in-phase and quadrature) radio-frequency samples and runs them through a five-stage DSP pipeline with live spectrum, waterfall spectrogram, peak detection, and CSV export.

Features
Five-Stage DSP Pipeline: Simulates acquisition at 2.4 MS/s (32,768 samples), optional mean DC removal and 4× windowed-sinc decimation (63 taps, 0.45 / D cutoff, Hamming window), Welch power spectral density estimation (NFFT = 1024, Hann window, 50% overlap), median noise-floor and local-peak SNR extraction, and tabular/CSV detection output.

Configurable Signal & Noise Controls: Adjust noise level (0.02–0.30), detection threshold (3–20 dB above floor), Carrier 1 frequency (20–280 kHz) and modulation (Tone, FM at 3 kHz rate / 5 rad index, or BPSK at 10 kbaud / 240 samples per symbol), toggle DC removal, 4× decimation, and burst switching on Carrier 2 (-200 kHz), inspect output after stage 1, 2, or 3, and step noise seeds every second in Live mode.

Dual Visualizations & CSV Export: Renders a high-DPI PSD plot with threshold line and detected peaks plus a downward-scrolling spectrogram waterfall, alongside a detections table, editable/copyable CSV (freq_khz,level_db,snr_db), and automatic light/dark theme support.

Usage
Open RF signal processing pipeline (1).html (or index.html) directly in any modern web browser—no build step or external dependencies required.

Adjust the sliders, checkboxes, and dropdowns to inspect how DC offset, decimation, modulation type, and Carrier 2 bursts affect the spectrum and waterfall.

Click Copy CSV to copy detected carrier frequencies, levels (dB), and SNRs (dB) to the clipboard.

Architecture
Everything lives inside a single HTML file (<!doctype html>) containing embedded CSS custom properties for light/dark themes, DOM controls, two <canvas> elements (#cv for PSD and #wf for waterfall), and inline JavaScript implementing a seeded Mulberry32 PRNG, radix-2 Cooley-Tukey FFT (fft), signal generator (simulate), conditioning filters (removeDC, decimate), spectral estimators (welch, spec), peak detector (extract), and canvas renderers (plot, waterfall).
