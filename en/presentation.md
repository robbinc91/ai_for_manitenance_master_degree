<div class="slide title" data-section="title">

# AI and Maintenance

### Master's-Level Course

An introduction to how artificial intelligence is transforming maintenance engineering — from predicting equipment failures to optimising schedules with machine learning.

</div>

<div class="slide" data-section="intro">
<div class="content"><span class="section-marker">Introduction</span>

## Course Objectives

After this course you will be able to:

1. Explain the main AI/ML families (supervised, unsupervised, reinforcement learning, deep learning)
2. Describe predictive maintenance and how it differs from traditional strategies
3. Identify at least four concrete AI applications in maintenance operations
4. Discuss emerging trends: XAI, edge AI, transfer learning, generative AI
5. Connect these ideas to your own research or professional interests

</div>
</div>

<div class="slide" data-section="intro">
<div class="content"><span class="section-marker">Introduction</span>

## Key Takeaways

- **AI is a toolset, not magic** — every method starts with a clear problem and good data
- **Predictive maintenance sits on a spectrum** — reactive → preventive → predictive
- **Sensors and IoT are the foundation** — without condition data, AI has nothing to learn
- **Explainability matters** — black-box models are not enough for safety-critical decisions
- **The field is moving fast** — digital twins, edge AI, generative AI are only 2-5 years old in industry

</div>
</div>

<div class="slide" data-section="ch1">
<div class="content"><span class="section-marker">Chapter 1 - AI Fundamentals</span>

## What Is AI?

**Artificial Intelligence** — an umbrella term for techniques enabling computers to perform tasks requiring human intelligence:

- Recognising patterns in data (images, text, sensor signals)
- Making predictions under uncertainty
- Understanding and generating natural language
- Planning and optimising actions

</div>
</div>

<div class="slide" data-section="ch1">
<div class="content"><span class="section-marker">Chapter 1 - AI Fundamentals</span>

## AI Timeline

| Era | Milestone |
|-----|-----------|
| 1950s | Turing Test; term "AI" coined |
| 1970s-80s | Expert systems (rule-based) |
| 1990s-2000s | Statistical machine learning |
| 2010s | Deep learning revolution |
| 2020s | Large language models, generative AI, AI at scale |

**Three drivers:** More data + More compute + Better algorithms

</div>
</div>

<div class="slide" data-section="ch1">
<div class="content"><span class="section-marker">Chapter 1 - AI Fundamentals</span>

## AI / ML / DL — Nested Categories

```
Artificial Intelligence
└── Machine Learning (ML)
    └── Deep Learning (DL)
```

| Level | Definition | Key Difference |
|-------|-----------|---------------|
| **AI** | Systems that perform intelligent tasks | Umbrella term |
| **ML** | Learning patterns from data instead of hand-coded rules | Data-driven vs rule-based |
| **DL** | Neural networks with many layers | Learns features from raw data automatically |

> Traditional ML needs hand-crafted features. Deep learning learns them directly from raw sensor data.

</div>
</div>

<div class="slide" data-section="ch1">
<div class="content"><span class="section-marker">Chapter 1 - AI Fundamentals</span>

## Types of Machine Learning

### Supervised Learning
- **Labelled data** — input + correct output
- Tasks: **Classification** (fault type), **Regression** (RUL in hours)

### Unsupervised Learning
- **Unlabelled data** — model finds structure on its own
- Tasks: Clustering, anomaly detection

### Reinforcement Learning
- **Agent learns by trial and error** with rewards/penalties
- Use: Optimising schedules, allocating crews

</div>
</div>

<div class="slide" data-section="ch1">
<div class="content"><span class="section-marker">Chapter 1 - AI Fundamentals</span>

## Neural Networks

```
Input → [Hidden Layer 1] → [Hidden Layer 2] → Output
(sensor)    (low-level       (higher-level)     (failure
 readings)   patterns)                      prob.)
```

