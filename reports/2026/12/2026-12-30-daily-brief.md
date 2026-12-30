# 🤖 Yapay Zeka Günlük İstihbarat Bülteni — 2026-12-30

> 📅 **Tarih:** 2026-12-30 | 🌐 **Dil:** Türkçe | ⚡ **Durum:** Otomatik Raporlandı

## ⚡ Yönetici Özeti (TL;DR)
* **Optimizasyon ve Çıkarım Verimliliğinde Yeni Boyut (*Toner* ve *EchoCUA*):** 
  Giriş geometrisini analiz ederek optimize edicileri (AdamW ve Muon) geliştiren Toner ile token ve ekran görüntüleri üzerinde kayıpsız spekülatif yürütme sağlayan EchoCUA; hem temel model eğitimlerindeki devasa hesaplama (compute) maliyetlerini optimize ediyor hem de bilgisayar kullanan otonom ajanların çıkarım gecikmesini düşürerek üretim altyapılarına doğrudan ölçeklenebilirlik kazandırıyor.

* **Fiziksel Tutarlılık ve Otonom Robotikte Çığır Açan Adımlar (*PixelWorld* ve *WoRV-0*):** 
  Fizik kurallarıyla tutarlı video üretimine odaklanan PixelWorld ve simülasyon ortamlarından bellek ile akıl yürütme kabiliyeti devralan WoRV-0; video üretimini salt piksel tahmininden fiziksel bir dünya simülasyonuna taşıyor. Bu ilerleme, robotik ve somutlaştırılmış yapay zeka (Embodied AI) donanımları için simülasyondan gerçeğe transfer maliyetlerini minimize ediyor.

* **Açık Ağırlıklı Sistemler İçin Merkeziyetsiz Güvenlik Katmanı (*Federated Inference Guardrails*):** 
  Büyük dil modellerinde federal çıkarım tabanlı güvenlik bariyerleri sunan yeni çerçeve, hassas kurumsal verileri merkezileştirmeden güvenlik modellerinin eğitilmesini ve denetlenmesini mümkün kılıyor. Bu durum, veri egemenliğini korurken açık ağırlıklı (open-weights) modellerin kurumsal üretim hatlarına güvenle konuşlandırılmasını hızlandırıyor.

---

## 🔬 Araştırma ve Çığır Açan Gelişmeler (Research & Breakthroughs)
### [[ArXiv] Toner: Improving Muon and AdamW with Input Geometry](http://arxiv.org/abs/2612.47176v1)
**Öne Çıkanlar:**
  - [ArXiv] Toner: Improving Muon and AdamW with Input Geometry: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
In transformers, layer inputs are strongly anisotropic: they have much larger components along a few directions than along the rest. Yet standard pretraining optimizers such as Muon and AdamW do not explicitly account for this input geometry. We introduce Toner, a lightweight preconditioning rule that uses each layer's running input second moment to construct updates in transformed coordinates where layer inputs are better conditioned and map them back to the original weights. Applied to Muon (MuonT), this places inverse powers of the input second moment before and after orthogonalization, paired with weight decay shaped by the outer factor. Although the coordinate derivation uses equal exponents on both sides, the inner and outer factors play distinct roles: the inner factor primarily reorients the update, while the outer factor rescales output changes along each input direction. Decoupling the two exponents to use stronger inner than outer preconditioning works markedly better in practice. The same preconditioning rule extends to AdamW (AdamT) with equal exponents. Across Marin and modded-nanoGPT pretraining, MuonT (up to 1.2B parameters) and AdamT (up to 520M) match or improve on their base optimizers, with larger gains at larger batch sizes. At 1.2B, MuonT saves an estimated 13.0% of tokens at a 4M-token batch while adding under 2% to training time, and 22.5% at an 8M-token batch; at 130M, it beats Muon using one-third fewer updates at the same token budget.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.47176v1](http://arxiv.org/abs/2612.47176v1)

---

