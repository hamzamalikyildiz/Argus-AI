# 🤖 Yapay Zeka Günlük İstihbarat Bülteni — 2026-12-24

> 📅 **Tarih:** 2026-12-24 | 🌐 **Dil:** Türkçe | ⚡ **Durum:** Otomatik Raporlandı

## ⚡ Yönetici Özeti (TL;DR)
- **Google Releases Gemini Helium: 1M Context at $1.50/$7.50**: Google Releases Gemini Helium: 1M Context at $1.50/$7.50: Gelişme detayları inceleniyor.
- **OpenAI Releases GPT-6.2 Cyber: 82.7% on ExploitBench Plus**: OpenAI Releases GPT-6.2 Cyber: 82.7% on ExploitBench Plus: Gelişme detayları inceleniyor.
- **[ArXiv] New Record Variational Energy Certificate for FeMoCo via an AI-Discovered Orbital Basis**: [ArXiv] New Record Variational Energy Certificate for FeMoCo via an AI-Discovered Orbital Basis: Gelişme detayları inceleniyor.

---

## 🔬 Araştırma ve Çığır Açan Gelişmeler (Research & Breakthroughs)
### [[ArXiv] New Record Variational Energy Certificate for FeMoCo via an AI-Discovered Orbital Basis](http://arxiv.org/abs/2612.39749v1)
**Öne Çıkanlar:**
  - [ArXiv] New Record Variational Energy Certificate for FeMoCo via an AI-Discovered Orbital Basis: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
We asked two teams of AI agents to tighten the ground-state energy bound for the 76-orbital model of nitrogenase's iron-molybdenum cofactor (FeMoCo). Although the exact energy is unknown, each trial wavefunction gives a verifiable upper bound. One team discovered response compression, a method for choosing orbitals in density matrix renormalization group (DMRG) calculations. Small-scale DMRG selects a reference determinant. Coupled-cluster amplitudes then guide orbital rotations and ordering to reduce entanglement. These orbitals set a new variational record: at half the bond dimension (D = 9,000 versus 18,000), our double-precision energy was 3.333 mHa (2.09 kcal/mol) below the previous best. For two spin configurations, the basis reached the energies of published localized orbitals at 3.0-4.5 times smaller D, or 1-4% of the operations per pass under cubic scaling. At D = 2,800, energies fell below published D = 5,000 values for all 35 starting configurations, with additional screening for two.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.39749v1](http://arxiv.org/abs/2612.39749v1)

---

### [[ArXiv] Characterizing and Optimizing LLM Serving on Chiplet GPUs](http://arxiv.org/abs/2612.39729v1)
**Öne Çıkanlar:**
  - [ArXiv] Characterizing and Optimizing LLM Serving on Chiplet GPUs: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
The transition from monolithic to chiplet-based GPUs challenges conventional LLM serving optimizations. Modern serving systems overlook physically distributed compute, memory, and I/O resources, causing performance anomalies during concurrent computation and communication. Diagnosing these anomalies is challenging because interference spans chiplet boundaries and depends on transfer direction, concurrency, synchronization, and placement. Existing solutions lack visibility into cross-chiplet interactions, overlook physical resource boundaries, or fail to isolate shared resources. In this paper, we conduct a systematic characterization of chiplet GPUs under concurrent computation and communication, identifying four architectural root causes: cross-die synchronization, shared I/O contention, physical link asymmetry, and insufficient die-level isolation. Based on these findings, we propose three design guidelines for chiplet-aware LLM serving: selecting resource-efficient transports according to physical datapaths, coordinating execution through hardware-aware queue placement and synchronization management, and respecting physical resource boundaries through topology-aware placement and die-level partitioning. We build a chiplet-aware serving system atop vLLM and evaluate disaggregated prefill-decode serving across four LLMs ranging from 30B to 671B parameters on an eight-GPU MI300X server. Our prototype achieves up to 5.08x the throughput and 16.3x lower tail latency of colocate