1. **Input layer** receives data
2. **Hidden layer(s)** compute weighted sums + non-linear activations
3. **Output layer** produces prediction
4. **Training** adjusts weights via gradient descent

</div>
</div>

<div class="slide" data-section="ch1">
<div class="content"><span class="section-marker">Chapter 1 - AI Fundamentals</span>

## Neural Network Architectures

| Architecture | Best For | Maintenance Use |
|-------------|----------|----------------|
| Feedforward NN | Tabular data | Failure prediction from sensor summaries |
| CNN | Images | Visual inspection of components |
| RNN / LSTM | Time sequences | Time-series sensor data |
| Transformer | Long sequences | Maintenance logs, multi-stream data |

</div>
</div>

<div class="slide" data-section="ch1">
<div class="content"><span class="section-marker">Chapter 1 - AI Fundamentals</span>

## NLP and Computer Vision

### Natural Language Processing (NLP)
Much maintenance knowledge exists in **text**: logs, fault reports, manuals, incident reports.

NLP can: classify reports, extract entities, summarise histories, search semantically.

### Computer Vision
Enables computers to interpret images and video:
- Visual inspection (cracks, corrosion, leaks)
- Thermal imaging analysis (overheating components)
- Worker safety monitoring (missing PPE)
- Reading gauges and dials automatically

</div>
</div>

<div class="slide" data-section="ch1">
<div class="content"><span class="section-marker">Chapter 1 - AI Fundamentals</span>

## Ethical Considerations

| Issue | Why It Matters |
|-------|---------------|
| **Bias** | Models from one plant/region may not generalise |
| **Safety & Accountability** | Who is responsible if an AI recommendation is wrong? |
| **Data Privacy** | Connected devices may capture worker data (GDPR) |
| **Transparency** | Technicians resist unexplained recommendations |

> AI recommendations **augment** — never replace — human judgment in safety-critical domains.

</div>
</div>

<div class="slide" data-section="ch2">
<div class="content"><span class="section-marker">Chapter 2 - Predictive Maintenance</span>

## The Maintenance Spectrum

| Strategy | When Do You Act? | Pros | Cons |
|----------|-----------------|------|------|
| **Reactive** | After breakdown | No upfront cost | Unplanned downtime, secondary damage |
| **Time-Based Preventive** | Fixed schedule (e.g., every 500h) | Simple to plan | Over-maintenance, misses failures |
| **Condition-Based** | When conditions cross threshold | Only when needed | Requires sensors + thresholds |
| **Predictive** | When model predicts failure | Optimises timing, reduces downtime | Needs data + modelling expertise |

> Predictive maintenance does **not** replace others — organisations use a mix based on criticality.

</div>
</div>

<div class="slide" data-section="ch2">
<div class="content"><span class="section-marker">Chapter 2 - Predictive Maintenance</span>

## How Predictive Maintenance Goes Further

### Time-Based
Replace oil filters every 200 flight hours.
**Problem:** Some fail before, some survive well beyond.

### Condition-Based
Monitor vibration; alert when > 4.5 mm/s RMS.
**Limitation:** Static thresholds miss slow degradation trends.

### Predictive Maintenance Uses Models To:
1. Detect early degradation trends (before thresholds)
2. Predict **when** failure is likely
3. Recommend the **optimal** maintenance window

> Shifts from *"Is it broken?"* to *"When will it break and what should we do?"*

</div>
</div>

<div class="slide" data-section="ch2">
<div class="content"><span class="section-marker">Chapter 2 - Predictive Maintenance</span>

## Sensors and IoT Data

| Sensor | Measures | Application |
|--------|----------|-------------|
| Vibration accelerometers | Frequency & amplitude | Bearing faults, misalignment |
| Thermocouples / RTDs | Temperature | Overheating motors |
| Pressure transducers | Fluid/gas pressure | Pump degradation |
| Current/Power sensors | Electrical consumption | Motor load, efficiency loss |
| Acoustic emission | High-frequency sound | Crack propagation, leaks |
| Oil analysis | Particles, viscosity | Gearbox health |
| Cameras | Visual condition | Surface defects, corrosion |

