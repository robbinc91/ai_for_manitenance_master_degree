# Chapter 5 — Exercises

These exercises are designed to help you connect the concepts from the previous chapters to your own research, studies, or professional context. They are conceptual and reflective — no programming expertise is required.

Work through them at your own pace. Use your answers as starting points for discussions, literature reviews, or research proposals.

---

## Exercise 1 — Map Your Domain to the Maintenance Spectrum

**Goal:** Understand where AI could fit in the maintenance practices of a system you know.

### Instructions

1. Think of a piece of equipment, machine, or system relevant to your field (e.g., a CNC machine, a wind turbine, a hospital ventilator, a railway signalling system).

2. Answer the following questions:

   a. What is currently done to maintain it? Classify the current approach on the maintenance spectrum: reactive, time-based preventive, condition-based, or predictive.

   b. What are the most common or costly failure modes?

   c. What data is already collected (logs, sensor readings, inspection reports)? What data is *not* collected but could be?

   d. At which point on the maintenance spectrum do you think this system *should* be? What would it take to get there?

### Example Answer (Partial)

> **System:** Hospital MRI scanner
>
> **Current approach:** Mostly time-based preventive (manufacturer-recommended service intervals) with some reactive elements for unexpected faults.
>
> **Common failures:** Cryogen loss, gradient coil issues, RF amplifier degradation.
>
> **Data available:** Self-diagnostic logs, service records. No continuous vibration or thermal monitoring.
>
> **Target:** Condition-based monitoring of cryogen levels and gradient coil temperature could catch issues early. Predictive models on service log data could forecast RF amplifier failures.

---

## Exercise 2 — Identify an AI Method for a Maintenance Problem

**Goal:** Match a concrete maintenance problem to an AI approach from Chapter 1.

### Instructions

1. Choose one of the following maintenance problems (or define your own):

   - Predicting when a bearing will fail based on vibration data
   - Classifying the type of fault from a photograph of a component
   - Detecting unusual patterns in energy consumption that indicate equipment degradation
   - Generating maintenance work orders from technician voice notes
   - Optimising the weekly schedule for a team of maintenance technicians

2. For your chosen problem, answer:

   a. Is this a supervised learning, unsupervised learning, or reinforcement learning problem? Justify your answer.

   b. What would the input features be? What would the output/prediction be?

   c. What kind of data would you need to collect, and in approximately what quantity?

   d. What are the main challenges in getting good data for this problem?

### Guidance

Use the problem types from Chapter 1:

| If Your Goal Is... | Think About... |
|--------------------|---------------|
| Predicting a category (fault type) | Supervised classification |
| Predicting a number (RUL, cost) | Supervised regression |
| Finding unusual patterns without labels | Unsupervised anomaly detection |
| Making a sequence of decisions (scheduling) | Reinforcement learning or optimisation |
| Working with text (reports, notes) | NLP / large language models |

---

## Exercise 3 — Design a Sensor Monitoring Strategy

**Goal:** Think about the data infrastructure needed for predictive maintenance.

### Instructions

Imagine you have been asked to set up a predictive maintenance program for a fleet of industrial pumps. Design a monitoring strategy by answering:

a. **Which sensors** would you install on each pump? Justify your choices based on the failure modes you want to detect.

b. **At what sampling rate** would you collect data from each sensor? Consider the trade-off between detail and data volume.

c. **Where would the data be processed** — on the edge (at the pump), at a local server, or in the cloud? Justify your architecture choice.

d. **How would you handle the imbalance problem** — the fact that most of the data will be from normally operating pumps, with very few failure examples?

### Hints

- Chapter 2 lists common sensor types and their applications
- Chapter 4 discusses edge vs. cloud processing and transfer learning for small datasets
- There is no single correct answer — the exercise is about making reasoned trade-offs

---

## Exercise 4 — Explainability Scenario

**Goal:** Reflect on the role of explainability in building trust with stakeholders.

### Instructions

Read the following scenario and answer the questions:

> You have deployed a machine learning model that predicts which of 200 motor bearings in a factory will fail in the next 30 days. The model achieves 94% precision and 89% recall. This week, it flags bearing #147 on a critical production line for replacement.
>
> The maintenance supervisor, Maria, has 25 years of experience. She listens to the bearing with a stethoscope, checks the vibration reading on her handheld device, and is convinced the bearing is fine. She asks you: *"Why does your model think this bearing is going to fail? I don't hear anything wrong, and the vibration is within spec."*

Answer:

a. **What explainability technique(s)** would you use to show Maria what the model detected? (Refer to methods from Section 4.1: SHAP, LIME, partial dependence plots, attention visualisation.)

b. **What might the model see that Maria doesn't?** Think about data that is not visible to human inspection (subtle frequency patterns, multi-sensor correlations, early degradation trends).

c. **What should you do if Maria is right and the model is wrong?** How do you handle this case to maintain trust and improve the system?

d. **What should you do if the model is right and Maria is wrong?** How do you communicate this respectfully and constructively?

### Reflection

This exercise highlights that AI in maintenance is not just a technical problem — it is a **human-AI collaboration** challenge. The best technical model fails if the people who need to act on its recommendations do not trust it.

---

## Exercise 5 — Connect to Your Research Topic

**Goal:** Link the workbook content to your own Master's research or academic interests.

### Instructions

Answer the following questions in relation to your own research topic (or a topic you would like to explore):

a. **Research connection:** How do the topics in this workbook relate to your research? Identify at least two specific concepts, methods, or applications from the chapters that are relevant.

b. **Gap identification:** What is *missing* from this workbook that would be useful for your research? What topics, methods, or perspectives were not covered that you think should be?

c. **Emerging opportunity:** Based on Chapter 4 (Emerging Trends), which trend do you think has the most potential impact on your research area? Why?

d. **Research question:** Formulate one research question that combines AI and maintenance, inspired by something you read in this workbook. It does not need to be your actual thesis topic — just an exercise in thinking at the intersection of these fields.

### Example Research Questions

- *"How can transfer learning be used to adapt bearing fault diagnosis models across different operating conditions with minimal target-domain labelled data?"*
- *"What explainability methods are most effective at building technician trust in AI-based fault diagnosis systems?"*
- *"Can generative AI improve the quality and consistency of maintenance documentation in multilingual industrial environments?"*
- *"How does edge AI model accuracy degrade over time in industrial settings, and what retraining strategies mitigate this drift?"*

### Using Your Answers

Your responses to this exercise can serve as:

- Starting points for literature reviews
- Discussion material with your supervisor
- Brainstorming for research proposals or thesis topics
- Inputs for seminar presentations or group discussions

---

## Self-Assessment Checklist

After completing the workbook and exercises, assess your understanding:

| I can... | Yes | Partially | Not yet |
|----------|-----|-----------|---------|
| Explain the difference between supervised, unsupervised, and reinforcement learning | □ | □ | □ |
| Describe the maintenance spectrum and where predictive maintenance fits | □ | □ | □ |
| Name at least three sensor types used in predictive maintenance and what they measure | □ | □ | □ |
| Explain what RUL (Remaining Useful Life) is and why it is useful | □ | □ | □ |
| Describe how anomaly detection differs from fault diagnosis | □ | □ | □ |
| Explain what a digital twin is and how it supports maintenance | □ | □ | □ |
| Discuss at least one emerging trend (XAI, transfer learning, edge AI, generative AI, or robots) | □ | □ | □ |
| Connect AI and maintenance concepts to my own research or interests | □ | □ | □ |

Items marked "Not yet" indicate topics you may want to revisit or explore further.
