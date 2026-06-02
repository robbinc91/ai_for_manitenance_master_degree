# Chapter 2 — Predictive Maintenance

Predictive maintenance is the maintenance strategy that AI enables and transforms. This chapter explains what it is, how it fits among other maintenance approaches, and what data and techniques it relies on.

---

## 2.1 The Maintenance Spectrum

Maintenance strategies exist on a spectrum from reactive to proactive:

| Strategy | When Do You Act? | Advantages | Disadvantages |
|----------|-----------------|------------|---------------|
| **Reactive** (run-to-failure) | After the equipment breaks | No upfront maintenance cost | Unplanned downtime, possible secondary damage |
**Time-Based Preventive** | On a fixed schedule (e.g., every 500 hours) | Simple to plan, reduces unexpected failures | Over-maintenance (replacing parts that still have life), misses failures between intervals |
| **Condition-Based** | When monitored conditions cross a threshold | Maintenance only when needed | Requires sensors and threshold definition |
| **Predictive** | When a model predicts an impending failure | Optimises timing, reduces both downtime and over-maintenance | Requires data infrastructure and modelling expertise |

### Key Insight

Predictive maintenance does **not** replace the other strategies entirely. In practice, organisations use a mix:

- Critical, safety-related components → time-based or condition-based
- Expensive, monitored assets → predictive
- Low-cost, non-critical items → run-to-failure

---

## 2.2 Condition-Based vs. Time-Based Maintenance

### Time-Based Maintenance

Also called **preventive maintenance**. You replace or service components at fixed intervals based on manufacturer recommendations or historical averages.

**Example:** Replace aircraft engine oil filters every 200 flight hours.

**Problem:** Many components fail *before* their expected life (early failures), and many survive *well beyond* it. Time-based maintenance either isn't enough or wastes resources.

### Condition-Based Maintenance

You monitor the actual condition of equipment using sensors and perform maintenance when measured values cross predefined thresholds.

**Example:** Monitor vibration amplitude on a motor bearing. When it exceeds 4.5 mm/s RMS (per ISO 10816), schedule an inspection.

**Limitation:** Thresholds are often conservative and static. They don't account for trends — a slowly increasing vibration that is still below the threshold might indicate an approaching failure.

### Predictive Maintenance Takes It Further

Predictive maintenance uses models to:

1. Detect early degradation trends (before thresholds are crossed)
2. Predict **when** failure is likely to occur
3. Recommend the **optimal** maintenance window

This shifts the question from *"Is the equipment broken?"* to *"When will it break, and what should we do about it?"*

---

## 2.3 Sensors and IoT Data

Predictive maintenance lives and dies by data. Modern industrial environments generate vast amounts of condition data through the **Industrial Internet of Things (IIoT)**.

### Common Sensor Types in Maintenance

| Sensor | Measures | Typical Application |
|--------|----------|-------------------|
| Vibration accelerometers | Frequency and amplitude of mechanical vibration | Bearing faults, misalignment, imbalance |
| Thermocouples / RTDs | Temperature | Overheating motors, electrical connections |
| Pressure transducers | Fluid or gas pressure | Pump degradation, blockages |
| Current/Power sensors | Electrical consumption | Motor load changes, efficiency loss |
| Acoustic emission sensors | High-frequency sound waves | Crack propagation, leaks |
| Oil analysis sensors | Particle count, viscosity, contamination | Gearbox and engine health |
| Cameras / vision sensors | Visual condition | Surface defects, corrosion, leaks |

### Data Characteristics

Industrial sensor data typically has the following properties:

- **High frequency** — readings every millisecond to every minute
- **Multiple channels** — dozens to hundreds of sensors per asset
- **Time-series structure** — each reading is timestamped; the sequence matters
- **Noisy** — real-world measurements contain artefacts and outliers
- **Imbalanced** — failure data is rare compared to normal operation data

> **Challenge:** The imbalance problem means that a model that always predicts "no failure" can achieve 99% accuracy yet be completely useless. Evaluation metrics like precision, recall, and F1-score matter more than raw accuracy.

---

## 2.4 Feature Engineering

Before feeding sensor data into a model, it is usually transformed into meaningful **features**. Feature engineering is the process of creating these inputs.

### Time-Domain Features

Computed directly from sensor readings over a time window:

- Mean, standard deviation, minimum, maximum
- **RMS** (Root Mean Square) — overall vibration energy
- **Crest factor** — ratio of peak to RMS; high values indicate impacts
- **Skewness and kurtosis** — describe the shape of the signal distribution

### Frequency-Domain Features

Obtained by applying a **Fourier Transform** to convert time-series data into frequencies:

- Dominant frequency peaks — indicate specific rotational speeds
- Sideband analysis — reveals modulation patterns from faults
- Spectral kurtosis — identifies frequency bands with transient activity