### Data Characteristics
- High frequency, multi-channel, time-series, noisy, **imbalanced** (failure data is rare)

</div>
</div>

<div class="slide" data-section="ch2">
<div class="content"><span class="section-marker">Chapter 2 - Predictive Maintenance</span>

## Feature Engineering

Transforming raw sensor data into meaningful model inputs:

### Time-Domain
- Mean, std dev, RMS, crest factor, skewness, kurtosis

### Frequency-Domain (Fourier Transform)
- Dominant frequency peaks, sideband analysis, spectral kurtosis

### Statistical & Trend
- Rolling averages, rate of change, cross-sensor correlations

> Deep learning can learn features automatically, but hand-crafted features often improve performance and interpretability.

</div>
</div>

<div class="slide" data-section="ch2">
<div class="content"><span class="section-marker">Chapter 2 - Predictive Maintenance</span>

## Remaining Useful Life (RUL)

The estimated operating time before a component reaches failure.

```
Time → |---- normal ----|-- degradation --|-- RUL --| X (failure)
            (past)        (current)    (future)
```

**Expressed as:** Point estimate (200h), distribution (200 ± 50h), or survival curve

### Why RUL Matters
- Just-in-time maintenance
- Spare parts planning
- Production scheduling
- Risk management

</div>
</div>

<div class="slide" data-section="ch2">
<div class="content"><span class="section-marker">Chapter 2 - Predictive Maintenance</span>

## RUL Modelling Approaches

| Approach | Pros | Cons |
|----------|------|------|
| Physics-of-Failure | Interpretable, works with limited data | Needs domain knowledge |
| Data-Driven (ML/DL) | Captures complex patterns | Needs large datasets |
| Hybrid | Best of both | Most complex to develop |

</div>
</div>

<div class="slide" data-section="ch2">
<div class="content"><span class="section-marker">Chapter 2 - Predictive Maintenance</span>

## Case Studies

### Wind Turbine Bearing Monitoring
- Vibration sensors → frequency features → ML model → health index + RUL
- **Result:** 20-30% reduction in unplanned downtime

### Railway Wheelset Monitoring
- Trackside sensors measure wheel profile, bearing temp, impact forces
- **Result:** Condition-based replacement reduces costs, improves safety

### Elevator Predictive Maintenance
- IoT sensors on motor, door cycles, vibration, temperature
- Predictions pushed to technician tablets for targeted inspections

</div>
</div>

<div class="slide" data-section="ch3">
<div class="content"><span class="section-marker">Chapter 3 - AI in Operations</span>

## Fault Diagnosis

Identifies **what** is wrong (vs. prediction which answers **when**).

### Diagnosis Pipeline
1. **Detection** — fault exists? (yes/no)
2. **Isolation** — which fault type / location?
3. **Quantification** — how severe?

### AI Methods
| Model | When to Use |
|-------|-------------|
| Random Forest | Default for tabular sensor data |
| SVM | Moderate-sized datasets |
| Neural Networks | Large datasets or raw signals |
| Decision Trees | When interpretability is key |

### Challenges
- Multiple simultaneous faults, varying conditions, new fault types, label quality

</div>
</div>

<div class="slide" data-section="ch3">
<div class="content"><span class="section-marker">Chapter 3 - AI in Operations</span>

## Anomaly Detection

Flags **any** unusual behaviour — including unseen failure modes.

| Method | How | Best For |
|--------|-----|----------|
| Statistical control charts | Values outside ±3σ | Single-sensor monitoring |
| Autoencoders | High reconstruction error = anomaly | Multi-sensor, complex patterns |
| One-Class SVM | Boundary around normal data | Moderate datasets |
| Isolation Forest | Anomalies isolate easier | High-dimensional data |
| Recurrent autoencoders | Temporal reconstruction error | Time-series data |

> The anomaly threshold requires domain expert tuning — too low = false alarms, too high = missed faults.

