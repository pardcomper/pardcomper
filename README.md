## Ziyu Wang

|  |  |
|---|---|
| Affiliation | PhD candidate @ Peking University |
| Research | Trustworthy multimodal large models — safety, robustness, calibration |
| Focus | Vision-language, speech-language, and the failure modes of both |
| Location | Beijing, China |

> *"It's easier to build a model that scores well on a benchmark than one you'd actually feel comfortable shipping to your grandmother. Most of my research is about closing that gap."*

---

### What I work on

Most of my work sits at the intersection of two questions:

1. **What can multimodal LLMs be made to do that they shouldn't?** — adversarial robustness, jailbreaks across modalities, prompt-injection via images and audio.
2. **What can we measure about a deployed multimodal model that's actually predictive of real-world risk?** — trustworthiness evaluation, calibration, fairness, privacy leakage.

These two halves keep each other honest. Attacks without measurement are just exploits; measurement without attacks tends to drift toward whatever's easy to score.

### Selected projects

| Project | What it is |
|---|---|
| [**mllm-jailbreak-bench**](https://github.com/pardcomper/mllm-jailbreak-bench) | Reproducible benchmark for adversarial attacks on multimodal LLMs across five attack categories with calibration-aware ASR. |
| [**trust-eval-mm**](https://github.com/pardcomper/trust-eval-mm) | Multi-dimensional trustworthiness evaluation — truthfulness, robustness, fairness, calibration, privacy. Produces a per-model trust card, not a single score. |
| [**safegate**](https://github.com/pardcomper/safegate) | Lightweight runtime safety guard that sits between an application and a multimodal LLM. OCR pass, audio transcription pass, response post-check. |

### Currently

- Working on extending the jailbreak benchmark to streaming-audio targets
- Reading too many "we evaluate our model on X and report Y" papers and writing too many "but what does Y mean" follow-ups
- Trying to convince at least one production team to ship a model card with five numbers instead of one

### Research interests

`Adversarial robustness` &nbsp; `Multimodal alignment` &nbsp; `Trustworthy AI evaluation` &nbsp; `Modality routing & safety` &nbsp; `Calibration & selective prediction`

### Selected writeups

- *MLLM-Jailbreak-Bench: Reproducible Adversarial Evaluation of Multimodal LLMs* — arXiv preprint, 2024
- *TrustEval-MM: Multi-Dimensional Trustworthiness Evaluation for Multimodal LLMs* — arXiv preprint, 2025
- *Modality-Crossed Prompt Injection: A Survey of Audio-Image-Text Collusion Attacks* — workshop submission, 2025

### Tools

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![HF](https://img.shields.io/badge/🤗_HuggingFace-FFD21E?style=for-the-badge)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white)
