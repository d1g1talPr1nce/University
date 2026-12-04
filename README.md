<div align="center">

```
 ┌───────────────────────────────────────────────┐
 │                                               │
 │          ⟡   U N I V E R S I T Y   ⟡          │
 │                                               │
 │     cryptology  ·  machine learning  ·  sec   │
 │                                               │
 └───────────────────────────────────────────────┘
```

*"Every system has a structure. Every structure has a weakness."*

<br>

![Language](https://img.shields.io/badge/language-Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Subjects](https://img.shields.io/badge/subjects-3-0d1117?style=for-the-badge)
![Status](https://img.shields.io/badge/status-ongoing-6e40c9?style=for-the-badge)

</div>

---

## ◈ Overview

Coursework, assignments and presentations from my university studies.
Three disciplines, one common thread: **understanding systems deeply enough
to build them, break them, and defend them.**

> Theory without implementation is speculation.
> Implementation without theory is guesswork.

---

## ◈ Subjects

| Symbol | Subject | Directory | Focus |
|:---:|---|---|---|
| ⚿ | **Cryptology** | [`Kryptologie/`](./Kryptologie) | Classical and modern ciphers, their construction and analysis |
| ◬ | **Machine Learning** | [`StrojoveUceni/`](./StrojoveUceni) | Learning from data: models, training, evaluation |
| ☣ | **Computer Security & Malware** | [`ViryBezpecnost/`](./ViryBezpecnost) | Reconnaissance, threat analysis, malicious behavior |

---

## ◈ Map of Disciplines

```mermaid
graph TD
    U[("⟡ University")] --> C["⚿ Cryptology"]
    U --> M["◬ Machine Learning"]
    U --> S["☣ Security & Malware"]

    C --> C1["Ciphers"]
    C --> C2["Cryptography & Chaos"]

    M --> M1["Assignments"]

    S --> S1["Information Gathering"]

    C -. "protects" .-> S
    M -. "detects" .-> S
```

---

## ◈ Featured

### ⚿ Cryptography & Chaos

A presentation exploring the intersection of cryptography and chaos theory:
how deterministic systems that are extremely sensitive to initial conditions
can be used as a source of apparent randomness.

📄 [`kryptoprezentace.pdf`](./kryptoprezentace.pdf)

---

## ◈ Repository Layout

```
University/
│
├── Kryptologie/         ⚿  cryptology
├── StrojoveUceni/       ◬  machine learning
├── ViryBezpecnost/      ☣  computer security & malware
│
├── kryptoprezentace.pdf    presentation: cryptography & chaos
├── .gitignore
└── README.md
```

---

## ◈ Running the Code

```bash
# clone
git clone https://github.com/d1g1talPr1nce/University.git
cd University

# isolated environment
python -m venv .venv
source .venv/bin/activate

# dependencies
pip install -r requirements.txt   # TODO: add requirements.txt

# run a script
python Kryptologie/<script>.py
```

---

## ◈ Academic Integrity

```
 ◆  This repository documents my own learning.
 ◆  If you are a student working on the same assignments,
    use it to understand the ideas, not to copy the solutions.
 ◆  Security-related material is for education only,
    intended for authorized and isolated environments.
```

---

<div align="center">

```
·  ·  ·   ⟡   ·  ·  ·
```

<sub>Crafted by <b>d1g1talPr1nce</b> &nbsp;·&nbsp; University &nbsp;·&nbsp; 2026</sub>

<sub><i>To secure a system, you must first understand how it fails.</i></sub>

</div>