**Sektörel Etki & Anlamı:**
Tooling alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.39729v1](http://arxiv.org/abs/2612.39729v1)

---

### [[ArXiv] Marlin: Recurrent KV Memory for Looped Language Models](http://arxiv.org/abs/2612.39723v1)
**Öne Çıkanlar:**
  - [ArXiv] Marlin: Recurrent KV Memory for Looped Language Models: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Pretrained looped language models reuse shared Transformer blocks per token, but achieve 0.0% accuracy on unseen zero-leakage two-hop queries without chain-of-thought (CoT). This failure stems from two bottlenecks. Hidden states exiting a loop lie off the input embedding manifold, and in-place updates lack key-value (KV) memory slots separating intermediate state from the prompt. We introduce Marlin, a parameter-free recurrent KV memory mechanism for looped decoding. Phase 1 projects hidden states onto the input embedding manifold via differentiable soft decoding. Phase 2 writes them into virtual prefix KV slots after the start token so subsequent loops resolve the second hop without CoT. Ablations confirm both components are necessary for post-hoc adaptation. Raw hidden states in identical prefix slots yield zero accuracy, and retrofitting in-place DiscoLoop during brief fine-tuning reaches only 1.7 to 3.7%. Across four open-weight looped models, brief Marlin fine-tuning raises unseen accuracy to 95.5 to 99.6% with 96 to 100% causal swap flips, and single-slot Marlin reaches 85.2% on Ouro without bridge supervision. Overwriting one fixed register on Markovian chains maintains 100% zero-shot accuracy up to 100 hops after short-chain training. On unseen Wikipedia relations, Marlin raises conditioned composability to 83.0%, increases $e_1$-masked real-entity swap sensitivity, and lowers WikiText-2 perplexity. On short prompts on an H100 GPU, four-slot decoding runs 6.3 to 7.0x 

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.39723v1](http://arxiv.org/abs/2612.39723v1)

---

### [[ArXiv] MimicNow: Full-Coverage, Large-Scale Motion Tracking in Minutes via World-Model Curricula](http://arxiv.org/abs/2612.39768v1)
**Öne Çıkanlar:**
  - [ArXiv] MimicNow: Full-Coverage, Large-Scale Motion Tracking in Minutes via World-Model Curricula: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
We present MimicNow, a humanoid motion-tracking framework that trains in 15 minutes on one consumer GPU and tracks all 129,514 BONES-SEED clips in simulation with zero failures. While recent trackers cover most motions, full coverage remains costly: SuperMimic requires 19.6 GPU-hours for zero failures, whereas existing methods trained for 15 minutes still fail on 18 to 496 clips on average. Closing these remaining failures within minutes is difficult because failed clips vary across random seeds, making repeated full-library physics evaluation too slow, and because learned world models degrade near self-contact, compromising gradient-based policy updates. MimicNow addresses both bottlenecks with the same world model. A world-model-guided curriculum screens the full library more than 10x faster than physics simulation and pairs Thompson sampling with carried-state resets and exact reflection equivariance to target recurring failures. A reliable-region barrier built from robot collision geometry penalizes close approaches before contact, keeping imagined updates where the model is accurate. Across ten 15-minute runs on one RTX 5090, MimicNow achieves 0/129,514 simulated failures (78.4x fewer GPU-hours than SuperMimic) and transfers zero-shot to a physical Unitree G1 across several motions.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.39768v1](http://arxiv.org/abs/2612.39768v1)

---

### [[ArXiv] Belief in Hand: Purely Tactile Object Reorientation from Unknown Initial Poses](http://arxiv.org/abs/2612.39744v1)
**Öne Çıkanlar:**
  - [ArXiv] Belief in Hand: Purely Tactile Object Reorientation from Unknown Initial Poses: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
We study purely tactile, goal-conditioned in-hand reorientation: a multi-fingered robotic hand manipulates an object to a desired goal pose using only joint position and torque measurements, without vision. Unlike prior work, we give the agent no information about the initial object pose, so it must identify the pose through manipulation before it can reorient the object, all without dropping it. Our agent combines a learned particle-filter state estimator with a reinforcement learning policy conditioned on the full particle belief, both trained jointly from shared experience in simulation. Training is made efficient by a scalable off-policy actor-critic variant that exploits privileged information without imitation, and by a flow-matching particle filter trained from single-step objectives. Information-seeking behaviour emerges from the task reward alone, where the policy seeks disambiguating contacts while the belief is uncertain. The agent reaches a success rate of 92% in simulation and transfers zero-shot to a torque-controlled humanoid hand, reorienting challenging objects with success rates of 76% to 95%.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.39744v1](http://arxiv.org/abs/2612.39744v1)

---

### [[ArXiv] DESA: Delivered-Energy Spectral Allocation for Merging Reinforced Experts](http://arxiv.org/abs/2612.39741v1)
**Öne Çıkanlar:**
  - [ArXiv] DESA: Delivered-Energy Spectral Allocation for Merging Reinforced Experts: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Model merging provides a practical way to combine multiple experts into a single model without retraining or increasing inference cost. However, existing merging methods are largely developed for supervised fine-tuning and do not account for the distinctive structure of reinforcement learning with verifiable rewards (RLVR) updates. We show that RLVR task vectors exhibit two properties that are especially important for merging: \textit{(i)} apparent sparsity under low-precision representation, and \textit{(ii)} substantial heterogeneity in update energy across experts. These properties make sparsification-based heuristics unreliable and cause existing spectral methods to impose an uneven, supply-determined allocation of delivered energy, which strongly affects axis-wise recovery after merging. Motivated by this observation, we propose DESA (\textbf{D}elivered-\textbf{E}nergy \textbf{S}pectral \textbf{A}llocation), a spectral merging method that explicitly reallocates expert-level delivered energy while preserving a shared spectral frame. DESA introduces controlled budget equalization across experts together with retention floors that prevent under-allocation to experts whose capabilities are sensitive to reduced budget. Across both language and vision-language RLVR expert pools, DESA consistently outperforms strong baselines in average accuracy and recovery. Our results identify explicit delivered-energy allocation as a key ingredient for merging RL-trained experts. Code has b

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.39741v1](http://arxiv.org/abs/2612.39741v1)


---

## 🛠️ Araçlar, Modeller ve Açık Kaynak (Tooling, Frameworks & Releases)
### [Google Releases Gemini Helium: 1M Context at $1.50/$7.50](https://www.marktechpost.com/2026/12/23/google-gemini-helium-release/)
**Öne Çıkanlar:**
  - Google Releases Gemini Helium: 1M Context at $1.50/$7.50: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Google DeepMind released Gemini Helium, a fast 1M-context model for coding and subagents. It scores 55 on the Artificial Analysis Index and keeps Hydrogen's $1.50/$7.50 pricing, but xhigh thinking is verbose. The post Google Releases Gemini Helium: 1M Context at $1.50/$7.50 appeared first on MarkTechPost .

**Sektörel Etki & Anlamı:**
LLM Release alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://www.marktechpost.com/2026/12/23/google-gemini-helium-release/](https://www.marktechpost.com/2026/12/23/google-gemini-helium-release/)

---

### [OpenAI Releases GPT-6.2 Cyber: 82.7% on ExploitBench Plus](https://www.marktechpost.com/2026/12/23/openai-gpt-6-2-cyber-release/)
**Öne Çıkanlar:**
  - OpenAI Releases GPT-6.2 Cyber: 82.7% on ExploitBench Plus: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
OpenAI released GPT-6.2 Cyber, a security model that finds exploits, patches binaries and tests its own fixes. It scores 82.7% on ExploitBench Plus, costs $40/$200 per million tokens and is limited to select Daybreak Red customers. The post OpenAI Releases GPT-6.2 Cyber: 82.7% on ExploitBench Plus appeared first on MarkTechPost .

**Sektörel Etki & Anlamı:**
LLM Release alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://www.marktechpost.com/2026/12/23/openai-gpt-6-2-cyber-release/](https://www.marktechpost.com/2026/12/23/openai-gpt-6-2-cyber-release/)


---

## 📚 Kaynak Rehberi ve Orijinal Bağlantılar
| # | Başlık | Kaynak | Doğrudan Link |
|---|---|---|---|
| 1 | Google Releases Gemini Helium: 1M Context at $1.50/$7.50 | `www.marktechpost.com` | [İncele](https://www.marktechpost.com/2026/12/23/google-gemini-helium-release/) |
| 2 | OpenAI Releases GPT-6.2 Cyber: 82.7% on ExploitBench Plus | `www.marktechpost.com` | [İncele](https://www.marktechpost.com/2026/12/23/openai-gpt-6-2-cyber-release/) |
| 3 | [ArXiv] New Record Variational Energy Certificate for FeMoCo via an AI-Discovered Orbital Basis | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.39749v1) |
| 4 | [ArXiv] Characterizing and Optimizing LLM Serving on Chiplet GPUs | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.39729v1) |
| 5 | [ArXiv] Marlin: Recurrent KV Memory for Looped Language Models | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.39723v1) |
| 6 | [ArXiv] MimicNow: Full-Coverage, Large-Scale Motion Tracking in Minutes via World-Model Curricula | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.39768v1) |
| 7 | [ArXiv] Belief in Hand: Purely Tactile Object Reorientation from Unknown Initial Poses | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.39744v1) |
| 8 | [ArXiv] DESA: Delivered-Energy Spectral Allocation for Merging Reinforced Experts | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.39741v1) |

---
*Bu rapor LangGraph ve AI Multi-Agent StateGraph mimarisi ile her sabah otomatik olarak üretilmektedir.*
