# 🤖 Yapay Zeka Günlük İstihbarat Bülteni — 2026-12-09

> 📅 **Tarih:** 2026-12-09 | 🌐 **Dil:** Türkçe | ⚡ **Durum:** Otomatik Raporlandı

## ⚡ Yönetici Özeti (TL;DR)
- **Google Releases Gemini 4 Live and Live Translate With 0.39s Voice Latency**: Google Releases Gemini 4 Live and Live Translate With 0.39s Voice Latency: Gelişme detayları inceleniyor.
- **[ArXiv] AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent**: [ArXiv] AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent: Gelişme detayları inceleniyor.
- **[ArXiv] Why Does Deep Learning Generalize? Coherent Fitting**: [ArXiv] Why Does Deep Learning Generalize? Coherent Fitting: Gelişme detayları inceleniyor.

---

## 🔬 Araştırma ve Çığır Açan Gelişmeler (Research & Breakthroughs)
### [[ArXiv] AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent](http://arxiv.org/abs/2612.13684v1)
**Öne Çıkanlar:**
  - [ArXiv] AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
We introduce AmphionLive, an open-source full-duplex voice interaction agent, releasing the data, models, and a live agent harness. Following the interaction model paradigm, AmphionLive pairs a fast, always-on spoken frontend with an asynchronous backend LLM agent, handling direct conversation and tool calls while letting users hear progress, interrupt, or steer ongoing tasks. Our data and models handle interleaved speech and typed or pasted text, including code, exact identifiers, and mid-call corrections. EmiliaDuplex provides 55.8k generated hours of multilingual two-channel dialogue. To our knowledge, it is the first public corpus for interaction models with asynchronous delegation. Our AmphionLive-1.0 suite (1.7B, 4B, and 9B) adapts public text LLMs via lightweight single-node LoRA training into a Thinker-Talker frontend that makes turn-taking and barge-in decisions every 80 ms, letting speaking, tool calling, and listening run concurrently in real time. Across Full-Duplex-Bench v1.0, v1.5, and v3, $τ$-Voice, VoiceBench, and OpenAudioBench, AmphionLive-1.0-9B delivers low latency with natural turn-taking and leads evaluated open full-duplex models on tool use. We open-source the dataset, models, and the AmphionLive agent harness, which integrates directly into DeepSeek Harness, Pi, Claude Code, and Codex CLI. The release is at https://github.com/AmphionTeam/AmphionLive and the live demo page is at https://amphionlive.github.io

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.13684v1](http://arxiv.org/abs/2612.13684v1)

---

### [[ArXiv] Why Does Deep Learning Generalize? Coherent Fitting](http://arxiv.org/abs/2612.13660v1)
**Öne Çıkanlar:**
  - [ArXiv] Why Does Deep Learning Generalize? Coherent Fitting: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Why do deep learning models memorize 100% random labels yet generalize on structured data? How do they avoid overfitting? We find a ratchet mechanism in which Cancellation Tension forces models to progress from simple, shared features to finer ones ahead of memorization--whereas random labels offer no shared features and jump straight to memorization. We call this process coherent fitting. To establish it, we begin with an inherent Kronecker structure that stratifies neural networks into nested stages, along which Cancellation Tension gates effective capacity regardless of width. To connect these stages to mild data assumptions that hold broadly in practice, we introduce two bridges between model and data: the Cross-Hessian and discrete holonomy. Together, they show how SGD pinches Cancellation Tension early in training and cross-entropy loss releases it stage by stage. Remarkably, this resolves the rethinking-generalization puzzle directly in the actual and practical setting of deep learning--without infinite-width limits, continuous-time or SDE approximations, full-batch assumptions, linear or squared-loss surrogates, or synthetic data generators--and the algebraic, variational, and discrete-dynamical core of all main theorems is machine-checked in Lean 4.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.13660v1](http://arxiv.org/abs/2612.13660v1)

---

### [[ArXiv] Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation](http://arxiv.org/abs/2612.13678v1)
**Öne Çıkanlar:**
  - [ArXiv] Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Precise spatiotemporal control is essential for creative video generation, yet text and image prompts leave layout, motion, and timing largely underspecified. Denser controls such as point tracks or 3D proxies over time are hard to author and edit predictably when several objects move together. We argue that a control representation should (i) encode multiple factors (such as identity, location, motion, timing, stacking order, and camera movement) in a unified control space that can be used to supervise a video generator, and (ii) be easy for users and LLM agents to author and revise predictably. We introduce Program2Video, which controls video with compact visual programs written in our domain-specific language (DSL), from which a compiler computes the motion. The compiled program is rasterized into a control video that can be previewed and edited before a video model is invoked. Heterogeneous controls compile into one shared vocabulary and can be combined, and users edit the programs directly, either as text or through an interactive control UI. For training, we extract keyframes from augmented professional motion-graphics templates, whose deterministic execution gives the exact geometry and timing of every entity, and fine-tune a pretrained video diffusion transformer with low-rank adapters. Trained solely on motion graphics, the model follows these programs more closely than existing controls, including on realistic videos and editing. On realistic and motion-graphics ben

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.13678v1](http://arxiv.org/abs/2612.13678v1)

---

### [[ArXiv] OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents](http://arxiv.org/abs/2612.13675v1)
**Öne Çıkanlar:**
  - [ArXiv] OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
As agents built on foundation models take on complex interactive tasks, getting more supervision out of a limited number of environment interactions has become important for reinforcement learning (RL) of such agents. Auxiliary environment-prediction methods often train the agent to reconstruct the next textual observation, so their targets carry redundant feedback and cover only one transition of a long-horizon task. We propose OSCP (Ordered State-Change Prediction), an auxiliary prediction method for RL of foundation model agents. In each policy update iteration, OSCP reuses the rollouts collected by the current policy, extracts task-relevant state changes from successful trajectories, and orders them in time to form auxiliary prediction targets. At multiple interaction steps, the interaction history and a prediction instruction form an auxiliary query, and the ordered state changes from that step until successful task termination serve as its target. The shared policy model learns to predict these targets with an autoregressive cross-entropy loss that is optimized jointly with the RL objective, so action learning also receives supervision from multi-step state evolution. With Qwen2.5-7B-Instruct, OSCP reaches average task success rates of 84.6% on ALFWorld and 73.9% on WebShop, outperforming GRPO by 9.5 and 5.8 percentage points and PaW by 6.5 and 3.4 percentage points, respectively. On ScienceWorld, it needs 40.6% fewer collected rollouts than GRPO to reach a 40% training

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.13675v1](http://arxiv.org/abs/2612.13675v1)

---

### [[ArXiv] Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models](http://arxiv.org/abs/2612.13645v1)
**Öne Çıkanlar:**
  - [ArXiv] Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Vision Language Action (VLA) models map multimodal inputs to robot actions, yet their interpretability remains critically underexplored (unlike in LLMs and VLMs) despite the direct physical consequences of failures. Furthermore, the scarcity of robotics data constrains conventional interpretability methods. We address both challenges via inference-time steering. We apply a Sparse Autoencoder (SAE) based steering method that operates directly on weight vectors rather than activations, disentangling polysemantic features to precisely amplify target concepts without additional training data. Using OpenVLA-Libero10 on long-horizon tasks, we first benchmark prompt based and prior weight space steering baselines. Our proposed SAE based steering reduces execution time by 0.5-1.42 seconds and improves task success at certain steering strengths on LIBERO-10 for the concept "fast". Our work establishes the effectiveness of SAE-based weight-space steering framework for VLA models and surfaces fundamental asymmetries in concept controllability, offering key insights for safe, interpretable robot deployment. Code: https://github.com/sweta-98/RSAI_VLA_interp

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.13645v1](http://arxiv.org/abs/2612.13645v1)


---

## 🛠️ Araçlar, Modeller ve Açık Kaynak (Tooling, Frameworks & Releases)
### [Google Releases Gemini 4 Live and Live Translate With 0.39s Voice Latency](https://www.marktechpost.com/2026/12/09/google-gemini-4-live-and-live-translate-release/)
**Öne Çıkanlar:**
  - Google Releases Gemini 4 Live and Live Translate With 0.39s Voice Latency: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Google DeepMind released Gemini 4 Live, a real-time voice model with 0.39s time to first audio, and Gemini 4 Live Translate for 70+ languages. Both run on the Gemini Live API at unchanged prices. The post Google Releases Gemini 4 Live and Live Translate With 0.39s Voice Latency appeared first on MarkTechPost .

**Sektörel Etki & Anlamı:**
LLM Release alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://www.marktechpost.com/2026/12/09/google-gemini-4-live-and-live-translate-release/](https://www.marktechpost.com/2026/12/09/google-gemini-4-live-and-live-translate-release/)

---

### [SPECTER3: Embeddings for scientific search and patent retrieval](https://huggingface.co/blog/allenai/specter3)
**Öne Çıkanlar:**
  - SPECTER3: Embeddings for scientific search and patent retrieval: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
SPECTER3: Embeddings for scientific search and patent retrieval

**Sektörel Etki & Anlamı:**
LLM Release alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://huggingface.co/blog/allenai/specter3](https://huggingface.co/blog/allenai/specter3)

---

### [Meta AI Releases Muse Ember 1.1: 30% Cheaper Small Model Built for Agent Subtasks](https://www.marktechpost.com/2026/12/09/meta-muse-ember-1-1-release/)
**Öne Çıkanlar:**
  - Meta AI Releases Muse Ember 1.1: 30% Cheaper Small Model Built for Agent Subtasks: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Meta has released Muse Ember 1.1, the smallest model in its Muse family. It scores 41 on the Artificial Analysis Intelligence Index, costs $0.07 per million input tokens and drops the long-prompt surcharge. The post Meta AI Releases Muse Ember 1.1: 30% Cheaper Small Model Built for Agent Subtasks appeared first on MarkTechPost .

**Sektörel Etki & Anlamı:**
LLM Release alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://www.marktechpost.com/2026/12/09/meta-muse-ember-1-1-release/](https://www.marktechpost.com/2026/12/09/meta-muse-ember-1-1-release/)


---

## 📚 Kaynak Rehberi ve Orijinal Bağlantılar
| # | Başlık | Kaynak | Doğrudan Link |
|---|---|---|---|
| 1 | Google Releases Gemini 4 Live and Live Translate With 0.39s Voice Latency | `www.marktechpost.com` | [İncele](https://www.marktechpost.com/2026/12/09/google-gemini-4-live-and-live-translate-release/) |
| 2 | [ArXiv] AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.13684v1) |
| 3 | [ArXiv] Why Does Deep Learning Generalize? Coherent Fitting | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.13660v1) |
| 4 | SPECTER3: Embeddings for scientific search and patent retrieval | `huggingface.co` | [İncele](https://huggingface.co/blog/allenai/specter3) |
| 5 | Meta AI Releases Muse Ember 1.1: 30% Cheaper Small Model Built for Agent Subtasks | `www.marktechpost.com` | [İncele](https://www.marktechpost.com/2026/12/09/meta-muse-ember-1-1-release/) |
| 6 | [ArXiv] Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.13678v1) |
| 7 | [ArXiv] OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.13675v1) |
| 8 | [ArXiv] Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.13645v1) |

---
*Bu rapor LangGraph ve AI Multi-Agent StateGraph mimarisi ile her sabah otomatik olarak üretilmektedir.*
