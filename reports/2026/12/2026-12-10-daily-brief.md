# 🤖 Yapay Zeka Günlük İstihbarat Bülteni — 2026-12-10

> 📅 **Tarih:** 2026-12-10 | 🌐 **Dil:** Türkçe | ⚡ **Durum:** Otomatik Raporlandı

## ⚡ Yönetici Özeti (TL;DR)
* **MiniMax'ten Çıkarım Maliyetlerini Düşüren Bellek Hamlesi (MFlashKV):** MiniMax, SSD üzerinde HBM hızlarında KV Cache (anahtar-değer önbelleği) çalıştırabilen açık kaynaklı **MFlashKV** motorunu duyurdu. Bu mimari, uzun bağlamlı (long-context) çıkarım süreçlerinde GPU bellek darboğazını ve altyapı maliyetlerini doğrudan SSD katmanına taşıyarak optimize etmek isteyen mühendisler için kritik bir dönüm noktası sunuyor.
* **Açık Ağırlıklı Model Eğitiminde TPU ile Donanım Çeşitliliği (OLMo):** Tamamen açık kaynaklı ve denetlenebilir modeller geliştiren OLMo projesinin yeni nesil eğitimlerini **Google Cloud TPU** kümelerine taşıması, kurumsal ölçekteki temel model eğitimlerinin yalnızca tek bir donanım ekosistemine (GPU) bağımlı kalmadan maliyet ve hesaplama (compute) esnekliği kazanabileceğini kanıtlıyor.
* **Uç Birimler (Edge) ve Düşük Gecikme İçin Kompakt Modeller (Cohere Transcribe 2.0 & Nano):** Cohere’in Transcribe 2.0 ile birlikte sunduğu **450M parametreli Nano** konuşma tanıma modeli; yüksek doğruluğu kompakt boyutlarla birleştirerek, devasa modeller yerine optimize edilmiş küçük modellerin üretim ortamlarında ve kaynak kısıtlı altyapılarda gecikme ile sunucu maliyetlerini nasıl radikal şekilde düşürebileceğini gösteriyor.

---