> **Example:** A bearing defect at a specific location produces vibration at a characteristic frequency. By computing the Fourier transform of accelerometer data, you can detect that frequency even at low amplitude — long before the overall vibration level crosses a threshold.

### Statistical and Trend Features

- Rolling averages and moving trends
- Rate of change (derivative)
- Correlation between sensors (e.g., temperature vs. vibration)

### Deep Learning and Feature Engineering

Deep learning models (especially LSTMs and CNNs applied to time series) can learn useful features automatically from raw data. However, hand-crafted features often still improve performance and provide interpretability that domain experts appreciate.

---

## 2.5 Prognostics and Remaining Useful Life (RUL)

**Prognostics** is the subfield of predictive maintenance focused on predicting *how much useful life remains* in a component or system.

### What Is RUL?

**Remaining Useful Life (RUL)** is the estimated amount of additional operating time (or cycles) before a component reaches a failure threshold.

```
Operating Time →  |---- normal ----|-- degradation --|-- RUL --| X (failure)
                           (past)        (current)    (future)
```

RUL is typically expressed as:

- A point estimate: "RUL = 200 hours"
- A distribution: "RUL = 200 ± 50 hours" (captures uncertainty)
- A survival curve: probability of surviving beyond each future time point

### Why RUL Matters

Knowing RUL enables:

- **Just-in-time maintenance** — perform maintenance close to when it is actually needed, maximising component utilisation
- **Spare parts planning** — order parts with lead time in mind
- **Production scheduling** — plan downtime around low-demand periods
- **Risk management** — high uncertainty in RUL may trigger earlier intervention

### Modelling Approaches for RUL

| Approach | How It Works | Pros | Cons |
|----------|-------------|------|------|
| **Physics-of-Failure** | Mathematical models of degradation mechanisms (fatigue, wear, corrosion) | Interpretable, works with limited data | Requires detailed domain knowledge; complex systems are hard to model |
| **Data-Driven (ML/DL)** | Train models on historical degradation trajectories | Captures complex patterns; no need for explicit physics | Needs large labelled datasets; may not generalise |
| **Hybrid** | Combine physics models with data-driven corrections | Best of both worlds | Most complex to develop and maintain |

---

## 2.6 Case Studies

### Case Study 1: Wind Turbine Bearing Monitoring

Wind turbine operators deploy vibration sensors on gearbox bearings. By analysing vibration spectra, they can detect:

- Inner/outer race defects
- Rolling element damage
- Misalignment

A typical predictive maintenance pipeline:

1. Collect vibration data at 10 kHz sampling rate
2. Compute frequency-domain features every hour
3. Feed features into a machine learning model trained on historical bearing failures
4. Model outputs a health index and estimated RUL
5. Maintenance team schedules bearing replacement during a planned low-wind period

**Result:** Operators report 20-30% reduction in unplanned downtime and significant savings from avoiding full gearbox replacements (catching bearing issues early).

### Case Study 2: Railway Wheelset Monitoring

Rail operators monitor wheelsets using trackside sensors that measure:

- Wheel profile (geometry)
- Bearing temperature
- Impact forces

Data from thousands of wheelsets is analysed to predict which ones require turning (reshaping) or replacement. The model considers:

- Accumulated kilometres
- Operating conditions (curves, gradients, loads)
- Historical maintenance records

**Result:** Condition-based replacement reduces wheelset costs and improves safety compared to fixed-interval policies.

### Case Study 3: Elevator Predictive Maintenance

Elevator companies install IoT sensors that monitor:

- Motor current and voltage
- Door operation cycles and force
- Vibration of guide rails and cables
- Temperature of control cabinets

A machine learning model processes this data to predict:

- Motor degradation
- Door mechanism failures
- Cable wear indicators

Predictions are pushed to maintenance planners' tablets, enabling targeted inspections rather than routine checks of all elevators.

> **Discussion prompt:** Think of a system or piece of equipment relevant to your work or studies. What sensors could be used to monitor it? What failure modes would you try to predict? What data would you need to collect?

---

## Chapter Summary

| Concept | Key Idea |
|---------|----------|
| Maintenance spectrum | Reactive → time-based → condition-based → predictive |
| Predictive maintenance | Uses models to predict *when* failure will occur |
| Sensors and IoT | Foundation of predictive maintenance; provide condition data |
| Feature engineering | Transforming raw sensor data into model inputs |
| RUL | Estimated remaining operating time before failure |
| Modelling approaches | Physics-based, data-driven, or hybrid |

**Next up:** Chapter 3 looks at specific AI applications in maintenance operations — fault diagnosis, anomaly detection, scheduling, and digital twins.
