# 🤖 Yapay Zeka Günlük İstihbarat Bülteni — 2026-12-29

> 📅 **Tarih:** 2026-12-29 | 🌐 **Dil:** Türkçe | ⚡ **Durum:** Otomatik Raporlandı

## ⚡ Yönetici Özeti (TL;DR)
* **LLM Hizalama ve Güvenlik Denetiminde Adli Tıp Devrimi:** Geliştiricilerin sunduğu denetim loglarına duyulan zorunlu güven ihtiyacı ortadan kalkıyor. Model ağırlıklarının analizi, 120B parametreli sistemlerde yalnızca 25 kB’lık özetlerle (digest) dahi sahte güvenlik beyanlarını ve manipüle edilmiş eğitim kayıtlarını (193/200 doğrulukla) ifşa ederek bağımsız üçüncü taraf denetimlerinin önünü açıyor.
* **Açık Ağırlık Ekosisteminde Ödül Mekanizmalarının Tersine Mühendisliği:** Pekiştirmeli öğrenme (RL) süreçlerindeki ağırlık farkları, gizlenen yüzlerce eğitim adımını ve kör testlerde hangi davranışların ödüllendirildiğini %94 doğrulukla tespit edebiliyor. Bu durum, açık ağırlıklı modellerin kurumsal entegrasyonunda gizli sansür veya istenmeyen davranış kurallarının denetlenmesini doğrudan mümkün kılıyor.
* **Optimizasyon Altyapıları ve Güvenlik Uyumluluğu:** AdamW, PPO ve Hybrid Muon algoritmaları ağırlık matrislerinde silinemez adli izler bırakırken; Pure Muon gibi doğrudan çıktı matrisini güncelleyen optimizasyon yöntemlerinin bu tespitleri atlatabilmesi, yapay zeka eğitim altyapılarında şeffaflık-performans dengesini şekillendirecek yeni bir mühendislik tercihi yaratıyor.

---

## 🔬 Araştırma ve Çığır Açan Gelişmeler (Research & Breakthroughs)
### [Pekiştirmeli Öğrenmenin Şifresi Çözüldü: LLM Kontrol Noktaları Gerçekte Hangi Davranışların Ödüllendirildiğini Ortaya Çıkarıyor](http://arxiv.org/abs/2612.45376v1)
**Öne Çıkanlar:**
  - Dört farklı 30B modelinde yapılan denemelerde, eğitim loglarının ayırt edemediği 48 ceza iddiasının tamamı (48/48) doğrudan model ağırlıklarının analiziyle doğru tespit edilmiştir.
  - Ağırlık farklarının analizi, genel açık eğitim süreçlerinde gizlenen 479 eğitim adımının tamamını açığa çıkarmış ve kör okumada ödüllendirilen yanıtı %94 doğrulukla saptamıştır.
  - Mühürlü 120B model testinde, model ağırlıklarını gizli tutan yalnızca 25 kB boyutundaki 1-bit özet (digest) dahi 200 sahte log kaydının 193'ünü başarıyla ifşa etmiştir.
  - Yöntem AdamW, Hybrid Muon, PPO ve ağırlık ortalaması alınmış kontrol noktalarında kararlılık gösterirken; Pure Muon optimizasyonunun çıktı matrisini doğrudan güncellemesi durumunda başarısız olmaktadır.

**Teknik Derinlik & Mimari:**
Çalışma, pekiştirmeli öğrenme (RL/PPO) sürecinde ardışık iki kontrol noktası (checkpoint) arasındaki ağırlık gradyanı birikiminin tersine mühendislikle ayrıştırılabileceğini göstermektedir. RL eğitimi sırasında binlerce yanıttan gelen güncellemeler tek bir ağırlık değişiminde (weight delta) toplanır; model ortalamanın üzerinde puan alan jetonların (token) logit değerlerini yukarı, altındakileri ise aşağı iter. Araştırmacılar, ağırlık artıklarını (weight residuals) analiz ederek hangi yanıtların ödüllendirildiğini ayrıştırabilmektedir. Bu yöntem 8B matematik tam ince ayar (full fine-tuning) senaryolarında AdamW ve Hybrid Muon algoritmalarında doğrulanmıştır; ancak Pure Muon optimize edicisi doğrudan nihai çıktı matrisini güncellediğinde bu sinyal kaybolmaktadır. Parametre verimli ince ayar (LoRA) mimarisinde ise gizli eğitim adımları silinmekte, fakat ödüllendirilen veriler ara kontrol noktası veya log üzerinden tek bir geçişle tespit edilebilmektedir.

