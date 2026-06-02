# Chapter 1 — AI Fundamentals

This chapter provides the background in artificial intelligence and machine learning that you will need for the rest of the workbook. If you already have a strong AI background, you may skim this chapter and return for refreshers. If you come from a pure maintenance background, take your time with it.

---

## 1.1 What Is Artificial Intelligence?

**Artificial Intelligence (AI)** is an umbrella term for techniques that enable computers to perform tasks that normally require human intelligence. These tasks include:

- Recognising patterns in data (images, text, sensor signals)
- Making predictions or decisions under uncertainty
- Understanding and generating natural language
- Planning and optimising actions

AI is **not** a single technology. It is a collection of methods, algorithms, and systems that share the goal of mimicking aspects of intelligent behaviour.

### A Brief Timeline

| Era | Milestone |
|-----|-----------|
| 1950s | Turing Test proposed; term "artificial intelligence" coined |
| 1970s-80s | Expert systems — rule-based programs that encode human knowledge |
| 1990s-2000s | Statistical machine learning becomes dominant |
| 2010s | Deep learning revolution (image recognition, speech, NLP) |
| 2020s | Large language models, generative AI, AI in industry at scale |

The jump from 2010s deep learning to today's AI was driven by three factors: **more data**, **more compute power**, and **better algorithms**.

---

## 1.2 Machine Learning vs. Deep Learning

A useful way to think about AI is as nested categories:

```
Artificial Intelligence
└── Machine Learning (ML)
    └── Deep Learning (DL)
```

### Machine Learning

**Machine Learning** is the subset of AI where computers learn patterns from data instead of being explicitly programmed. Instead of writing rules like `"if temperature > 100°C, then alarm"`, you feed the system historical data (temperatures, outcomes) and let it discover the rules itself.

### Deep Learning

**Deep Learning** is a subset of machine learning based on artificial neural networks with many layers ("deep" networks). Deep learning excels at learning from raw, unstructured data (images, audio, text) without requiring manual feature engineering.

**Key difference:** Traditional ML often needs hand-crafted features (e.g., "compute the mean vibration frequency"). Deep learning can learn useful features directly from raw sensor data.

---

## 1.3 Types of Machine Learning

Three main learning paradigms dominate the field:

### Supervised Learning

The model learns from **labelled** data — each training example includes both the input and the correct output.

| Example Inputs | Correct Output (Label) |
|----------------|-----------------------|
| Vibration sensor readings | "Normal" / "Faulty" |
| Past maintenance records | Days until next failure |
| Equipment images | Defect type |

**Common tasks:**
- **Classification** — predicting a category (e.g., fault type)
- **Regression** — predicting a continuous value (e.g., remaining useful life in hours)

> **Maintenance connection:** Supervised learning is the workhorse of predictive maintenance. You need historical data that includes both sensor readings and known failure events.

### Unsupervised Learning

The model receives **unlabelled** data and must find structure on its own.

**Common tasks:**
- **Clustering** — grouping similar data points (e.g., segmenting machines by operating pattern)
- **Dimensionality reduction** — compressing data while preserving important information
- **Anomaly detection** — flagging data points that don't fit any learned pattern

> **Maintenance connection:** Unsupervised learning is valuable when you have sensor data but no labelled failure history. You can still detect "something unusual is happening" even without knowing exactly what failure modes exist.

### Reinforcement Learning

An **agent** learns to make decisions by interacting with an environment. It receives rewards for good actions and penalties for bad ones, and learns a policy that maximises long-term reward.

| Component | Description |
|-----------|-------------|
| Agent | The decision-maker (e.g., a maintenance scheduler) |
| Environment | The world the agent acts in (e.g., a factory floor) |
| Reward | Feedback signal (e.g., +1 for completing maintenance on time, -1 for unexpected downtime) |

> **Maintenance connection:** Reinforcement learning is used for optimising maintenance schedules, allocating repair crews, and managing spare parts inventory.

---

## 1.4 Neural Networks — A Gentle Introduction

Neural networks are the building blocks of deep learning. They are inspired (loosely) by how biological neurons work.

### How a Simple Neural Network Works