## 🔬 Araştırma ve Çığır Açan Gelişmeler (Research & Breakthroughs)
### [[ArXiv] Let's Fail Step by Step: Better Contrastive Distillation with Reliable Worse Teachers](http://arxiv.org/abs/2612.15491v1)
**Öne Çıkanlar:**
  - [ArXiv] Let's Fail Step by Step: Better Contrastive Distillation with Reliable Worse Teachers: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Contrastive Distillation, which trains a student policy using a reward defined by the log-probability gap between two teacher policies, has recently gained attention as an alternative to On-Policy Distillation. However, prior approaches typically contrast a task-specific, RL-trained teacher with a base policy, limiting scalability to larger teacher models and broader task domains. We instead propose to contrast a strong teacher with a negatively steered version of itself, using a natural-language description encouraging undesirable behaviors. This removes the need for task-specific RL training while providing a simple and interpretable way to control contrastive rewards. On mathematical reasoning tasks, we show that steering the negative teacher toward incorrect or non-rigorous reasoning substantially improves the reward's training effectiveness, whereas positive steering using privileged information or behavioral descriptions yields only marginal gains. We analyze this asymmetry through the Steering-Success Rate, defined as the probability that a completion from the steered policy is preferred over (for positive steering) or dispreferred to (for negative steering) one from the base policy. We theoretically show that this quantity is related to the converged student's win rate over its KL-regularized reference policy under certain conditions. Through ablations, we show that training performance follows the trend of the Steering-Success Rate of its corresponding contrastive re

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.15491v1](http://arxiv.org/abs/2612.15491v1)

---

### [[ArXiv] Proof or Hack? Hacks are Contagious, Intelligence is Less So](http://arxiv.org/abs/2612.15466v1)
**Öne Çıkanlar:**
  - [ArXiv] Proof or Hack? Hacks are Contagious, Intelligence is Less So: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
AI systems are starting to solve scientific problems beyond human reach. However, the same capabilities that enable these breakthroughs also enable increasingly sophisticated hacks. Consider the recent candidate proof of the Riemann Hypothesis by Levent Alpöge and Claude: 17 million lines of Lean code that are far beyond the scale of human review. Is it a proof or a hack, and can we tell the difference? A highly intelligent system may discover ways of hijacking the verifier that we have never seen and may not anticipate. We propose the $D^2$ Test (Demonstration and Diversification), which detects potential hacks by measuring their transferability across diverse tasks. It is motivated by two observations: reusing an exploit may require less intelligence than discovering it, and exploits of a shared verifier may transfer across unrelated problems. Using mathematics as a test bed, we ask weaker models to learn from a candidate proof and transfer its techniques to diverse hard problems beyond their problem-solving capabilities. Anomalous verifier acceptance suggests that an exploit, rather than mathematical insight, has transferred. A single hacked ``proof'' enables weaker models to fool the verifier on hard problems they cannot solve independently, whereas correct-proof demonstrations do not. Agent swarms further amplify this effect: a hack discovered by one agent can rapidly spread to agents working on different problems. These findings suggest a new approach to auditing superh

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.15466v1](http://arxiv.org/abs/2612.15466v1)

---

### [[ArXiv] Phycoder: Physical Coding Model via Efficient Reinforcement Learning for Generalizable and Native Robot-Use](http://arxiv.org/abs/2612.15470v1)
**Öne Çıkanlar:**
  - [ArXiv] Phycoder: Physical Coding Model via Efficient Reinforcement Learning for Generalizable and Native Robot-Use: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Turning generalist vision-language models into native robot-use agents via online reinforcement learning promises to unify reasoning and physical control without demonstrations or bespoke action heads. Yet existing end-to-end RL pipelines concatenate every past frame and thought into one growing transcript, spending 33k H100 GPU-hours on LIBERO while hitting 256k context limits, whereas distillation pipelines rely on closed-source teachers and external 3D tools that sacrifice native reasoning. We trace this bottleneck to two root causes: conflating per-turn deliberation depth with cross-turn transcript length, and applying single-state text RL across branching physical trajectories. We present Phycoder, a physical coding model trained directly from binary simulation rewards via SPARK, our efficient robot-use RL framework. Inside a constant Markov state of live RGB views and verified physical receipts, Phycoder compiles scene understanding into executable 6-DoF motion chunks while preserving native <think>, optimized by SPARK through state-aligned credit assignment, balanced thought-action gradients, and frontier self-replay with zero demonstrations, zero 3D tools, and zero manual curricula. Trained from the Qwen3.8-27B base model across all 40 LIBERO tasks from Step 0, Phycoder surpasses PEAR at 75.0% versus 74.4% in 3.1k H100 GPU-hours, using over 10x less compute, 6.8x fewer interaction rounds, and zero context overflow. It further reaches 72.5% zero-shot on LIBERO-Plus, le

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.15470v1](http://arxiv.org/abs/2612.15470v1)

---

### [[ArXiv] On the science of autonomous research and discovery I](http://arxiv.org/abs/2612.15488v1)
**Öne Çıkanlar:**
  - [ArXiv] On the science of autonomous research and discovery I: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
We present a framework designed to evaluate Multiagent Autonomous Research Systems (MARS), where an agent or a system of many agents hill-climb code optimization tasks. We break down the performance of MARS into measurable quantities: (i) continual learning, (ii) idea diversity, and (iii) multiagent speedup. In the first installment of this series, we focus on both synthetic physics-style theoretical models and realistic experiments (frontier LLMs hill-climbing real optimization tasks in a simple harness loop). Our theoretical model allows us to measure the dependence of performance on details of the task and agent, monitor the idea diversity of solutions, and tune the task structure from fully sequential to fully parallelizable. We (empirically and theoretically) find that continual learning monotonically increases up to a certain time and compute scale, after which it saturates and switches to an extremal value behavior, where growth is driven by generation of novel ideas. Looking into where fresh ideas are generated, we define core diversity metrics that allow us to measure diversity collapse and cluster ideas into identifiable families. Finally, we characterize multiagent acceleration by a tradeoff between computational cost and time and show that compute efficiency and acceleration exhibit a power law scaling with the agent count. In our synthetic model, we find that a tuned single agent is almost always more compute efficient than a multiagent team, while the computatio

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.15488v1](http://arxiv.org/abs/2612.15488v1)


---

## 🛠️ Araçlar, Modeller ve Açık Kaynak (Tooling, Frameworks & Releases)
### [MiniMax Open-Sources MFlashKV, an SSD KV Cache Engine at HBM Speed](https://www.marktechpost.com/2026/12/09/minimax-mflashkv-ssd-kv-cache-engine/)
**Öne Çıkanlar:**
  - MiniMax Open-Sources MFlashKV, an SSD KV Cache Engine at HBM Speed: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
MiniMax has open-sourced MFlashKV, a GPU-driven NVMe engine that serves sparse-attention KV cache from SSDs. On MiniMax-M4 agent traces it matched all-HBM throughput, then scaled to 53.8K tokens/s. The post MiniMax Open-Sources MFlashKV, an SSD KV Cache Engine at HBM Speed appeared first on MarkTechPost .

**Sektörel Etki & Anlamı:**
Tooling alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://www.marktechpost.com/2026/12/09/minimax-mflashkv-ssd-kv-cache-engine/](https://www.marktechpost.com/2026/12/09/minimax-mflashkv-ssd-kv-cache-engine/)

---

### [The Open Data Behind Nemotron Models](https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models)
**Öne Çıkanlar:**
  - The Open Data Behind Nemotron Models: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
The Open Data Behind Nemotron Models

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models](https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models)

