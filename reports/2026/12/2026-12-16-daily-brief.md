# 🤖 Yapay Zeka Günlük İstihbarat Bülteni — 2026-12-16

> 📅 **Tarih:** 2026-12-16 | 🌐 **Dil:** Türkçe | ⚡ **Durum:** Otomatik Raporlandı

## ⚡ Yönetici Özeti (TL;DR)
- **[ArXiv] PokeBot: Physics-Ready Digital Twins from a Phone and a Poke**: [ArXiv] PokeBot: Physics-Ready Digital Twins from a Phone and a Poke: Gelişme detayları inceleniyor.
- **[ArXiv] Theta: A Foundation Model of Neural Networks**: [ArXiv] Theta: A Foundation Model of Neural Networks: Gelişme detayları inceleniyor.
- **NVIDIA Releases Nemotron 3.5 Decision, an Open 8B Model for AI Agents**: NVIDIA Releases Nemotron 3.5 Decision, an Open 8B Model for AI Agents: Gelişme detayları inceleniyor.

---

## 🔬 Araştırma ve Çığır Açan Gelişmeler (Research & Breakthroughs)
### [[ArXiv] PokeBot: Physics-Ready Digital Twins from a Phone and a Poke](http://arxiv.org/abs/2612.25144v1)
**Öne Çıkanlar:**
  - [ArXiv] PokeBot: Physics-Ready Digital Twins from a Phone and a Poke: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Visual reconstruction tools for real2sim recover object shapes, but appearance alone does not uniquely determine interaction physics properties like friction or mass distribution. We introduce PokeBot, a cheap and accessible framework which turns human-driven pokes with force reading and single-phone captures into simulator assets rich in interaction physics that are useful for real2sim2real manipulation. PokeBot provides the missing interaction measurements: a person pushing objects with a US$20 force probe and a phone/tablet with LiDAR depth. Our key insight is that foundation vision models can now recover object geometry and motion from a phone's color video and depth, while humans can choose informative pushes from our strong object interaction intuitions. Together, these enable system identification with a single force sensor, without motion capture, multi-axis force/torque sensors or robots. PokeBot scales to complex environments and objects. Paired with recent advances in monocular agentic scene-reconstruction methods, PokeBot identifies and produces entire structured scenes with sliding and articulated objects, such as a kitchen counter or an office desk. Across 404 held-out pokes on 35 objects and articulated parts, 21 of them in 3 scanned scenes, the fitted twins reduce the interaction motion prediction error on unseen pokes by 58-72% compared with assets whose physics come from VLM guesses. We also demonstrate sim2real transfer of PokeBot assets in 129 real robot r

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.25144v1](http://arxiv.org/abs/2612.25144v1)

---

### [[ArXiv] Theta: A Foundation Model of Neural Networks](http://arxiv.org/abs/2612.25075v1)
**Öne Çıkanlar:**
  - [ArXiv] Theta: A Foundation Model of Neural Networks: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Today's neural networks learn from text, images, or code. We introduce Theta, a foundation model that learns from neural networks themselves by encoding and decoding their weights directly. Theta is a family of transformer autoencoders (200M, 1B, and 3B parameters), each pretrained without labels on 170B weight tokens from 50,000 open-weight models, which we curate from a pool of more than 3.2 million models on Hugging Face. It compresses the weights of an arbitrary network 2x into a smooth, differentiable latent space and decodes latents back into functional weights. Although Theta is only pretrained with a reconstruction objective, it shows several capabilities out of the box: (i) Embedding, (ii) Reconstruction and refinement, and (iii) Latent optimization. Larger Theta models are better on most tasks, and at equal compute a larger model helps more than more training tokens.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.25075v1](http://arxiv.org/abs/2612.25075v1)

---

### [[ArXiv] ReSight: Agentic Tracking for Referring Video Object Segmentation](http://arxiv.org/abs/2612.25148v1)
**Öne Çıkanlar:**
  - [ArXiv] ReSight: Agentic Tracking for Referring Video Object Segmentation: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Referring video object segmentation aims to segment and follow the object described by a sentence throughout a video. A tracker must preserve the target's identity through motion, disappearance, and interactions with similar objects, since a mistaken association can persist across many frames. We present a training-free agentic framework that equips a multimodal large language model with tools to look, track, and reconsider. The agent combines visual inspection, point-based mask editing, track propagation, and editable written memory to follow the original referring expression. Current predictions and a short visual history inform its decisions, while its notes record observations, uncertainty, and plans for subsequent checks. It can review a corrected mask, reconsider its target choice, mark the target as absent, and choose when to inspect again. The tracker produces a mask for every frame between inspections. During inference, the agent uses only current and past observations, receives no annotations, and cannot revise predictions already emitted. Unlike approaches that select evidence from the complete video before answering, our framework allows the agent to reconsider its track as the video unfolds. We evaluate the framework on ReasonVOS, MeViS, and Long-RVOS. The framework achieves 79.6% J&F on ReasonVOS, 88.1% on MeViS, and 77.1% on Long-RVOS. In a controlled study on a set of ReasonVOS videos with Qwen3-VL-8B, later decisions yield an absolute J&F gain of 7.5 percenta

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.25148v1](http://arxiv.org/abs/2612.25148v1)

---

### [[ArXiv] Hearing Notes, Missing Melodies: Why Frontier Audio Models Need Relational Pitch Geometry](http://arxiv.org/abs/2612.25128v1)
**Öne Çıkanlar:**
  - [ArXiv] Hearing Notes, Missing Melodies: Why Frontier Audio Models Need Relational Pitch Geometry: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Audio language models can now name single musical notes and tell which of two notes is higher. Yet their relative pitch, the intervals and chords that make up melody and harmony, lags far behind. We argue that the bottleneck is structural: audio tokens do not expose the translation symmetry of log-frequency pitch. We introduce Pitch-RoPE, a lightweight side stream that brings rotary position embeddings (RoPE) to pitch. It rotates attention by log-frequency, making intervals invariant to transposition. A third-order chroma bispectrum separates chords that share the same pairwise intervals, such as major and minor. A gate reading only the question learns by itself whether a question needs relative pitch, absolute pitch or neither, without routing labels and even for unseen phrasings. Trained on about 49k pitch items from four synthetic waveforms, Pitch-RoPE on Qwen2.5-Omni-7B raises the official PitchBench relative-pitch score from 36.3% for same-data fine-tuning to 51.9% and harmony from 23.2% to 53.5%, leads GPT-6.3 Astra by 47 to 79 points on intervals and chords, and reaches 82.9% and 83.1% on real guitar melodies and chords from MusicListenBench and 86.0% on 34 real instruments never seen in training, while preserving speech and general audio. Ablations confirm that the gain comes from the geometry itself, and the recipe transfers unchanged to other audio language models, as shown on Audio Flamingo 3 and Gemma 4. Code: https://github.com/Haochen-Luo/pitch-rope

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.25128v1](http://arxiv.org/abs/2612.25128v1)

---

### [[ArXiv] Oblivion-Resistant Continual Model Merging via Streaming Subspace Tracking](http://arxiv.org/abs/2612.25108v1)
**Öne Çıkanlar:**
  - [ArXiv] Oblivion-Resistant Continual Model Merging via Streaming Subspace Tracking: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Continual model merging aims to merge multiple task-specific models in a streaming manner, yielding a merged model that achieves strong overall performance across all tasks. However, existing methods often suffer from the task oblivion issue, where the accuracy on early arrivals collapses as later task-specific models are merged. In this study, we propose an oblivion-resistant continual merging method called Streaming Subspace Tracking (SST) to overcome this issue. In a "Merging-then-Reconstruction" framework, SST maintains a shared cumulative task vector and task-specific compact state matrices for each parameter matrix. When a new model arrives, SST updates these rank-$r$ subspaces of the cumulative task vector and transforms all previously stored state matrices so that their represented task-specific components remain consistent with the updated shared components, allowing early task vectors to be reconstructed with lower error. Comprehensive experiments show that SST outperforms existing methods consistently and significantly in continual model merging scenarios.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.25108v1](http://arxiv.org/abs/2612.25108v1)

---

### [[ArXiv] BanDiT: Pruning Frozen Diffusion Transformers Once for Any Budget](http://arxiv.org/abs/2612.25139v1)
**Öne Çıkanlar:**
  - [ArXiv] BanDiT: Pruning Frozen Diffusion Transformers Once for Any Budget: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Diffusion Transformers (DiTs) incur high inference costs by evaluating a large network at every sampling step. Pruning reduces this cost, but existing methods either correct the pretrained weights separately for each target sparsity, or train the network itself to support several sparsities. We propose BanDiT (Budget-adaptive nested DiT), which makes a pretrained DiT elastic while keeping its weights frozen. BanDiT ranks the components of the network by their effect on the generated sample, the endpoint of the sampling trajectory, and obtains any sparsity by removing the lowest-ranked units first. Every sparsity is thus served by the same weights, and can change from one sampling step to the next. To recover the quality lost to pruning, we train a small adapter with 0.9% of the parameters, conditioned on the current sparsity. On ImageNet 256x256, a single frozen DiT-XL/2 with 40% of its compute removed reaches near-dense quality and outperforms pruning methods that correct the weights separately for each sparsity.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.25139v1](http://arxiv.org/abs/2612.25139v1)

---

### [[ArXiv] NeoGFM: A Prior-Fitted Graph Foundation Model for Node and Link Tasks](http://arxiv.org/abs/2612.25112v1)
**Öne Çıkanlar:**
  - [ArXiv] NeoGFM: A Prior-Fitted Graph Foundation Model for Node and Link Tasks: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Graphs naturally represent a variety of real-world connected data. Many graph problems map to predictive tasks on nodes and edges. Classical algorithmic methods and supervised machine learning models such as graph neural networks have been used to solve such problems. However, they often underperform, are bottlenecked by expressiveness, or require significant end-user expertise. Recent advances in prior-data fitted networks on tabular data have revolutionized classification and regression on this similar modality. In this paper, we introduce NeoGFM. It is a transformer-based model with neighbour attention trained on synthetic graph prior that support node and link tasks. We introduce a general graph prior generating scheme that creates diverse graphs with complex interactions between node features, targets and topology. We benchmark on 41 real-world datasets using comprehensive evaluation protocols, against classical methods, graph neural networks and other graph foundation models. NeoGFM consistently ranks among the top, while having faster inference and lower memory overhead. We provide detailed analysis of our prior, architecture and training process. All code and weights are open-sourced.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.25112v1](http://arxiv.org/abs/2612.25112v1)


---

## 🛠️ Araçlar, Modeller ve Açık Kaynak (Tooling, Frameworks & Releases)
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

## 📚 Kaynak Rehberi ve Orijinal Bağlantılar
| # | Başlık | Kaynak | Doğrudan Link |
|---|---|---|---|
| 1 | [ArXiv] PokeBot: Physics-Ready Digital Twins from a Phone and a Poke | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.25144v1) |
| 2 | [ArXiv] Theta: A Foundation Model of Neural Networks | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.25075v1) |
| 3 | NVIDIA Releases Nemotron 3.5 Decision, an Open 8B Model for AI Agents | `www.marktechpost.com` | [İncele](https://www.marktechpost.com/2026/12/16/nvidia-nemotron-3-5-decision-open-8b-model/) |
| 4 | [ArXiv] ReSight: Agentic Tracking for Referring Video Object Segmentation | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.25148v1) |
| 5 | [ArXiv] Hearing Notes, Missing Melodies: Why Frontier Audio Models Need Relational Pitch Geometry | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.25128v1) |
| 6 | [ArXiv] Oblivion-Resistant Continual Model Merging via Streaming Subspace Tracking | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.25108v1) |
| 7 | [ArXiv] BanDiT: Pruning Frozen Diffusion Transformers Once for Any Budget | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.25139v1) |
| 8 | [ArXiv] NeoGFM: A Prior-Fitted Graph Foundation Model for Node and Link Tasks | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.25112v1) |

---
*Bu rapor LangGraph ve AI Multi-Agent StateGraph mimarisi ile her sabah otomatik olarak üretilmektedir.*
