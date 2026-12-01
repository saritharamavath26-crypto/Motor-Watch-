[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/saritharamavath26-crypto/Motor-Watch-/blob/main/MotorWatch.ipynb)
# MotorWatch — Motor Vibration Anomaly Detection with DSP

A reproducible, **software-only** exploration of signal-based condition monitoring for rotating machinery, built with Python. This repository demonstrates simulated vibration generation, time- and frequency-domain feature extraction, interpretable anomaly detection, and held-out simulation benchmarking.

> **Important:** This project uses synthetic motor vibration, not accelerometer measurements. The metrics below describe this specific simulation; they are **not** evidence of accuracy on real motors.

## Project overview

The goal is to identify when a modeled vibration signal departs from normal operating behavior. The notebook generates three operating scenarios:

- **Healthy:** A rotating component near 25 Hz, a harmonic, and measurement noise.
- **Unbalance-style anomaly:** Increased vibration amplitude at the rotating frequency after 6 seconds.
- **Impulsive-style anomaly:** Repeated short vibration pulses after 6 seconds.

These are simplified patterns for a DSP experiment. They do not establish real mechanical fault diagnoses.

## Signal-processing workflow

1. Generate 12-second simulated signals sampled at **400 Hz**.
2. Divide each recording into non-overlapping **1-second windows**.
3. Calculate **RMS**, **crest factor**, and **high-frequency power fraction** (65–180 Hz), plus dominant frequency.
4. Calibrate thresholds on **20 separate healthy training recordings** using mean + 4 standard deviations for three features.
5. Predict an anomaly if **any** threshold is exceeded.
6. Evaluate on **90 held-out recordings** (30 per scenario), including both normal and injected-fault windows.

The evaluation uses distinct training and testing seeds, but windows within each recording are correlated. Performance must not be interpreted as validation on real industrial data.

## Results — held-out synthetic benchmark

| Metric | Result |
| --- | ---: |
| Total evaluation windows | 1,080 |
| True positives | 360 |
| True negatives | 718 |
| False positives | 2 |
| False negatives | 0 |
| Precision | 99.45% |
| Recall | 100.00% |
| F1 score | 99.72% |
| False-positive rate | 0.28% |

All results were produced by executing the notebook, using the published parameters and seed. These near-perfect values reflect an intentionally separable synthetic dataset. They should not be used to suggest real-world detection performance.

## Generated visuals

### Simulated vibration signals
![Synthetic vibration under three conditions](figures/vibration_scenarios.png)

### Frequency-domain analysis
![Post-onset power spectral density](figures/frequency_spectrum.png)

### Anomaly detection timeline
![Detection timeline](figures/detection_timeline.png)

### Held-out confusion matrix
![Confusion matrix](figures/confusion_matrix.png)

## Repository contents

```text
MotorWatch/
├── MotorWatch.ipynb           # Full reproducible Colab notebook (outputs included)
├── README.md                 # Problem, design, limitations and results
├── requirements.txt          # Python dependencies
├── figures/
│   ├── vibration_scenarios.png
│   ├── frequency_spectrum.png
│   ├── detection_timeline.png
│   └── confusion_matrix.png
└── results/
    ├── benchmark_summary.csv
    ├── scenario_breakdown.csv
    └── window_predictions.csv
```

## Run the project

**Google Colab:** Upload `MotorWatch.ipynb` to Colab and select **Runtime → Run all**. The notebook exports data to `results/` and figures to `figures/` in the current working folder. In Colab, use the Files sidebar to retrieve generated outputs if needed.

**Local Python:**

```bash
python -m pip install -r requirements.txt
jupyter notebook MotorWatch.ipynb
```

Run all cells in order. The notebook has been executed, and its outputs are saved inside the `.ipynb` file for immediate preview on GitHub.

## Design decisions

- **400 Hz sampling:** Nyquist frequency is 200 Hz; sufficient for the chosen simulated components. A real sensor and hardware bandwidth would require an independent sampling study.
- **One-second windows:** A practical baseline providing interpretable one-second detection decisions; shorter windows would trade spectral resolution for response speed.
- **Welch PSD:** Reduces the variance of frequency-domain power estimates compared with a single raw periodogram.
- **Simple thresholds:** Transparent and easy to inspect; mean-plus-four-standard-deviations is not guaranteed robust to drift or outliers.
- **Fixed seeds:** Makes the experiment reproducible. They do not create real-world generalization.

## Limitations and next steps

1. No real-world vibration sensor data or hardware testing.
2. Fault patterns are simplified, easily distinguishable synthetic effects rather than physically validated machine behaviors.
3. No changes in motor load, temperature, mounting, sensor orientation, or other operating conditions.
4. The detector flags anomalies, **not fault classes**; it cannot prove that an anomaly is caused by unbalance or bearing damage.
5. No latency, memory, embedded deployment, or industrial reliability assessment.

Useful next experiments: inject load/RPM drift, stress-test unseen noise distributions, evaluate median/MAD thresholds, validate on a correctly licensed public vibration dataset, and profile runtime for embedded hardware.

## Discussion points for technical interviews

- Why is the sampling frequency 400 Hz, and what does Nyquist mean here?
- Why use RMS, crest factor and spectral power together?
- Why separate threshold training from evaluation signals?
- Why does high synthetic benchmark performance not guarantee real-motor reliability?
- How would sensor noise, RPM variation and real data change the pipeline?

**Tech stack:** Python · NumPy · Pandas · SciPy · Matplotlib · Jupyter / Google Colab
