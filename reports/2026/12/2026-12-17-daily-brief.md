# 🤖 Yapay Zeka Günlük İstihbarat Bülteni — 2026-12-17

> 📅 **Tarih:** 2026-12-17 | 🌐 **Dil:** Türkçe | ⚡ **Durum:** Otomatik Raporlandı

## ⚡ Yönetici Özeti (TL;DR)
- **[ArXiv] Sampling a Language Model by Perturbing Its Weights**: [ArXiv] Sampling a Language Model by Perturbing Its Weights: Gelişme detayları inceleniyor.
- **[ArXiv] Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation**: [ArXiv] Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation: Gelişme detayları inceleniyor.
- **Google Releases Gemini Decision 2, a Multimodal Model Scoring 79 on AA**: Google Releases Gemini Decision 2, a Multimodal Model Scoring 79 on AA: Gelişme detayları inceleniyor.

---

## 🔬 Araştırma ve Çığır Açan Gelişmeler (Research & Breakthroughs)
### [[ArXiv] Sampling a Language Model by Perturbing Its Weights](http://arxiv.org/abs/2612.27227v1)
**Öne Çıkanlar:**
  - [ArXiv] Sampling a Language Model by Perturbing Its Weights: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Language models do not have to be sampled in token space alone. They can also be sampled in weight space. Sampling from a language model usually means drawing tokens from its output distribution while the weights stay fixed. We instead do the reverse: we perturb the weights of a model, in effect drawing an entire model from a distribution of models centered around the original, and always pick its top-1 prediction. We call this process weight-space sampling, and show that the generations using weight-space sampling perform similar to standard token-space sampling. First, we define a model's top-1 distribution, the frequency with which each token is the top-1 prediction of nearby models, and show that it closely matches the original model's token distribution at some temperature. The top-1 distribution is found by adding isotropic Gaussian perturbations to the original model weights. Second, we show that larger perturbation magnitudes are best matched by higher temperatures, making weight-perturbation magnitude a direct knob for controlling the amount of stochastic variation produced by weight-space sampling. Third, we show that this correspondence extends beyond single-token sampling. In test-time scaling experiments on code and math benchmarks, weight-space sampling reaches similar accuracy to token-space sampling, solving largely the same problems. Finally, we show that perturbing only the normalization layers, which hold less than 0.01% of the parameters in the models we s

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.27227v1](http://arxiv.org/abs/2612.27227v1)

---

### [[ArXiv] Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation](http://arxiv.org/abs/2612.27215v1)
**Öne Çıkanlar:**
  - [ArXiv] Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Autoregressive, few-step video diffusion models enable low-latency streaming by generating frames chunk by chunk, conditioned on a key-value (KV) cache of previous frames. Such causal generation, however, can suffer from visual drift and large context requirements over long time horizons. While existing methods try to mitigate error accumulation by matching the distribution of a pretrained teacher on self-rollouts, they rely on additional distillation stages and trade sample diversity for quality. To tackle these, we introduce Causal Parallel Decoding Distillation (Causal PDD), a single-stage distillation framework that achieves superior quality and diversity by matching the chunk-wise trajectory of a causal teacher and the window-wise distribution of a bidirectional teacher. To bound the attention cost over long horizons while preserving distant details, we introduce a learnable KV compressor and selector that compress older frames and retrieve relevant history. Across text-to-video, camera-controlled image-to-video with viewpoint revisits, and depth-conditioned video-to-video generation, our method achieves state-of-the-art performance and long-horizon consistency in real time. Project Page: https://research.nvidia.com/labs/genair/causal-pdd

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.27215v1](http://arxiv.org/abs/2612.27215v1)

---

### [[ArXiv] Noisy Latent Semantics Matter: Pushing the Reconstruction-Diffusability Frontier of VAEs for Multimodal Synthesis](http://arxiv.org/abs/2612.27231v1)
**Öne Çıkanlar:**
  - [ArXiv] Noisy Latent Semantics Matter: Pushing the Reconstruction-Diffusability Frontier of VAEs for Multimodal Synthesis: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
The variational autoencoder (VAE), a core component of latent diffusion models, is widely believed to suffer from a reconstruction-diffusability dilemma. Recent work has shown that aligning its clean latents with pretrained representations mitigates this tension. We further argue that improving the representations of noisy latents is the key to pushing the reconstruction-diffusability frontier. Guided by this insight, we design noisy semantic learning, which uses a semantic denoiser to align noisy latents with pretrained representations. We identify and overcome four obstacles (information hacking, high-noise bias, clean-target confusion, and channel imbalance), unlocking its potential to shift the trade-off. Moreover, we establish a principle for choosing and even combining representation targets: a target that excels at an understanding task (e.g., text, motion, faces, or hands) helps improve the corresponding diffusability. With these designs, our NoLA (Noisy Latent Alignment) VAEs substantially raise the reconstruction-diffusability upper bound for both images and videos against community-released VAEs. The approach also extends naturally to other modalities such as speech.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.27231v1](http://arxiv.org/abs/2612.27231v1)

---

### [[ArXiv] Conformal Prediction Under Calibration Data Leakage in Language Models](http://arxiv.org/abs/2612.27189v1)
**Öne Çıkanlar:**
  - [ArXiv] Conformal Prediction Under Calibration Data Leakage in Language Models: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Conformal prediction is increasingly used to quantify uncertainty in language models. Its reliability, however, can be compromised when examples used for calibration have already been encountered during fine-tuning. The extent to which such exposure affects prediction coverage remains poorly understood. We investigate this problem through controlled experiments across 48 fine-tuned checkpoints spanning eight model-benchmark settings. By varying the calibration pool while holding the trained model and test questions fixed, we isolate the effect of calibration exposure on empirical coverage. Across three MMLU splits with Qwen2.5-1.5B, two epochs of answer-letter supervision reduce coverage from 90.0% with reserved calibration examples to 59.1% with exposed examples at a nominal 90% target. Mean prediction set size decreases from 2.28 to 0.98 options, with 8.2% of prediction sets empty under exposed calibration. Even when only half of the calibration examples are exposed, coverage averages 81.1%. The magnitude of coverage degradation varies across models, supervision strategies, nonconformity scores, and random seeds. In a retrospective comparison, a cumulative score improves exposed coverage to 85.3% on the reference task while increasing mean prediction set size to 2.54. We further examine which examples lose coverage, why text-based membership scores can fail to detect these effects, and whether pre-exposure checkpoints can help estimate replacement calibration thresholds. An

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.27189v1](http://arxiv.org/abs/2612.27189v1)

---

### [[ArXiv] Object-side Representation Engineering: Social Representations and their Function in Large Language Models](http://arxiv.org/abs/2612.27167v1)
**Öne Çıkanlar:**
  - [ArXiv] Object-side Representation Engineering: Social Representations and their Function in Large Language Models: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Large language models increasingly interact with humans and other AI agents, raising concerns for multi-agent safety. Yet little is known about how they internally represent their social counterparts and how such representations shape their behavior. We study social representations: a model's internal social impressions of other entities. We introduce object-side representation engineering (ORepE), which extracts linear directions in activation space that encode how models perceive a given object. Using ORepE, we recover social representations of 170 traits such as helpfulness and competence in three open models up to 70B parameters. These representations match human impressions of specific characters and share a human-like structure led by valence and dominance. They are also entity-bound: intervening on one entity changes how the model perceives that entity while leaving co-present others largely untouched. Our key finding is that these representations causally shape behavior. Steering them changes whom a model turns to for help, biases an LLM auditor's code reviews, and can sustain or break tacit collusion in strategic games. LLMs thus maintain structured, manipulable social representations, with direct implications for multi-agent safety. We illustrate the potential of ORepE as a general new lever for AI transparency.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.27167v1](http://arxiv.org/abs/2612.27167v1)


---

## 🛠️ Araçlar, Modeller ve Açık Kaynak (Tooling, Frameworks & Releases)
### [Google Releases Gemini Decision 2, a Multimodal Model Scoring 79 on AA](https://www.marktechpost.com/2026/12/16/google-gemini-decision-2-multimodal-decision-model/)
**Öne Çıkanlar:**
  - Google Releases Gemini Decision 2, a Multimodal Model Scoring 79 on AA: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Google has released Gemini Decision 2, a multimodal decision model that returns probabilities instead of text. It scores 79 on the Artificial Analysis Decision Index and costs $0.10 per 1M input tokens, with free output. The post Google Releases Gemini Decision 2, a Multimodal Model Scoring 79 on AA appeared first on MarkTechPost .

**Sektörel Etki & Anlamı:**
LLM Release alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://www.marktechpost.com/2026/12/16/google-gemini-decision-2-multimodal-decision-model/](https://www.marktechpost.com/2026/12/16/google-gemini-decision-2-multimodal-decision-model/)

---

### [NVIDIA Releases Nemotron 3.5 Decision, an Open 8B Model for AI Agents](https://www.marktechpost.com/2026/12/16/nvidia-nemotron-3-5-decision-open-8b-model/)
**Öne Çıkanlar:**
  - NVIDIA Releases Nemotron 3.5 Decision, an Open 8B Model for AI Agents: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
NVIDIA has released Nemotron 3.5 Decision, an open 8B decision model for AI agents. It returns a probability for each option in 1 forward pass and scores 66 on the Artificial Analysis Decision Index. The post NVIDIA Releases Nemotron 3.5 Decision, an Open 8B Model for AI Agents appeared first on MarkTechPost .

**Sektörel Etki & Anlamı:**
LLM Release alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://www.marktechpost.com/2026/12/16/nvidia-nemotron-3-5-decision-open-8b-model/](https://www.marktechpost.com/2026/12/16/nvidia-nemotron-3-5-decision-open-8b-model/)

---

### [Google launches Titanium, its first dedicated frontier cyber model](https://techcrunch.com/2026/12/16/google-launches-titanium-its-first-dedicated-frontier-cyber-model/)
**Öne Çıkanlar:**
  - Google launches Titanium, its first dedicated frontier cyber model: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Google's first dedicated frontier cyber model boasts significant powers and was used to help researchers uncover zero-day vulnerabilities in critical systems, the company says.

**Sektörel Etki & Anlamı:**
LLM Release alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://techcrunch.com/2026/12/16/google-launches-titanium-its-first-dedicated-frontier-cyber-model/](https://techcrunch.com/2026/12/16/google-launches-titanium-its-first-dedicated-frontier-cyber-model/)


---

## 📚 Kaynak Rehberi ve Orijinal Bağlantılar
| # | Başlık | Kaynak | Doğrudan Link |
|---|---|---|---|
| 1 | [ArXiv] Sampling a Language Model by Perturbing Its Weights | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.27227v1) |
| 2 | [ArXiv] Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.27215v1) |
| 3 | Google Releases Gemini Decision 2, a Multimodal Model Scoring 79 on AA | `www.marktechpost.com` | [İncele](https://www.marktechpost.com/2026/12/16/google-gemini-decision-2-multimodal-decision-model/) |
| 4 | NVIDIA Releases Nemotron 3.5 Decision, an Open 8B Model for AI Agents | `www.marktechpost.com` | [İncele](https://www.marktechpost.com/2026/12/16/nvidia-nemotron-3-5-decision-open-8b-model/) |
| 5 | Google launches Titanium, its first dedicated frontier cyber model | `techcrunch.com` | [İncele](https://techcrunch.com/2026/12/16/google-launches-titanium-its-first-dedicated-frontier-cyber-model/) |
| 6 | [ArXiv] Noisy Latent Semantics Matter: Pushing the Reconstruction-Diffusability Frontier of VAEs for Multimodal Synthesis | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.27231v1) |
| 7 | [ArXiv] Conformal Prediction Under Calibration Data Leakage in Language Models | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.27189v1) |
| 8 | [ArXiv] Object-side Representation Engineering: Social Representations and their Function in Large Language Models | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.27167v1) |

---
*Bu rapor LangGraph ve AI Multi-Agent StateGraph mimarisi ile her sabah otomatik olarak üretilmektedir.*