</div>
</div>

<div class="slide" data-section="ch3">
<div class="content"><span class="section-marker">Chapter 3 - AI in Operations</span>

## Root Cause Analysis

AI augments traditional methods (5 Whys, Fishbone Diagrams) by:
- Finding variables that consistently precede failures
- Building causal graphs from sensor data
- Mining historical reports for cause-effect patterns

**Example:** Pump failure → seal degradation → motor overheating → **root cause: reduced cooling water flow**

</div>
</div>

<div class="slide" data-section="ch3">
<div class="content"><span class="section-marker">Chapter 3 - AI in Operations</span>

## Maintenance Scheduling Optimisation

A complex problem with constraints: asset availability, crews, spare parts, skills, weather, costs.

| Approach | Description |
|----------|-------------|
| Mathematical optimisation (MIP) | Optimal schedules with solvers |
| Heuristics (genetic algorithms) | Good solutions quickly |
| Reinforcement learning | Adapts to changing conditions |

> Best systems are **human-in-the-loop**: AI proposes, humans dispose.

</div>
</div>

<div class="slide" data-section="ch3">
<div class="content"><span class="section-marker">Chapter 3 - AI in Operations</span>

## Digital Twins

A **virtual, dynamic replica** of a physical asset, continuously updated with real-time data.

```
Physical Asset ←── sensor data ──→ Digital Twin
                                    ├── Simulation engine
                                    ├── AI/ML models
                                    └── Visualisation interface
```

| Level | Capability |
|-------|-----------|
| 1. Static model | 3D CAD; no live data |
| 2. Descriptive | Shows current state |
| 3. Diagnostic | Explains why |
| 4. Predictive | Forecasts what will happen |
| 5. Prescriptive | Recommends actions |

> Most industrial twins today are at levels 2-3. Levels 4-5 require mature AI integration.

</div>
</div>

<div class="slide" data-section="ch4">
<div class="content"><span class="section-marker">Chapter 4 - Emerging Trends</span>

## Emerging Trend: Explainable AI (XAI)

In maintenance, explainability is a **practical necessity**, not optional.

| Technique | What It Does |
|-----------|-------------|
| **SHAP** | Shows which features drove each prediction |
| **LIME** | Approximates model locally with simple rules |
| **Partial dependence plots** | Shows feature impact across dataset |
| **Attention visualisation** | Highlights which input parts the model focused on |

### The Trade-off
Complex models = more accurate but harder to explain. Use XAI methods to explain complex models rather than falling back to simpler ones.

</div>
</div>

<div class="slide" data-section="ch4">
<div class="content"><span class="section-marker">Chapter 4 - Emerging Trends</span>

## Emerging Trend: Transfer Learning

Solves the **data scarcity** problem in industrial AI.

```
Source Domain          Transfer              Target Domain
(plentiful data)  ────────────→  (limited data)
e.g., 100 motors            fine-tune        e.g., 3 new motors
```

### Scenarios
- **Same equipment, different sites** — train at Factory A, fine-tune at Factory B
- **Similar equipment, different task** — bearing fault model adapted for gearbox
- **Simulation-to-real** — pre-train on synthetic data, fine-tune on real data

### Benefits
- Less labelled failure data needed
- Deploy AI on new assets without waiting years

</div>
</div>

<div class="slide" data-section="ch4">
<div class="content"><span class="section-marker">Chapter 4 - Emerging Trends</span>

## Emerging Trend: Edge AI

Running AI models **on devices** instead of sending all data to the cloud.

| Aspect | Cloud | Edge | Hybrid |
|--------|-------|------|--------|
| Latency | Higher | Milliseconds | Low for critical alerts |
| Bandwidth | High | Minimal | Optimised |
| Privacy | Data leaves site | Data on-site | Selective |
| Reliability | Network-dependent | Works offline | Best of both |

### Model Optimisation for Edge
- **Quantisation** — 32-bit float → 8-bit integer
- **Pruning** — remove unimportant weights
- **Knowledge distillation** — small student mimics large teacher

