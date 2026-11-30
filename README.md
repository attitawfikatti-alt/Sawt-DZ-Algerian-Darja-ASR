---
license: other
language:
- ar
- fr
task_categories:
- automatic-speech-recognition
- audio-classification
tags:
- algerian-arabic
- darja
- maghrebi-arabic
- speech-corpus
- edge-ai
- medical-asr
- ecommerce-asr
pretty_name: Sawt-DZ Enterprise Algerian Arabic Speech Corpus (Showcase)
---

# Sawt-DZ Unified Algerian Dialect Speech & NLP Corpus
**Production-Ready Darja Speech Data, Domain Lexicons & Edge ASR Benchmarks**

> **Commercial Licensing Notice:** This public repository hosts a **30-utterance multi-wilaya evaluation showcase** (`16kHz` Mono WAV) for technical benchmarking. The full production corpus (**677+ verified utterances** and expanding weekly via our automated PII-stripped reception flywheel) is maintained privately (`Termuxphone/sawt-dz-enterprise-private`) for licensed enterprise partners.

---

## Why Speech AI & Contact-Center Teams License Sawt-DZ
Building clean Maghrebi speech datasets from scratch drains engineering budgets and delays product launches. **Sawt-DZ** eliminates data-cleaning bottlenecks:

| Business Metric | Building In-House from Scratch | Licensing **Sawt-DZ Enterprise** |
| :--- | :--- | :--- |
| **Time-to-Production** | 3–6 months (recruitment, recording, QA) | **Under 15 minutes** (ready-to-train `train`/`val`/`test` splits) |
| **Engineering Overhead** | High (noise filtering, resampling, deduplication) | **Zero preprocessing** (`16kHz` Mono PCM, MD5-deduplicated) |
| **Acquisition Cost** | High operational & annotation payroll | **Predictable licensing** at a fraction of in-house cost |
| **Privacy & Compliance** | High PII exposure risk in call logs | **Automated PII scrubbing** (`[PATIENT]`, `[PHONE]`) |

---

## Enterprise Assets Included
1. **Multi-Wilaya Speech Corpus:** Covers 9 Algerian wilayas (Sidi Bel Abbès, El Bayadh, Djelfa, Skikda, Annaba, Tizi Ouzou, Béchar, Batna, Tébessa) across `dialect_speech`, `ecommerce`, `proverbs`, and `medical_service`.
2. **Darja–French Domain Lexicon (`lexicon/sawt_dz_med_lexicon.json`):** 26 clinical categories and 6 administrative intents built for hotword boosting and contextual biasing.
3. **Edge ASR Benchmarks (`benchmarks/whisper_sawt_dz_benchmark.json`):** Quantized CPU evaluation (`whisper.cpp`) demonstrating up to **98.1% character accuracy** on mobile hardware.

---

## Enterprise Licensing & Custom Data Collection
To request access to the full private corpus (`Termuxphone/sawt-dz-enterprise-private`), recurring monthly data batches, or custom regional data collection across Algeria:
* **Lead Architect:** Tawfik Atti (`Termuxphone`)
* **GitHub:** https://github.com/attitawfikatti-alt