### [[ArXiv] Synthetic Corpus Callosum: Generative Affine Relays Beyond Plato's Key and the Rank of the World Conjecture](http://arxiv.org/abs/2612.47086v1)
**Öne Çıkanlar:**
  - [ArXiv] Synthetic Corpus Callosum: Generative Affine Relays Beyond Plato's Key and the Rank of the World Conjecture: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Most interpretability methods inspect language models through collections of local probes or single-behavior interventions, making it difficult to study how a model's entire latent space supports ongoing computation. We introduce Synthetic Corpus Callosum, a generative affine relay that connects the early layers of one frozen language model to the upper layers of another through a single static affine map $z_t = Wx_t + b$. Using strictly causal cross-tokenizer alignment and full-vocabulary output KL distillation through the frozen reader, we bridge frozen models across distinct families, tokenizers, attention architectures, and scales up to 31B parameters without updating either backbone. Unlike prior stitches limited to perplexity or multiple-choice scoring, our relays generate autonomously at near-native quality on demanding reasoning benchmarks -- reaching 82.2% on GSM8K at 30B scale and 75.8% on MATH-500 across scales via pure distillation, while matching the 31B donor's single-order likelihood accuracy on GPQA Diamond (42.9%) -- and generalize zero-shot across languages and visual inputs. This framework contains Plato's Key as a single-position special case, redirecting factual recall zero-shot without swap supervision. Treating $W$ as a direct causal instrument reveals that end-to-end re-embedding through a rank-64 bottleneck (2.5% of 2,560 hidden width) already reaches 66.4% SQuAD and 58.6% GSM8K on matched within-family splits. Together with directional and task-strat

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.47086v1](http://arxiv.org/abs/2612.47086v1)

---

### [[ArXiv] WoRV-0: Native Robot Control with Memory and Reasoning from Simulated Demonstrations](http://arxiv.org/abs/2612.47164v1)
**Öne Çıkanlar:**
  - [ArXiv] WoRV-0: Native Robot Control with Memory and Reasoning from Simulated Demonstrations: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Frontier vision-language models (VLMs) can control robots through their native text interface even on tasks that require memory and reasoning. On RoboMME, zero-shot success reaches 92.1% for GPT-6 Astra but only 2.6-18.5% for the three open-weight robot control VLMs we evaluate. We introduce WoRV-0, a compact 9B VLM trained in simulation to remember, reason and act. It remembers evidence that is no longer visible, infers rules from the outcomes of its actions and controls the robot through Adaptive Keypose, a text-based action representation that specifies how to move and when to request feedback. Our data engine provides supervision for all three abilities by recording what an expert observes, remembers and decides throughout each demonstration. After just 401 H200 GPU-hours of supervised robot training on 26K simulated demonstrations, a single checkpoint achieves 93.1% success on RoboMME, scores 33.8 on the Mind2Act World Clean validation split and reaches 71.5% success on LIBERO-PRO. WoRV-0 uses about 1/82 of the robot training GPU-hours and 1/84 of the model time per LIBERO-PRO episode reported for PEAR. Our model weights, code, and data are available at https://worv-ai.github.io/worv-0

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.47164v1](http://arxiv.org/abs/2612.47164v1)

---

### [[ArXiv] PixelWorld: Physically Consistent Video Generation with Pixel Programming](http://arxiv.org/abs/2612.47147v1)
**Öne Çıkanlar:**
  - [ArXiv] PixelWorld: Physically Consistent Video Generation with Pixel Programming: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Video generators produce visually realistic videos, yet still struggle with physical consistency. To better model physics, recent hybrid approaches decouple 3D simulation from diffusion rendering, but 3D scene construction can distort geometry or materials and downstream diffusion can still alter the prescribed motion. We observe that LLMs can write code not only to model a scene and its physical dynamics, but also to directly output the resulting RGB frames. Building on this observation, we introduce PixelWorld, a simple, training-free framework for pixel programming, in which an LLM writes and executes Python code to compute scene dynamics and output raw RGB frames directly, without external physics engines, 3D renderers, or diffusion models. Across 9 benchmarks covering physical video, embodied video, and image tasks, PixelWorld with GPT-6.3-Astra outperforms all compared diffusion and hybrid baselines on primary metrics. Evaluating 14 LLMs on the physical video tasks further shows that multiple LLM backbones broadly surpass existing video generators, while PixelWorld consistently outperforms both Blender and Blender-guided diffusion in controlled comparisons with GPT-6.2-Sol. Notably, PixelWorld can achieve lower generation costs than commercial video APIs, and with GPT-6.3-Astra still outperforms video diffusion baselines even without visual tokens. Our work establishes pixel programming as a simple, general paradigm for physical world modeling with LLMs directly in pixe

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.47147v1](http://arxiv.org/abs/2612.47147v1)

---

### [[ArXiv] Which Interventions Leave the Training Set? Guidance and Composition in Exact Conditional Flow Matching](http://arxiv.org/abs/2612.47173v1)
**Öne Çıkanlar:**
  - [ArXiv] Which Interventions Leave the Training Set? Guidance and Composition in Exact Conditional Flow Matching: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
For a finite training set, the exact field of conditional flow matching, which networks approximate, memorises: its deterministic flow returns training examples almost surely. Which modifications of this field, by label noise, classifier-free guidance or compositional generation, move its endpoints off the training set? If every combined field gives all training examples positive weight, as under Gaussian label noise, then fixed positive mixtures and fixed affine combinations of two fields, guidance included, only change how often each example is returned; if a trained sampler copies less under them, the endpoint law of the exact flow does not account for it. Leaving the training set at constant coefficients then takes three or more fields, some subtracted. The conjunction of two conditions averages their fields and subtracts the unconditional one. If they favour one example each with log-odds $2B$, and no third example is as near to the midpoint of the two, it ends at this midpoint, a blend, with positive probability exactly when the guidance weight exceeds $1/\sinh^2B$. Without label noise, two classes that share no example can blend at every nonnegative weight; for guidance at one class this is open. Our standard velocity networks trained in at most two dimensions with label noise do not reproduce the threshold, and whether deployed compositional samplers reach blends is open.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.47173v1](http://arxiv.org/abs/2612.47173v1)

---

### [[ArXiv] Grounding Video Understanding in 4D Motion Evidence](http://arxiv.org/abs/2612.47136v1)
**Öne Çıkanlar:**
  - [ArXiv] Grounding Video Understanding in 4D Motion Evidence: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Despite recent advances in video understanding, vision-language models (VLMs) still struggle to understand and reason about motion. A key challenge is establishing how a scene changes across frames and connecting those dynamics to the objects and events referenced by a question. To address this challenge, we propose a training-free framework that grounds video understanding in motion evidence from a frozen 4D perception model. Our query grounding localizes the relevant objects over time, while object-initialized point tracking establishes correspondences across frames. These correspondences support measuring the motion of these objects and how it changes over the video. We further incorporate camera motion and organize these complementary observations into query-grounded motion evidence. By connecting geometric measurements to the objects and events in the question, this evidence provides VLMs with an explicit basis for motion reasoning alongside the video's visual context. Experiments across five video benchmarks and five VLMs demonstrate substantial gains in motion understanding and reasoning, outperforming visual prompting and supervised fine-tuning on average. Averaged over these models, accuracy increases from 31.27% to 40.15% on TOMATO, and macro AP on CameraBench increases from 33.70% to 60.21%. Further analyses show that explicit directional meaning and quantitative magnitude are complementary, highlighting the importance of how geometric information is organized for 

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.47136v1](http://arxiv.org/abs/2612.47136v1)

---

### [[ArXiv] Democratizing AI Safety Training: A Framework for Federated Inference Guardrail Deployed on Language Models](http://arxiv.org/abs/2612.47121v1)
**Öne Çıkanlar:**
  - [ArXiv] Democratizing AI Safety Training: A Framework for Federated Inference Guardrail Deployed on Language Models: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Large Language Models (LLMs) are widely used for distributed inference, where separate instances of the model, each serving their own users, such as LLM-powered devices across a hospital's wards or agents from a multi-agent system. Ideally, each of these instances needs safety guardrails trained centrally on labelled data. However, these data are often inaccessible across deployments due to privacy and data-sharing constraints and dedicated guard models are often too large to run alongside small, locally deployed models. Hence, this paper presents Federated Inference Guardrail (FIG), a framework in which LLM deployments contribute their activation statistics across harmful and benign data classes captured during inference to build a shared guardrail in a closed form and in a single round, without prompt sharing and with no iterative optimizations. Across two model families and three safety tasks, FIG matches a centrally trained probe on all data, improving AUPRC by up to 2.6x over a guardrail built by a single deployment alone, and outperforms dedicated guard models while adding over 40x less latency. Within FIG, adding noise once to the shared statistics comes within 0.015 AUPRC of differentially privacy training (DP-SGD) at a strong privacy, in one round instead of about 1,200 training rounds.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.47121v1](http://arxiv.org/abs/2612.47121v1)

---

### [[ArXiv] EchoCUA: Accelerating Computer-Use Agents with Lossless Speculation on Tokens and Screenshots](http://arxiv.org/abs/2612.47105v1)
**Öne Çıkanlar:**
  - [ArXiv] EchoCUA: Accelerating Computer-Use Agents with Lossless Speculation on Tokens and Screenshots: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Computer-use agents (CUAs) alternate between multimodal LLM calls and post-action waits for the graphical interface to update. Existing CUAs generate repetitive outputs during decoding and rely on fixed post-action delays, making them inefficient and leaving the GPU underutilized. To address these bottlenecks, we introduce EchoCUA, a lossless acceleration system that reuses earlier responses to accelerate decoding and repurposes post-action waits for speculative early inference. During decoding, EchoCUA merges candidate continuations retrieved from earlier responses with those from a lightweight draft model into a speculation tree verified in a single forward pass. After each action, EchoCUA uses adaptive visual stabilization to release screenshots promptly while concurrently prefilling shared context and launching speculative inference on candidate screenshots. Experiments on OSWorld and MobileWorld show that EchoCUA achieves a 1.55x-3.09x decoding speedup and reduces end-to-end task time by 39.7-53.8% over the autoregressive baseline while preserving task success rate.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.47105v1](http://arxiv.org/abs/2612.47105v1)


---

## 🛠️ Araçlar, Modeller ve Açık Kaynak (Tooling, Frameworks & Releases)
_Bugün öne çıkan araç/model sürümü bulunmamaktadır._

---

## 📚 Kaynak Rehberi ve Orijinal Bağlantılar
| # | Başlık | Kaynak | Doğrudan Link |
|---|---|---|---|
| 1 | [ArXiv] Toner: Improving Muon and AdamW with Input Geometry | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.47176v1) |
| 2 | [ArXiv] Synthetic Corpus Callosum: Generative Affine Relays Beyond Plato's Key and the Rank of the World Conjecture | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.47086v1) |
| 3 | [ArXiv] WoRV-0: Native Robot Control with Memory and Reasoning from Simulated Demonstrations | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.47164v1) |
| 4 | [ArXiv] PixelWorld: Physically Consistent Video Generation with Pixel Programming | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.47147v1) |
| 5 | [ArXiv] Which Interventions Leave the Training Set? Guidance and Composition in Exact Conditional Flow Matching | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.47173v1) |
| 6 | [ArXiv] Grounding Video Understanding in 4D Motion Evidence | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.47136v1) |
| 7 | [ArXiv] Democratizing AI Safety Training: A Framework for Federated Inference Guardrail Deployed on Language Models | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.47121v1) |
| 8 | [ArXiv] EchoCUA: Accelerating Computer-Use Agents with Lossless Speculation on Tokens and Screenshots | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.47105v1) |

---
*Bu rapor LangGraph ve AI Multi-Agent StateGraph mimarisi ile her sabah otomatik olarak üretilmektedir.*