</div>
</div>

<div class="slide" data-section="ch4">
<div class="content"><span class="section-marker">Chapter 4 - Emerging Trends</span>

## Emerging Trend: Generative AI

Large language models for maintenance documentation:

| Application | Description |
|-------------|-------------|
| Work order generation | Convert alerts into structured work orders |
| Report summarisation | Weeks of data → readable management report |
| Knowledge base queries | Natural language: "What was done on pump P-101?" |
| Procedure generation | Draft procedures from manuals + history |

### Key Risk: Hallucination
**Mitigation:** Use **RAG** (Retrieval-Augmented Generation) — retrieve real documents first, then synthesise. Always require human review.

</div>
</div>

<div class="slide" data-section="ch4">
<div class="content"><span class="section-marker">Chapter 4 - Emerging Trends</span>

## Emerging Trend: Autonomous Robots

| Robot Type | Environment | Task |
|------------|------------|------|
| Crawler robots | Pipes, tanks | Internal inspection |
| Drones (UAV) | Outdoor, rooftops | Visual & thermal inspection |
| Rail-mounted | Tunnels, crawlspaces | Confined space inspection |
| Wheeled/tracked | Factory floors | Patrol, gas detection |
| Underwater ROVs | Offshore, hulls | Subsea inspection |

### AI Capabilities
- Autonomous navigation, on-board defect detection, sensor fusion, path optimisation

> **Future:** Convergence of robots + edge AI + digital twins → fully autonomous maintenance systems.

</div>
</div>

<div class="slide" data-section="ch5">
<div class="content"><span class="section-marker">Chapter 5 - Exercises</span>

## Exercises Overview

Five conceptual exercises connect theory to practice:

| # | Exercise | Focus |
|---|----------|-------|
| 1 | Map Your Domain to the Maintenance Spectrum | Where can AI fit in systems you know? |
| 2 | Identify an AI Method for a Problem | Match problems to AI approaches |
| 3 | Design a Sensor Monitoring Strategy | Data infrastructure for predictive maintenance |
| 4 | Explainability Scenario | Building trust with stakeholders |
| 5 | Connect to Your Research | Link concepts to your Master's work |

</div>
</div>

<div class="slide" data-section="ch5">
<div class="content"><span class="section-marker">Chapter 5 - Exercises</span>

## Self-Assessment Checklist

After the course, you should be able to:

| Skill | Status |
|-------|--------|
| Explain supervised vs. unsupervised vs. reinforcement learning | □ |
| Describe the maintenance spectrum and where predictive maintenance fits | □ |
| Name 3+ sensor types and what they measure | □ |
| Explain RUL and why it is useful | □ |
| Describe how anomaly detection differs from fault diagnosis | □ |
| Explain what a digital twin is | □ |
| Discuss at least one emerging trend | □ |
| Connect AI and maintenance to your own research | □ |

</div>
</div>

<div class="slide" data-section="ch5">
<div class="content"><span class="section-marker">Chapter 5 - Exercises</span>

## Course Summary

### What We Covered

| Chapter | Topic | Core Message |
|---------|-------|-------------|
| 1 | AI Fundamentals | AI/ML/DL are nested toolsets for learning from data |
| 2 | Predictive Maintenance | Models predict *when* failure occurs, enabling just-in-time maintenance |
| 3 | AI in Operations | Diagnosis, anomaly detection, root cause, scheduling, digital twins |
| 4 | Emerging Trends | XAI, transfer learning, edge AI, generative AI, robots |
| 5 | Exercises | Connect concepts to your own domain |

### The Big Picture

AI transforms maintenance from **reactive** to **proactive** — but success requires good data, domain expertise, explainable models, and human-AI collaboration.

</div>
</div>

<div class="slide end">

# Thank You

## Questions & Discussion

### Resources
- Course workbook available in English (`en/`) and Spanish (`es/`)
- Generate PDFs with `md-to-pdf` (see `README.md`)

</div>