1. **Input layer** — receives the data (e.g., sensor readings)
2. **Hidden layer(s)** — each neuron computes a weighted sum of its inputs, applies a non-linear activation function, and passes the result forward
3. **Output layer** — produces the prediction (e.g., probability of failure)

```
Input → [Hidden Layer 1] → [Hidden Layer 2] → Output
(sensor)    (learns        (learns higher-   (failure
 readings)   low-level       level)            prob.)
            patterns)
```

**Training** adjusts the weights using an optimisation algorithm (usually gradient descent) so that the network's predictions match the known labels.

### Specialised Architectures

| Architecture | Best For | Maintenance Use |
|-------------|----------|-----------------|
| Feedforward Neural Network | Tabular data | Predicting failure from sensor summaries |
| Convolutional Neural Network (CNN) | Images | Inspecting components via cameras |
| Recurrent Neural Network (RNN) / LSTM | Sequences over time | Modelling time-series sensor data |
| Transformer | Sequences, especially long ones | Analysing maintenance logs, combining multiple data streams |

---

## 1.5 Natural Language Processing (NLP)

**NLP** enables computers to understand, interpret, and generate human language.

### Why NLP Matters for Maintenance

A large portion of maintenance knowledge exists in **text**:

- Maintenance logs and work orders
- Fault reports written by technicians
- Equipment manuals and standards
- Email threads and incident reports

NLP techniques can:

- **Classify** reports by fault type or urgency
- **Extract** entities (component names, error codes) from free text
- **Summarise** long maintenance histories
- **Search** technical documents semantically (not just keyword matching)

Modern large language models (LLMs) like Claude, GPT, and open-source alternatives have made NLP capabilities accessible without needing to train models from scratch — you can use **prompting** or **fine-tuning** to adapt them to maintenance domains.

---

## 1.6 Computer Vision

**Computer Vision** enables computers to interpret visual information (images and video).

### Maintenance Applications

- **Visual inspection** — detecting cracks, corrosion, or leaks from camera images
- **Thermal imaging analysis** — identifying overheating components
- **Worker safety monitoring** — detecting missing PPE or hazardous situations
- **Reading gauges and dials** — automatically extracting values from instrument panels

Convolutional Neural Networks (CNNs) are the standard architecture for computer vision tasks. Pre-trained models (trained on large general-purpose image datasets) can often be fine-tuned on a small maintenance-specific dataset.

---

## 1.7 Ethical and Practical Considerations

AI in maintenance is not just a technical challenge. Several ethical and practical issues deserve attention:

### Bias and Fairness

Models trained on data from one plant or region may not generalise to others. A model that learns maintenance patterns from a warm climate may fail in a cold one. Always question: *whose data was used, and whose situations are underrepresented?*

### Safety and Accountability

When an AI model recommends (or does not recommend) maintenance, who is responsible if the recommendation is wrong? In safety-critical domains (aviation, nuclear, medical), AI recommendations typically augment — never replace — human judgment.

### Data Privacy

Maintenance systems increasingly collect data from connected devices that may also capture information about workers (location, behaviour). Privacy regulations (e.g., GDPR) apply.

### Transparency

Stakeholders (technicians, managers, regulators) need to understand why an AI system makes certain recommendations. A model that says "perform maintenance now" without explanation faces resistance from experienced technicians.

> **Discussion prompt:** In your own field of work or research, what would make you trust or distrust an AI recommendation about maintenance? What information would you want to see?

---

## Chapter Summary

| Concept | Key Idea |
|---------|----------|
| AI | Umbrella term for systems that perform intelligent tasks |
| Machine Learning | Learning patterns from data rather than hand-coded rules |
| Deep Learning | Neural networks with many layers; excels with raw data |
| Supervised Learning | Needs labelled data; used for classification and regression |
| Unsupervised Learning | Finds patterns without labels; useful for anomaly detection |
| Reinforcement Learning | Learns decisions through reward signals |
| NLP | Working with text data (logs, reports, manuals) |
| Computer Vision | Working with image/video data (inspections, thermal imaging) |
| Ethics | Bias, safety, privacy, and transparency matter in practice |

**Next up:** Chapter 2 explores how these AI concepts come together in predictive maintenance.
