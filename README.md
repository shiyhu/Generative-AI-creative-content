### SRH University | M.Sc. Applied Data Science & Artificial Intelligence
Lecturer: **Shiyun Hu** · shiyun.hu.extern@srh-hochschule.de

# Generative AI for Creative Content · WS 2026/27

![Python](https://img.shields.io/badge/python-3.10+-blue.svg)
![PyTorch](https://img.shields.io/badge/pytorch-2.2+-orange.svg)
![Transformers](https://img.shields.io/badge/%F0%9F%A4%97%20transformers-4.40+-yellow.svg)
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/shiyhu/Generative-AI-and-creative-content-)

---

## Overview

This repository holds the code for the labs of **Generative AI for Creative Content**. It builds on *Analytics 2: Text Mining and NLP*: the same tools (Google Colab, Hugging Face `transformers`, LangGraph), now applied to generative models and to the semester project, a **multi-agent simulation of the online travel market**.

Each session folder contains the lab notebooks for that session. Cells marked `TODO` or ✏️ are yours to fill in; cells with a `check(...)` tell you whether your answer is right. Solutions are published in `Solutions/` after each session.

---

## Sessions and labs

| Session | Date | Lab | Notebook | Colab |
|---|---|---|---|---|
| 1 | 10.12.2026 | Lab 1a · Compare model families for a creative problem | [`Session1/Lab1a_model_families.ipynb`](Session1/Lab1a_model_families.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/shiyhu/Generative-AI-and-creative-content-/blob/main/Session1/Lab1a_model_families.ipynb) |
| 2 | 18.12.2026 | Coding lab · Open the box: attention, sampling and the KV cache in GPT-2 | [`Session2/CodingLab_Open_the_box.ipynb`](Session2/CodingLab_Open_the_box.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/shiyhu/Generative-AI-and-creative-content-/blob/main/Session2/CodingLab_Open_the_box.ipynb) |
| 2 | 18.12.2026 | Lab 2 · Prompting a traveller group (your first agent) | [`Session2/Lab2_traveller_agent.ipynb`](Session2/Lab2_traveller_agent.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/shiyhu/Generative-AI-and-creative-content-/blob/main/Session2/Lab2_traveller_agent.ipynb) |
| 2 | 18.12.2026 | Lab 1b · Brainstorm a market for a multi-agent simulation | [`Session2/Lab1b_market_brainstorm.ipynb`](Session2/Lab1b_market_brainstorm.ipynb) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/shiyhu/Generative-AI-and-creative-content-/blob/main/Session2/Lab1b_market_brainstorm.ipynb) |
| 3 | 14.01.2027 | Diffusion models and images · campaign lab | follows | |

---

## How to use

### Option 1: Google Colab (recommended)
1. Click the **Open in Colab** badge of the lab.
2. *File → Save a copy in Drive*, so your changes are kept.
3. If the notebook says so, switch on a GPU: *Runtime → Change runtime type → T4 GPU*.
4. Run the cells from top to bottom.

### Option 2: Run locally
```bash
git clone https://github.com/shiyhu/Generative-AI-and-creative-content-.git
cd Generative-AI-and-creative-content-
pip install -r requirements.txt
jupyter notebook
```

---

## Models and API keys

| Lab | Model | Key needed? |
|---|---|---|
| Coding lab | GPT-2 small (open weights, Hugging Face) | No |
| Lab 2 | API model, key provided by the lecturer **in class** | Paste the class key into the setup cell |
| Lab 2 without key | `Qwen/Qwen2.5-1.5B-Instruct` (open weights, Hugging Face, Colab GPU) | No: set `USE_OPEN_MODEL = True` |
| Lab 1a, Lab 1b | none (worksheets) | No |

⚠️ **Never commit an API key.** Before you push a notebook to your team repository, put the placeholder `"PASTE-YOUR-API-KEY-HERE"` back into the setup cell. Keys found in repositories are switched off.

---

## Semester project (in short)

- Teams of **at most 3** students build a **multi-agent simulation of the online travel market** (Booking.com, Expedia, Airbnb, booking direct): customer-group agents, interacting under rules you define.
- Paid API usage for the project: at most **US$10 per team** (free and local models do not count).
- **Forecast freeze:** Wed 10.02.2027 · **Submission:** Sun 14.02.2027, 23:59 · **Presentations (exam):** Fri 19.02.2027.
- No code sharing between teams. The project brief and the code scaffold will be published in `Project/`.

---

## Repository structure

```
Session1/     Lab 1a worksheet
Session2/     coding lab (GPT-2), Lab 2 (traveller agent), Lab 1b (market brainstorm)
Solutions/    solution notebooks, published after each session
Project/      project brief and scaffold (follows)
requirements.txt
```

---

## Questions
Email shiyun.hu.extern@srh-hochschule.de. There are no fixed office hours.
