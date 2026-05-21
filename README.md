# 🔐 FL-MIA-Defense
### Membership Inference Attacks on Federated Learning — and How to Stop Them

> *"Federated learning promises privacy by never sharing raw data. This project asks: is that promise enough?"*

---

## Overview

**FL-MIA-Defense** is a hands-on research prototype that demonstrates a critical privacy vulnerability in federated learning systems — and evaluates a differential privacy defense against it.

The project simulates a realistic federated learning setup across multiple clients, launches a membership inference attack (MIA) on the shared model, and measures how well **Differential Privacy (DP-SGD)** mitigates the attack — while tracking the accuracy tradeoff.

This work sits at the intersection of **privacy-preserving machine learning**, **adversarial robustness**, and **AI safety** — exploring the gap between *theoretical* privacy guarantees and *empirical* privacy in practice.

---

## The Core Problem

In federated learning, clients train a shared model **without sharing raw data** — only model weights are exchanged. This is widely assumed to be private.

But shared model weights carry a hidden signal:

> A **Membership Inference Attack** (Shokri et al., 2017) can determine — with above-random accuracy — whether a specific data point was part of a client's training set, using only the model's outputs or gradients.

This is a serious violation of the privacy guarantee federated learning is built on. If an adversary can tell that *your* record was in the training set, the "no raw data shared" promise breaks down.

---

## What This Project Does

```
Federated Setup  →  Train global model across N simulated clients (Flower)
       ↓
Membership Inference Attack  →  Shadow model attack on shared weights
       ↓
Measure Leakage  →  Attack success rate (ASR) vs. random baseline
       ↓
Apply Defense  →  Differential Privacy via DP-SGD (Opacus)
       ↓
Measure Tradeoff  →  ASR reduction vs. model accuracy loss across ε values
```

**In short:** demonstrate the attack exists, show it works, then show how well DP stops it — and at what cost.

---

## Objectives

| # | Objective |
|---|-----------|
| 1 | Simulate a federated learning environment with multiple clients using **Flower (flwr)** |
| 2 | Train a baseline model (CNN on MNIST / CIFAR-10) using **FedAvg** |
| 3 | Implement a **shadow-model membership inference attack** on the trained global model |
| 4 | Measure **attack success rate (ASR)** vs. a random-guess baseline (50%) |
| 5 | Apply **DP-SGD** (via Opacus) as a differential privacy defense |
| 6 | Evaluate the **privacy-accuracy tradeoff** across multiple epsilon (ε) values |
| 7 | Visualise and document results as a reproducible research report |

---

## Tech Stack

| Component | Tool |
|-----------|------|
| Federated Learning | [Flower (flwr)](https://flower.dev/) |
| Deep Learning | PyTorch |
| Differential Privacy | [Opacus](https://opacus.ai/) |
| Dataset | MNIST / CIFAR-10 |
| Experiment Tracking | Jupyter Notebook |
| Visualisation | Matplotlib, Seaborn |

---

## Key Concepts

**Federated Learning (FL):** A distributed ML paradigm where clients train locally and share only model updates — raw data never leaves the client.

**Membership Inference Attack (MIA):** An adversarial technique that infers whether a specific data point was used during training, by exploiting the model's overconfidence on its training data.

**Differential Privacy (DP):** A formal mathematical guarantee that limits how much any single data point can influence a model's output, typically implemented by adding calibrated noise during training.

**Privacy-Accuracy Tradeoff:** Stronger privacy (lower ε) means more noise, which reduces model accuracy. This project measures where the tradeoff becomes acceptable.

---

## Project Structure

```
fl-mia-defense/
│
├── federated/
│   ├── server.py           # Flower server + FedAvg aggregation
│   ├── client.py           # Flower client (local training)
│   └── model.py            # CNN model definition
│
├── attacks/
│   ├── shadow_model.py     # Shadow model MIA implementation
│   └── evaluate_mia.py     # ASR measurement pipeline
│
├── defense/
│   └── dp_sgd.py           # DP-SGD training with Opacus
│
├── experiments/
│   └── results.ipynb       # Full experiment notebook with charts
│
├── report/
│   └── findings.md         # Written analysis and interpretation
│
├── requirements.txt
└── README.md
```

---

## Expected Results (Hypothesis)

- Baseline model (no DP): ASR significantly above 50% → privacy leak confirmed
- DP-SGD with low ε (strong privacy): ASR approaches 50% (random guess) → attack neutralised
- DP-SGD with high ε (weak privacy): partial mitigation, accuracy better preserved
- **Core finding:** DP-SGD reduces inference risk, but at a measurable accuracy cost — the tradeoff curve is the deliverable

---

## Research Context

This project is directly motivated by work on **inference attacks in sensor and distributed data systems** — including side-channel privacy research demonstrating that seemingly harmless shared signals can leak sensitive information about individuals (Seyedkazemi et al., *LuxTrack*, IEEE IoT Journal, 2024).

FL-MIA-Defense asks the same question at the model level: *what does "sharing only gradients" actually leak?*

It extends the author's prior work on adversarial robustness in language models ([paper](https://github.com/akanjiolayinka)) into the federated and sensor data domain — applying the same attack-evaluate-defend pipeline to a different threat surface.

---

## Status

- [ ] Federated simulation setup (Flower, 5 clients, MNIST)
- [ ] Baseline FedAvg training
- [ ] Shadow model MIA implementation
- [ ] ASR measurement pipeline
- [ ] DP-SGD integration (Opacus)
- [ ] Tradeoff experiment across ε values
- [ ] Results notebook + visualisations
- [ ] Written report

---

## Author

**Olayinka Akanji**
Computer Engineering, University of Lagos
AI Safety Researcher | AI/ML Engineer

[GitHub](https://github.com/akanjiolayinka) · [LinkedIn](https://www.linkedin.com/in/olayinka-akanji-a9262a355/)

---

## References

- Shokri, R., et al. (2017). *Membership Inference Attacks Against Machine Learning Models.* IEEE S&P.
- McMahan, H. B., et al. (2017). *Communication-Efficient Learning of Deep Networks from Decentralized Data.* AISTATS.
- Abadi, M., et al. (2016). *Deep Learning with Differential Privacy.* ACM CCS.
- Seyedkazemi, S., Gursoy, M. E., & Saygin, Y. (2024). *LuxTrack: Activity Inference Attacks via Smartphone Ambient Light Sensors and Countermeasures.* IEEE Internet of Things Journal.
- Boenisch, F., et al. (2023). *When the Curious Abandon Honesty: Federated Learning Is Not Private.* IEEE EuroS&P.
