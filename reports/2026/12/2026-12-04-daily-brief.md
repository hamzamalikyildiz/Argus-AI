# 🤖 Yapay Zeka Günlük İstihbarat Bülteni — 2026-12-04

> 📅 **Tarih:** 2026-12-04 | 🌐 **Dil:** Türkçe | ⚡ **Durum:** Otomatik Raporlandı

## ⚡ Yönetici Özeti (TL;DR)
- **Welcome Qwen 4: Cutting-edge intelligence on-device**: Welcome Qwen 4: Cutting-edge intelligence on-device: Gelişme detayları inceleniyor.
- **Molmo 3: Bringing 3D understanding and grounding to an open vision-language model**: Molmo 3: Bringing 3D understanding and grounding to an open vision-language model: Gelişme detayları inceleniyor.
- **Ai2 Releases MolmoWeb 2: Open Visual Web Agents Trained With Reinforcement Learning RL**: Ai2 Releases MolmoWeb 2: Open Visual Web Agents Trained With Reinforcement Learning RL: Gelişme detayları inceleniyor.

---

## 🔬 Araştırma ve Çığır Açan Gelişmeler (Research & Breakthroughs)
### [[ArXiv] MedLean: A Modest Step Toward Reviving Formal Medical Verification as a Safety World Model in the Era of MLLMs](http://arxiv.org/abs/2612.06157v1)
**Öne Çıkanlar:**
  - [ArXiv] MedLean: A Modest Step Toward Reviving Formal Medical Verification as a Safety World Model in the Era of MLLMs: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Formal medical verification encodes clinical guidelines into mathematical logic to audit care plans, yet traditional tools stalled under heavy coding burdens, manual record extraction, and opaque outputs. Conversely, multimodal and large language models (MLLMs and LLMs) excel at clinical text processing but still release contraindicated therapies under missing tests and omit mandatory clinical duties. We investigate whether formal medical verification can be revived alongside MLLMs as their interactive safety world model. Focusing on oncology, we introduce MedLean, a two-stage Lean 4 framework comprising an offline compiler and Z3 full-space auditor (MedLean-Compiler) over four NCCN and CSCO guidelines (1,861 executable rules) and an online verification kernel proved across 23 machine-checked theorems (MedLean-Verifier). Static auditing uncovers 362 binary negative-default leaks alongside genuine published-guideline contradictions. Across 428 multi-cancer cases with DeepSeek-V4.1-Flash and GPT-6.2-Astra, MedLean drives high-risk releases to 0% and lifts whole-plan certification to 98.4% and 100%. Binary rule engines actively degrade mandatory-duty completion below unverified LLMs, and safety-first models achieve full base certification partly through conservative omission unless paired with consultation-target accountability.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.06157v1](http://arxiv.org/abs/2612.06157v1)

---

### [[ArXiv] Multi-Hop Attention Graph Sampling for Masked Diffusion LLMs](http://arxiv.org/abs/2612.06029v1)
**Öne Çıkanlar:**
  - [ArXiv] Multi-Hop Attention Graph Sampling for Masked Diffusion LLMs: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Masked Diffusion LLMs can accelerate language generation through parallel decoding, but unmasking incompatible token combinations can degrade quality. Recent attention-based dependency-aware samplers construct a graph where the masked positions are nodes and the edges correspond to direct attention map weights. Though achieving impressive acceleration, these consider only direct or single-hop relations in the graph, disregarding multi-hop connectivity. We introduce GRID -- Graph Resistance Independent Decoding -- a training-free sampler that replaces the direct-edge coupling score with effective resistance, a parameter-free connectivity measure that aggregates both direct and indirect routes between masked positions. To analyze how samplers perform on complex multi-hop graph structures, we introduce Dep-Bench, a controlled benchmark with five datasets spanning four graph structures and known dependencies at varying depths. On Dep-Bench, GRID's advantage over direct-edge methods grows consistently with depth. On ParallelBench, a public benchmark focused on parallel decoding, GRID achieves up to 2x decoding-step speedup over the fastest competing sampler, for a given quality threshold of 95% of the category-level top-1 score. Finally, across 16 leading model and LLM reasoning benchmark combinations, GRID achieves 3-10x speedup over top-1 decoding and 7-11% improvement over the fastest competing sampler, at comparable accuracy. The combined results validate that multi-hop connec

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.06029v1](http://arxiv.org/abs/2612.06029v1)

---

### [[ArXiv] Signals, Not Verdicts: Stateful Runtime Protection for Tool-Using Agents](http://arxiv.org/abs/2612.06137v1)
**Öne Çıkanlar:**
  - [ArXiv] Signals, Not Verdicts: Stateful Runtime Protection for Tool-Using Agents: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Tool-using agents run multi-step workflows under varying risk tolerances, yet existing monitors couple context handling with verdict generation: growing or truncated transcripts drop early constraints and raise false alarms, while slow autoregressive decoding hardcodes one blocking policy. We present PrismGuard, a runtime protection framework built around structured risk signals rather than monolithic verdicts. A State Tracker incrementally summarizes confirmed history into two isolated, verdict-free fields: Task Intent (user goals and restrictions) and Execution Environment (action progress and source-tagged observations), keeping pending tool arguments literal. A question-conditioned Signal Guard reads this state, the pending call, and typed safety questions in one forward pass, scoring all legal answer options in parallel with zero decoded tokens. Deterministic rules combine these signals, letting operators tune blocking strictness or append questions for unseen domains without retraining. Across four offline action-safety benchmarks, PrismGuard reaches up to 91.02% F1 and outperforms baselines by up to 10.60 F1 points on multi-step STAC attacks, while generative state compression cuts false-positive rates (FPR) on every benchmark by up to 22.95 percentage points over fixed truncation. On unseen contextual privacy risks (PrivacyLens), appending three questions to the frozen TS-Bench Guard yields 75.13% F1 at 10.73% FPR, outperforming prompt-adapted baselines by 3.89 to 49.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.06137v1](http://arxiv.org/abs/2612.06137v1)


---

## 🛠️ Araçlar, Modeller ve Açık Kaynak (Tooling, Frameworks & Releases)
### [Welcome Qwen 4: Cutting-edge intelligence on-device](https://huggingface.co/blog/qwen4)
**Öne Çıkanlar:**
  - Welcome Qwen 4: Cutting-edge intelligence on-device: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Welcome Qwen 4: Cutting-edge intelligence on-device

**Sektörel Etki & Anlamı:**
LLM Release alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://huggingface.co/blog/qwen4](https://huggingface.co/blog/qwen4)

---

### [Molmo 3: Bringing 3D understanding and grounding to an open vision-language model](https://huggingface.co/blog/allenai/molmo3)
**Öne Çıkanlar:**
  - Molmo 3: Bringing 3D understanding and grounding to an open vision-language model: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Molmo 3: Bringing 3D understanding and grounding to an open vision-language model

**Sektörel Etki & Anlamı:**
LLM Release alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://huggingface.co/blog/allenai/molmo3](https://huggingface.co/blog/allenai/molmo3)

---

### [Ai2 Releases MolmoWeb 2: Open Visual Web Agents Trained With Reinforcement Learning RL](https://www.marktechpost.com/2026/12/02/ai2-molmoweb-2-open-visual-web-agent/)
**Öne Çıkanlar:**
  - Ai2 Releases MolmoWeb 2: Open Visual Web Agents Trained With Reinforcement Learning RL: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Ai2 released MolmoWeb 2, an open visual web agent family in 4B, 9B and 27B sizes built on Qwen3.5. The 27B model scores 94.2% on WebVoyager and 75.3% on Online-Mind2Web in Ai2's tests. The post Ai2 Releases MolmoWeb 2: Open Visual Web Agents Trained With Reinforcement Learning RL appeared first on MarkTechPost .

**Sektörel Etki & Anlamı:**
LLM Release alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://www.marktechpost.com/2026/12/02/ai2-molmoweb-2-open-visual-web-agent/](https://www.marktechpost.com/2026/12/02/ai2-molmoweb-2-open-visual-web-agent/)

---

### [NVIDIA Releases CodonFM 5B, an Open Codon-Level RNA Foundation Model](https://www.marktechpost.com/2026/12/03/nvidia-codonfm-5b-rna-foundation-model/)
**Öne Çıkanlar:**
  - NVIDIA Releases CodonFM 5B, an Open Codon-Level RNA Foundation Model: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
NVIDIA released CodonFM 5B and 5B-CDWT, two open 4.85B-parameter codon-level RNA models for mRNA design and variant scoring. The post NVIDIA Releases CodonFM 5B, an Open Codon-Level RNA Foundation Model appeared first on MarkTechPost .

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://www.marktechpost.com/2026/12/03/nvidia-codonfm-5b-rna-foundation-model/](https://www.marktechpost.com/2026/12/03/nvidia-codonfm-5b-rna-foundation-model/)

---

### [NVIDIA Open-Sources Kumo Engine to Train GNNs on Relational Databases](https://www.marktechpost.com/2026/12/03/nvidia-kumo-engine-open-source-relational-graph-learning/)
**Öne Çıkanlar:**
  - NVIDIA Open-Sources Kumo Engine to Train GNNs on Relational Databases: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
NVIDIA Kumo Engine is an Apache 2.0 Python and Rust engine that turns relational tables into an on-disk graph, samples time-correct neighborhoods from NVMe, and trains GNNs on billion-row enterprise data. The post NVIDIA Open-Sources Kumo Engine to Train GNNs on Relational Databases appeared first on MarkTechPost .

**Sektörel Etki & Anlamı:**
Tooling alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://www.marktechpost.com/2026/12/03/nvidia-kumo-engine-open-source-relational-graph-learning/](https://www.marktechpost.com/2026/12/03/nvidia-kumo-engine-open-source-relational-graph-learning/)


---

## 📚 Kaynak Rehberi ve Orijinal Bağlantılar
| # | Başlık | Kaynak | Doğrudan Link |
|---|---|---|---|
| 1 | Welcome Qwen 4: Cutting-edge intelligence on-device | `huggingface.co` | [İncele](https://huggingface.co/blog/qwen4) |
| 2 | Molmo 3: Bringing 3D understanding and grounding to an open vision-language model | `huggingface.co` | [İncele](https://huggingface.co/blog/allenai/molmo3) |
| 3 | Ai2 Releases MolmoWeb 2: Open Visual Web Agents Trained With Reinforcement Learning RL | `www.marktechpost.com` | [İncele](https://www.marktechpost.com/2026/12/02/ai2-molmoweb-2-open-visual-web-agent/) |
| 4 | [ArXiv] MedLean: A Modest Step Toward Reviving Formal Medical Verification as a Safety World Model in the Era of MLLMs | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.06157v1) |
| 5 | [ArXiv] Multi-Hop Attention Graph Sampling for Masked Diffusion LLMs | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.06029v1) |
| 6 | NVIDIA Releases CodonFM 5B, an Open Codon-Level RNA Foundation Model | `www.marktechpost.com` | [İncele](https://www.marktechpost.com/2026/12/03/nvidia-codonfm-5b-rna-foundation-model/) |
| 7 | NVIDIA Open-Sources Kumo Engine to Train GNNs on Relational Databases | `www.marktechpost.com` | [İncele](https://www.marktechpost.com/2026/12/03/nvidia-kumo-engine-open-source-relational-graph-learning/) |
| 8 | [ArXiv] Signals, Not Verdicts: Stateful Runtime Protection for Tool-Using Agents | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.06137v1) |

---
*Bu rapor LangGraph ve AI Multi-Agent StateGraph mimarisi ile her sabah otomatik olarak üretilmektedir.*
