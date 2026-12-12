# Sawt-DZ Med
**Offline Edge-AI Medical Reception Assistant for Low-Resource Dialects**

[![Stage](https://img.shields.io/badge/TRL-6%20(Working%20MVP)-success)]()
[![Inference](https://img.shields.io/badge/Inference-100%25%20Offline%20Edge--AI-blue)]()
[![Engine](https://img.shields.io/badge/Engine-whisper.cpp%20(Q5__1)-orange)]()
[![Live Demo](https://img.shields.io/badge/HuggingFace-Live%20ASR%20Demo-yellow)](https://huggingface.co/spaces/Termuxphone/Sawt-DZ-Live)

## Overview
**Sawt-DZ Med** is an offline-first Android reception assistant built for private medical clinics and outpatient centers. Powered by quantized `whisper.cpp` models fine-tuned on multi-wilaya Algerian Darja, it runs locally on budget Android smartphones to automate patient call and message triage, classify 33 medical symptom categories, and log appointments into local SQLite/Excel databases with zero internet or cloud API cost.




![Sawt-DZ Med Android Demo](assets/app_demo.jpg)

## Technical Benchmarks
| Feature | Specification |
| :--- | :--- |
| **Acoustic Engine** | Fine-tuned Whisper-small quantized to `GGML Q5_1` (`whisper.cpp`) |
| **Target Hardware** | Standard consumer Android devices (4GB RAM / Helio G85) |
| **Medical Triage** | Automated symptom classification across **33 clinical categories** |
| **Data Sovereignty** | Local SQLite & Excel export; zero patient audio leaves the device |

## Live Links
* **Interactive ASR Demo:** [Sawt-DZ Live on Hugging Face](https://huggingface.co/spaces/Termuxphone/Sawt-DZ-Live)
* **Speech Corpus:** [sawt-dz-combined Dataset](https://huggingface.co/datasets/Termuxphone/sawt-dz-combined)