---

### [Training the next Olmo with Google Cloud TPUs](https://huggingface.co/blog/allenai/google-cloud-neurips)
**Öne Çıkanlar:**
  - Training the next Olmo with Google Cloud TPUs: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Training the next Olmo with Google Cloud TPUs

**Sektörel Etki & Anlamı:**
Tooling alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://huggingface.co/blog/allenai/google-cloud-neurips](https://huggingface.co/blog/allenai/google-cloud-neurips)

---

### [Cohere Releases Transcribe 2.0 and a 450M Nano Speech Recognition Model](https://www.marktechpost.com/2026/12/09/cohere-transcribe-2-0-open-speech-recognition-model/)
**Öne Çıkanlar:**
  - Cohere Releases Transcribe 2.0 and a 450M Nano Speech Recognition Model: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Cohere Transcribe 2.0 is a 2B open-weight speech recognition model with word timestamps, 14 languages and an Apache 2.0 license. A 450M Nano variant targets consumer devices and runs 8,120x real time on 1 H100. The post Cohere Releases Transcribe 2.0 and a 450M Nano Speech Recognition Model appeared first on MarkTechPost .

**Sektörel Etki & Anlamı:**
LLM Release alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://www.marktechpost.com/2026/12/09/cohere-transcribe-2-0-open-speech-recognition-model/](https://www.marktechpost.com/2026/12/09/cohere-transcribe-2-0-open-speech-recognition-model/)


---

## 📚 Kaynak Rehberi ve Orijinal Bağlantılar
| # | Başlık | Kaynak | Doğrudan Link |
|---|---|---|---|
| 1 | MiniMax Open-Sources MFlashKV, an SSD KV Cache Engine at HBM Speed | `www.marktechpost.com` | [İncele](https://www.marktechpost.com/2026/12/09/minimax-mflashkv-ssd-kv-cache-engine/) |
| 2 | [ArXiv] Let's Fail Step by Step: Better Contrastive Distillation with Reliable Worse Teachers | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.15491v1) |
| 3 | [ArXiv] Proof or Hack? Hacks are Contagious, Intelligence is Less So | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.15466v1) |
| 4 | [ArXiv] Phycoder: Physical Coding Model via Efficient Reinforcement Learning for Generalizable and Native Robot-Use | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.15470v1) |
| 5 | The Open Data Behind Nemotron Models | `huggingface.co` | [İncele](https://huggingface.co/blog/nvidia/open-data-behind-nemotron-models) |
| 6 | Training the next Olmo with Google Cloud TPUs | `huggingface.co` | [İncele](https://huggingface.co/blog/allenai/google-cloud-neurips) |
| 7 | Cohere Releases Transcribe 2.0 and a 450M Nano Speech Recognition Model | `www.marktechpost.com` | [İncele](https://www.marktechpost.com/2026/12/09/cohere-transcribe-2-0-open-speech-recognition-model/) |
| 8 | [ArXiv] On the science of autonomous research and discovery I | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.15488v1) |

---
*Bu rapor LangGraph ve AI Multi-Agent StateGraph mimarisi ile her sabah otomatik olarak üretilmektedir.*
