# ⚛️ IBM Quantum Foundations

![IBM Quantum](https://img.shields.io/badge/IBM%20Quantum-Platform-052FAD?style=for-the-badge&logo=ibm&logoColor=white)
![Qiskit](https://img.shields.io/badge/Qiskit-2.3.0-6929C4?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.10-FFD43B?style=for-the-badge&logo=python&logoColor=black)
![Hardware](https://img.shields.io/badge/Real%20Hardware-ibm__fez%20156q-DA1E28?style=for-the-badge)
![Sprint](https://img.shields.io/badge/20--Day%20Sprint-In%20Progress-24A148?style=for-the-badge)

<br>

> **Every result in this repository was obtained by running on real IBM quantum processors —
> not simulators. Real hardware. Real noise. Real quantum mechanics.**

<br>

---

## 👩‍💻 About Me

| | |
|---|---|
| **Name** | Akhila P V |
| **ID** | 24MDT1075 |
| **Degree** | MS Data Science |
| **University** | Vellore Institute of Technology, Chennai |
| **Sprint Period** | March – April 2026 |
| **Mission** | Master quantum computing on real IBM hardware and crack a quantum/DS job by April 2026 |

---

## 🎯 What This Repository Is

This is a **20-day intensive quantum computing sprint** using IBM Quantum Platform's free trial.

Every day I complete IBM Quantum courses, implement circuits in Qiskit, run them on **real IBM quantum computers**, and push results here.

No simulators. No shortcuts. Real hardware every single day.

---

## 🗓️ 20-Day Sprint Tracker

| Day | Topic | Hardware Used | Fidelity | Status |
|-----|-------|--------------|----------|--------|
| 01 | Bell State — Quantum Entanglement | ibm_fez 156q Heron r2 | 94% | ✅ Complete |
| 02 | Superposition, Bloch Sphere, GHZ State | — | — | 🔄 In Progress |
| 03 | Quantum Gates: X, H, RZ, SX, CZ | — | — | ⏳ Upcoming |
| 04 | Variational Quantum Eigensolver (VQE) | — | — | ⏳ |
| 05 | QAOA — Quantum Optimization | — | — | ⏳ |
| 06 | Quantum Error Mitigation (ZNE) | — | — | ⏳ |
| 07 | Full Review — All circuits on real hardware | — | — | ⏳ |
| 08 | Quantum Machine Learning — QSVM | — | — | ⏳ |
| 09 | Variational Quantum Classifier (VQC) | — | — | ⏳ |
| 10 | Project 1: QML Classifier (complete) | — | — | ⏳ |
| 11 | Quantum Safe Cryptography | — | — | ⏳ |
| 12 | Qiskit Finance — Portfolio Optimization | — | — | ⏳ |
| 13 | Project 2: Quantum Portfolio Optimizer | — | — | ⏳ |
| 14 | Molecular Simulation with VQE | — | — | ⏳ |
| 15 | Project 3: Drug Discovery Simulator | — | — | ⏳ |
| 16 | Resume + LinkedIn Update | — | — | ⏳ |
| 17 | Job Applications — Batch 1 | — | — | ⏳ |
| 18 | Interview Prep + LeetCode | — | — | ⏳ |
| 19 | Job Applications — Batch 2 | — | — | ⏳ |
| 20 | Final Push + LinkedIn Article | — | — | ⏳ |

---

## ⚛️ Day 1 — Bell State: Quantum Entanglement

### The Circuit
```
     ┌───┐      ░ ┌─┐   
q_0: ┤ H ├──●───░─┤M├───
     └───┘┌─┴─┐ ░ └─┘┌─┐
q_1: ─────┤ X ├─░────┤M├
          └───┘ ░    └─┘
```

| Gate | What it does |
|------|-------------|
| **H** | Hadamard — puts q0 into superposition. 50% chance of 0, 50% chance of 1 |
| **CNOT** | Entangles q0 and q1. q1 mirrors q0 perfectly |
| **M** | Measurement — collapses superposition to 0 or 1 |

### Hardware

Ran on **ibm_fez** — IBM's 156-qubit Heron r2 quantum processor.
Operating temperature: **15 millikelvin** — colder than outer space.
Location: IBM Quantum data center, US-East.

### Real Hardware Results (1000 shots)

| State | Count | Percentage | Meaning |
|-------|-------|------------|---------|
| \|00⟩ | 475 | 47.5% | ✅ Entangled |
| \|11⟩ | 465 | 46.5% | ✅ Entangled |
| \|01⟩ | 26 | 2.6% | ⚡ Quantum noise |
| \|10⟩ | 34 | 3.4% | ⚡ Quantum noise |

**94% entanglement fidelity.**

The 6% in |01⟩ and |10⟩ is quantum noise — electromagnetic interference,
thermal fluctuations, and gate imperfections on real hardware.
A simulator gives perfect 50/50. Real hardware gives truth.

### Result Histogram

![Bell State Results](results/bell_state_result.png)

---

## 📁 Repository Structure
```
IBM-QuantumFoundations/
│
├── 📓 notebooks/
│   └── Day_1_BellState.ipynb       ← Bell State on ibm_fez
│
├── 📊 results/
│   └── bell_state_result.png       ← Real hardware histogram
│
└── 📄 README.md
```

---

## 🛠️ Tech Stack
```python
qiskit                 == 2.3.0
qiskit-ibm-runtime     == latest
matplotlib             == latest
python                 == 3.10
```

---

## 🚀 How to Run Locally
```bash
# 1. Clone the repo
git clone https://github.com/Akhila707/IBM-QuantumFoundations.git
cd IBM-QuantumFoundations

# 2. Install dependencies
pip install qiskit qiskit-ibm-runtime matplotlib

# 3. Set your IBM Quantum API key
set IBM_QUANTUM_TOKEN=your_api_key_here   # Windows
export IBM_QUANTUM_TOKEN=your_api_key_here # Mac/Linux

# 4. Open notebook
jupyter notebook notebooks/Day_1_BellState.ipynb
```

---

## 💡 Key Insight from Day 1

Classical computers are **deterministic** — same input always gives same output.

Quantum computers are **probabilistic** — you run the circuit thousands of times
and build a probability distribution. This is not a limitation.
This IS the computation.

Entanglement means measuring q0 instantly determines q1 —
regardless of physical distance. Einstein called it
*"spooky action at a distance."*
Today I measured it on real hardware.

---

## 📬 Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/your-linkedin)
[![GitHub](https://img.shields.io/badge/GitHub-Akhila707-181717?style=for-the-badge&logo=github)](https://github.com/Akhila707)

---

*Updated daily. All results from real IBM quantum hardware.*
*Sprint goal: quantum computing job by April 2026.*
```

---

Paste this into your README.md, save it, then push:
```
git add README.md
git commit -m "Add professional README with Day 1 results"
git push origin main