**Sektörel Etki & Anlamı:**
Büyük dil modellerinde güvenlik ve uyumluluk (alignment) iddiaları bugüne kadar geliştiricilerin sağladığı denetim loglarına bağımlı kalmıştır. Bu çalışma, model ağırlıklarının adli tıp (forensics) benzeri yöntemlerle bağımsız bir denetim kaydı sunduğunu kanıtlamaktadır. Model sahipleri ağırlıkları veya logları gizlemeye çalışsa dahi, 25 kB gibi son derece düşük maliyetli kriptografik/özet temsillerle sahte güvenlik beyanları ve örtülü davranış kuralları tespit edilebilir. Bu yaklaşım, üçüncü taraf denetçilere kapalı ağırlıklı veya açık modellerin gerçek güvenlik hizalamasını doğrulama yetisi kazandırmaktadır.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.45376v1](http://arxiv.org/abs/2612.45376v1)

---

### [[ArXiv] Molecular Dynamics with Universal Hamiltonian Flow Maps Across Chemical Space](http://arxiv.org/abs/2612.45361v1)
**Öne Çıkanlar:**
  - [ArXiv] Molecular Dynamics with Universal Hamiltonian Flow Maps Across Chemical Space: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Machine-learned force fields (MLFFs) have substantially reduced the cost of predicting quantum-mechanical forces, yet molecular dynamics remains limited by the need for sequential femtosecond integration steps. Here, we show that the same static datasets used to train general-purpose MLFFs suffice to train a transferable, large-timestep molecular propagator, without generating reference trajectories. Our approach learns universal Hamiltonian flow maps (UHFMs) by combining instantaneous force matching with temporal self-consistency across integration timesteps. Trained on nearly four million static structures and quantum-mechanical force labels, a single UHFM generalizes across molecular systems, conformations and a continuous range of integration timesteps without per-system fine-tuning. At timesteps of 25fs, our model closely reproduces conformational populations and transition statistics of conventional MLFF simulations and achieves 27x higher throughput than a state-of-the-art MLFF for a system of 192,000 atoms. The same UHFM model captures complex biomolecular processes, including protein-ligand dissociation. By varying the timestep, simulations can automatically fast-forward through metastable states and slow down to resolve molecular events of interest in greater detail. Thus UHFMs enable learning of transferable finite-time dynamics. Our approach opens a scalable path to accelerating long-timescale molecular simulations.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.45361v1](http://arxiv.org/abs/2612.45361v1)

---

### [[ArXiv] Reelvolve: Recursively Self-Evolving Code-Video Agents](http://arxiv.org/abs/2612.45391v1)
**Öne Çıkanlar:**
  - [ArXiv] Reelvolve: Recursively Self-Evolving Code-Video Agents: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Code-video agents use 3D programs to stage scenes and render proxy videos that guide video foundation models. However, collaboration between code and video models still faces the dual challenges of under-following and over-following. The generated video may deviate from the interaction timing specified in code while faithfully reproducing the proxy video's crude appearance. This makes it difficult to handcraft a general strategy for deciding what code should explicitly control, to what extent, and how to convey these constraints to the video model. Thus, we propose Reelvolve, a framework for recursively self-evolving code-video agents. Reelvolve extends the role of code from expressing creative intent for individual scenes to supporting controlled experiments on video generation and encoding evolvable production strategies shared across tasks. This allows the division of control between code and the video model to evolve with experience. Within a hierarchical program evolution space, the agent uses evidence from its own experiments to choose the granularity of its revisions. It can refine behavioral instructions, develop reusable tools, or restructure workflows to jointly improve scene construction and video conditioning. Through dual inheritance of programs and knowledge, Reelvolve preserves both validated production capabilities and insights gained during exploration. We further introduce CVRSI-Bench to evaluate recursive self-improvement in code-video agents. Experiments s

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.45391v1](http://arxiv.org/abs/2612.45391v1)

---

### [[ArXiv] LexA: Scaling Language Model Adaptation Beyond GPU Memory](http://arxiv.org/abs/2612.45385v1)
**Öne Çıkanlar:**
  - [ArXiv] LexA: Scaling Language Model Adaptation Beyond GPU Memory: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Parameter-efficient fine-tuning (PEFT) enables adaptation of pretrained language models, but scaling trainable capacity typically increases GPU memory costs. We introduce LexA, a CPU-backed lexical adapter that scales post-training capacity through a CPU-resident embedding bank coupled with a compact GPU-resident module. LexA selects informative lexical patterns from the adaptation corpus and integrates their embeddings into the frozen backbone through context-dependent gating. Predictable lexical addressing enables early prefetching and fine-grained CPU-GPU transfers, while sparse access and deferred optimizer updates enable efficient training with the embedding bank residing in CPU memory. On a synthetic biography benchmark, expanding the lexical bank from 4K to 128K entries improves QA accuracy from 26.65% to 88.76% while keeping GPU-resident adapter parameters fixed at 10.10M, outperforming BoRA's 71.81% with 43.59M parameters. LexA also improves knowledge acquisition on WikiDYK (33.63% vs. 25.64% for LoRA) and achieves comparable or better performance on downstream tasks. Scaling the CPU-resident bank from 16K to 256K entries maintains nearly constant training throughput with modest GPU memory growth. Code is available at https://github.com/woominsong/LexA.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.45385v1](http://arxiv.org/abs/2612.45385v1)

---

### [[ArXiv] Constant Share: Compute-Optimal Recursive Self-Improvement](http://arxiv.org/abs/2612.45343v1)
**Öne Çıkanlar:**
  - [ArXiv] Constant Share: Compute-Optimal Recursive Self-Improvement: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Self-improving AI systems rewrite their own prompts, code and agents, yet there is no principled answer to when to stop improving and start deployment. Both draw on one total budget of model calls. Across hundreds of logged runs of prompt optimizers, GEPA and HyperAgents, running self-improvement to completion (the full-run baseline) can yield fewer correct answers than the no-improvement baseline. Many loops stop when progress stalls, yet stalled runs gain as much in the next round as runs that just improved. We prove that if versions, the initial one included, arrive in random order, waiting for improvements cannot beat the best fixed number of candidates (proposed rewrites). The best share of calls for improvement is set by the elasticity of accuracy (its percentage gain per 1\% more checks). Given only a range of elasticities, no rule that sees only its own run beats one constant share in the worst case, even if it sees the exact accuracy at every step. Our \emph{constant-share rule} stops improving once 4\% of all calls are spent, without observing scores. With its share set on separate runs and all calls priced alike, its average number of correct answers stays within 1\% of that of the best single share in hindsight at all six total budgets tested, and it beats the no-improvement and full-run baselines and stall-based rules, and both baselines again on new models with longer runs.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.45343v1](http://arxiv.org/abs/2612.45343v1)

---

### [[ArXiv] Look Ahead Together, Act Locally: Learning a Shared Predictive Brain for Multi-Robot Manipulation](http://arxiv.org/abs/2612.45387v1)
**Öne Çıkanlar:**
  - [ArXiv] Look Ahead Together, Act Locally: Learning a Shared Predictive Brain for Multi-Robot Manipulation: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Multi-robot manipulation requires robots to coordinate their actions while reliably performing their individual operations. Existing approaches often face a trade-off between decentralized policies that preserve per-robot controllers but lack global coordination context, and centralized policies that model team interactions but tightly couple coordination with joint action generation. In this paper, we introduce a multi-robot manipulation framework built on the principle of Look Ahead Together, Act Locally. Our method separates coordination from control through a shared predictive Brain and individual Action Experts. Given all robots' observations and a language instruction, the Brain learns a shared prediction of the collaborative future through alignment with future multi-view 3D features, and derives corresponding guidance for each Action Expert. The frozen Brain then guides independently adapted single-robot policies, enabling coordinated action while preserving their modularity. Experiments on RoboFactory and bimanual tasks in RoboTwin 2.0 demonstrate 86.8% and 73.5% average success rates, respectively, consistently outperforming decentralized and centralized baselines while preserving a modular interface that enables individual experts to be replaced without retraining the Brain or other controllers.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.45387v1](http://arxiv.org/abs/2612.45387v1)

---

### [[ArXiv] DSparse: Long-Context KV Retrieval for Parallel Speculative Decoding](http://arxiv.org/abs/2612.45354v1)
**Öne Çıkanlar:**
  - [ArXiv] DSparse: Long-Context KV Retrieval for Parallel Speculative Decoding: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Parallel speculative drafters condition on target hidden states to propose multiple tokens in a single forward pass. As sequences grow longer, caching and attending to the full history of hidden states becomes increasingly expensive. Restricting the drafter to a local window bounds both costs but can exclude earlier passages that recur later in generation. We show that a small subset of target attention heads preferentially attends to positions whose subsequent tokens match the upcoming continuation. This signal is available before drafting begins. Building on this observation, we introduce DSparse, a parallel speculative drafter that augments local hidden-state conditioning with sparse retrieval from the target model's existing key-value (KV) cache. Four attention heads selected offline locate contiguous KV spans. DSparse aligns the rotary positions of the retrieved keys with the upcoming draft slots, allowing each draft layer to attend jointly to its local context and at most 32 retrieved entries per round. Across three target models, DSparse improves greedy mean acceptance length over DFlash 2 by 14.9%-21.2% and single-request decode speedup by 11.5%-19.2%, averaged over six long-context and agentic benchmarks. Our analysis on Qwen3.5-9B shows that accuracy improves most when matching continuations occur exclusively beyond the local window.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.45354v1](http://arxiv.org/abs/2612.45354v1)

---

### [[ArXiv] Beyond Benchmark Scores: A Paired Audit of Acceptance and Correctness After Fine-Tuning Small Language Models](http://arxiv.org/abs/2612.45380v1)
**Öne Çıkanlar:**
  - [ArXiv] Beyond Benchmark Scores: A Paired Audit of Acceptance and Correctness After Fine-Tuning Small Language Models: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Fine-tuning can raise a benchmark score while lowering answer accuracy: on GSM8K, supervised fine-tuning (SFT) of Gemma 2 2B raises joint success, the share of responses that the evaluator both accepts and marks correct, by 9.11 percentage points, yet lowers extracted-answer accuracy by 10.89 points on the same questions. We introduce the Paired Acceptance-Correctness Audit (PACA), which pairs responses before and after SFT and tracks acceptance and correctness separately. Auditing 15 checkpoints (270M-8B) on three English benchmarks with 300 questions, and five of them on 600 further questions, we find that most of the measured gain is acceptance, which rises by 38.37 points against 7.84 for accuracy. Because part of the newly accepted output is wrong, accepted errors rise by 23.17 points. Net gains also hide previously correct answers that become incorrect, and the choice of metric can change the verdict on SFT. When five checkpoints are rerun with longer generation limits on two benchmarks, the rise in accepted errors is stable, but the pooled accuracy change turns from positive to negative; training on permuted labels leaves the acceptance gain intact but not the accuracy gain. We recommend reporting acceptance, correctness, and paired transitions together.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.45380v1](http://arxiv.org/abs/2612.45380v1)


---

## 🛠️ Araçlar, Modeller ve Açık Kaynak (Tooling, Frameworks & Releases)
_Bugün öne çıkan araç/model sürümü bulunmamaktadır._

---

## 📚 Kaynak Rehberi ve Orijinal Bağlantılar
| # | Başlık | Kaynak | Doğrudan Link |
|---|---|---|---|
| 1 | Pekiştirmeli Öğrenmenin Şifresi Çözüldü: LLM Kontrol Noktaları Gerçekte Hangi Davranışların Ödüllendirildiğini Ortaya Çıkarıyor | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.45376v1) |
| 2 | [ArXiv] Molecular Dynamics with Universal Hamiltonian Flow Maps Across Chemical Space | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.45361v1) |
| 3 | [ArXiv] Reelvolve: Recursively Self-Evolving Code-Video Agents | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.45391v1) |
| 4 | [ArXiv] LexA: Scaling Language Model Adaptation Beyond GPU Memory | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.45385v1) |
| 5 | [ArXiv] Constant Share: Compute-Optimal Recursive Self-Improvement | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.45343v1) |
| 6 | [ArXiv] Look Ahead Together, Act Locally: Learning a Shared Predictive Brain for Multi-Robot Manipulation | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.45387v1) |
| 7 | [ArXiv] DSparse: Long-Context KV Retrieval for Parallel Speculative Decoding | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.45354v1) |
| 8 | [ArXiv] Beyond Benchmark Scores: A Paired Audit of Acceptance and Correctness After Fine-Tuning Small Language Models | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.45380v1) |

---
*Bu rapor LangGraph ve AI Multi-Agent StateGraph mimarisi ile her sabah otomatik olarak üretilmektedir.*
