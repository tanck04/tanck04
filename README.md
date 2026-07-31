
<div align="center">

# Tan Chuen Keat

### ML/AI & Software Engineer

I build **computer-vision systems, LLM-powered workflows, and end-to-end software products**.

Singapore · Data Science & AI @ NTU · Seeking internships in ML/AI and Software Engineering

<!-- [Portfolio](YOUR_PORTFOLIO_URL) · -->
<!-- [Résumé](YOUR_RESUME_URL) · -->
[LinkedIn](https://www.linkedin.com/in/tanchuenkeat/) ·
[Email](mailto:tanc0280@e.ntu.edu.sg)

</div>

---

## About me

- I work across **machine learning, backend engineering, mobile/web development, and data analysis**.
- I care about **reproducibility, deterministic safeguards, and honest failure analysis**, not only headline model metrics.
- I enjoy turning research ideas into usable products with clear APIs, tests, and practical user experiences!

## Featured work

### [Frozen DINOv2 for Weakly Supervised Semantic Segmentation](https://github.com/tanck04/wsss)

Investigated how far frozen foundation-model features can go when semantic-segmentation models are trained from sparse seeds and image-level tags instead of dense masks.

- Achieved **0.817 validation mIoU** using a lightweight decoder and feature-aware smoothness.
- Owned Experiments 3–5: smoothness, self-training, and SAM refinement.
- Conducted the ablation study, qualitative evaluation, failure analysis, discussion, and conclusion.
- Found that self-training and SAM refinement amplified semantic errors despite improving confidence or mask shape.

`Python` `PyTorch` `DINOv2` `Segment Anything` `Computer Vision`

---

### [Vantage — AI-Powered Photography Assistant](https://github.com/tanck04/vantage)

Built a mobile assistant that analyzes a scene, proposes personalized composition styles, and guides the user through taking a stronger photograph.

- Developed the mobile experience with **React Native, Expo, and TypeScript**.
- Built a **FastAPI** backend for image analysis and suggestion generation.
- Integrated **Gemini** for composition analysis and **Flux Kontext Pro** through Replicate for AI recomposition.
- Added fallback behavior so the core flow remains usable when external AI services fail.

`React Native` `TypeScript` `FastAPI` `Gemini` `Replicate`

---

### [Recall — Source-Preserving Medical Cloze Engine](https://github.com/tanck04/recall)

Designed a hybrid deterministic-and-LLM pipeline that converts trusted medical notes into high-yield cloze questions without rewriting the source.

- Accepts only answers that are **exact substrings** of the original text.
- Rejects invalid model output through offset checks, occurrence checks, negation-safety gates, and source-preservation invariants.
- Supports local inference with **qwen3:8b through Ollama** and a deterministic offline mode.
- Includes tests for segmentation, validation, extraction, rendering, selection, and the end-to-end pipeline.

`Python` `Local LLMs` `Ollama` `NLP` `Testing`

---

### [OneClickOps — Incident Operations Copilot](https://github.com/tanck04/oneclickops)

Built an operations workflow that detects incident signals, gathers supporting context, and helps operators prepare escalations and execute guarded runbooks.

- Developed a **FastAPI** backend and **React** interface.
- Integrated MySQL, log-based detectors, Docker Compose, and an escalation composer.
- Designed operational actions to default to **dry-run mode** before any real write is allowed.
- Created a reproducible local demo and documented the full incident-analysis flow.

`Python` `FastAPI` `React` `MySQL` `Docker`

---

### [Universal Deception Detector](https://github.com/tanck04/udd)

Compared deep-learning and classical machine-learning approaches for classifying AI-generated versus human-written text.

- Combined **DistilBERT, SVM, logistic regression, gradient boosting, and random forest** in a Streamlit ensemble.
- Achieved **0.9924 in-domain test F1** with DistilBERT and **0.9723** with SVM.
- Evaluated domain shift and documented performance dropping to **0.68–0.83** on unseen domains rather than presenting only the strongest split.
- Built an interface that exposes per-model predictions, confidence signals, and ensemble agreement.

`Python` `Transformers` `scikit-learn` `Streamlit` `Model Evaluation`

## Technical toolkit

| Area | Tools |
|---|---|
| **ML/AI** | PyTorch, Transformers, DINOv2, Segment Anything, classical ML, LLM applications |
| **Software** | TypeScript, React, React Native, Expo, FastAPI, REST APIs, Docker |
| **Data** | Python, pandas, SQL, MySQL, experimentation, visualization, model evaluation |
| **Engineering** | Git, testing, reproducible environments, API design, failure analysis |

## Currently building

A web-based interactive portfolio where visitors control a robot exploring a stylized 3D research facility, with each room presenting a different project.

## Contact

I am currently exploring internship opportunities in **ML/AI Engineering** and **Software Engineering**, with additional interest in **Data Science** and **Data Analytics**.

[LinkedIn](https://www.linkedin.com/in/tanchuenkeat/) · [Email](mailto:tanc0280@e.ntu.edu.sg)
