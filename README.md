# Kim Cheolhui

**AI Engineer · LLM Systems · Computer Vision**

### [Portfolio Website](https://kimcheolhui.vercel.app)

I build LLM services and ML projects around one question:

> Can this result be trusted, reproduced, and explained?

Software Convergence student at Hankyong National University and undergraduate
researcher at XG Lab. In LLM services I design which decisions belong to the model
and which belong to code; in ML research I run controlled, reproducible experiments.

---

## Focus

| LLM Systems | Data | Modeling | Evaluation |
|---|---|---|---|
| Agent harness | Leakage | PyTorch | Preregistered criteria |
| Context engineering / MCP | Duplication | CMT / ConvNeXt | Holdout design |
| Structured outputs | Label quality | YOLOv8 segmentation | Macro F1 / Balanced Accuracy |
| Response guards, call and cost limits | Class imbalance | FashionSigLIP retrieval | Run variance |

```text
Define -> Collect -> Audit -> Model -> Evaluate -> Validate -> Redesign
```

---

## LLM Projects

I set the direction and design criteria and reviewed the results; the code was
written together with AI coding agents.

### [AX coaching platform](https://kimcheolhui.vercel.app/projects/ax-platform-5)

**Question-driven planning assistant, built with a design-major teammate for a class** · private repo · [demo](https://ax-platform-5.vercel.app) (mock AI responses)

| Topic | Summary |
|---|---|
| Problem | People who cannot write a good prompt stall at an empty input box |
| Harness | Code picks the next question, decides when to stop, and validates; the model reads and writes |
| Real API runs | 20 / 20 runs passed the result schema (5 tasks x 2 scenarios x Claude and GPT, once each) |
| Feedback | Class usability feedback led to a new task flow, plain-language help, and image generation |
| Boundary | Schema pass is not a quality score; no retest after the changes |

---

### [token-context-optimizer](https://github.com/kimcheolhui9846/token-context-optimizer)

**MCP tools that keep the original context outside the prompt and retrieve it with sources** · ongoing

| Topic | Summary |
|---|---|
| Problem | Compacting a long agent conversation can also remove the evidence for an answer |
| Method | Preregistered comparison of full context, compaction, and source excerpts |
| GPT-4o | Late recall `13.9% -> 81.9%` when excerpts were added to compaction |
| Haiku 4.5 | No clear difference; the hypothesis was not supported |
| Boundary | Fixed condition order; both models stayed below full context (`93.1%`) |

---

### [SENTINEL119](https://github.com/kimcheolhui9846/SENTINEL119)

**Hackathon team prototype that assists 119 emergency dispatchers**

| Topic | Summary |
|---|---|
| My part | Response guard, first operator console, automated drills |
| Guard | Rejects late or malformed model replies before a decision is committed |
| Check | Unit tests cover all 24 urgency evidence / choice combinations |
| Boundary | Simulation only; the effect on real misjudgments was not measured |

---

**Also:** [study-page](https://github.com/kimcheolhui9846/study-page) (adaptive learning app with code-enforced LLM cost limits) ·
[eco-si-news-analyze](https://github.com/kimcheolhui9846/eco-si-news-analyze) (research reports limited to collected sources)

---

## Vision Projects

### [fruit-freshness-classification](https://github.com/kimcheolhui9846/fruit-freshness-classification)

**Reproducible PyTorch image-classification research pipeline**

| Topic | Summary |
|---|---|
| Problem | 14-class fresh / rotten fruit classification |
| Model | CMT, Stratified 3-Fold, Mixup, EMA, TTA, ensemble |
| Metrics | Top-1, Macro F1, Balanced Accuracy, per-class errors |
| Engineering | Modular `src/`, TOML configs, CLI train/eval, unittest, GitHub Actions |
| Key audit | `1,618 / 5,372` holdout rows duplicated a training row |
| Boundary | Internal holdout only; not an external benchmark or production claim |

**What matters here:** The project recorded a high internal holdout result, then audited the dataset and
documented why the number should be read carefully. It also measured run-to-run
variance and treated small metric gains against a noise floor instead of reading
single-run improvements at face value.

---

### [fashion-recommendation](https://github.com/kimcheolhui9846/fashion-recommendation)

**Fashion recommendation pipeline redesigned after data-quality analysis**

| Topic | Summary |
|---|---|
| Data | 23,203 crawled fashion images |
| First path | CMT / ConvNeXt classification experiments |
| Audit | pHash leakage check, duplicate-label visual diagnosis |
| Redesign | Classification abandoned; detection + embedding retrieval adopted |
| Pipeline | YOLOv8s-seg -> mask crop -> FashionSigLIP -> cosine retrieval |
| Evidence | Tier 1 detection accuracy `46.1% -> 98.6%` on holdout folder labels |
| Boundary | Manual mAP set is partly independent; recommendation scores are rank-based |

**What matters here:** The project did not force a classification solution after the data showed weak
category boundaries. It reframed the task into coarse garment detection plus
multimodal image-text retrieval, then evaluated post-processing and Korean query
handling separately.

---

## How I Work

`Question the metric` · `Audit the data` · `Control the experiment` ·
`Measure variance` · `Document limitations` · `Make it reproducible`

---

## Tech Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

**LLM / Web**

![MCP](https://img.shields.io/badge/MCP-4B5563?style=flat-square)
![Structured Outputs](https://img.shields.io/badge/Structured%20Outputs-4B5563?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

**AI / ML**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![torchvision](https://img.shields.io/badge/torchvision-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![scikit--learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square)
![YOLOv8](https://img.shields.io/badge/YOLOv8-111111?style=flat-square)
![FashionSigLIP](https://img.shields.io/badge/FashionSigLIP-4B5563?style=flat-square)
![timm](https://img.shields.io/badge/timm-4B5563?style=flat-square)

**Data / Research**

![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![pHash](https://img.shields.io/badge/pHash-leakage%20audit-4B5563?style=flat-square)

**Engineering**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![unittest](https://img.shields.io/badge/unittest-3776AB?style=flat-square)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

---

## Current Direction

Building LLM agents whose limits are set and checked by code, and measuring them
the way I measure vision models: fixed criteria, controlled comparisons, and
documented limitations.
