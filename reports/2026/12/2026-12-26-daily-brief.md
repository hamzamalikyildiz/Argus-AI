# 🤖 Yapay Zeka Günlük İstihbarat Bülteni — 2026-12-26

> 📅 **Tarih:** 2026-12-26 | 🌐 **Dil:** Türkçe | ⚡ **Durum:** Otomatik Raporlandı

## ⚡ Yönetici Özeti (TL;DR)
- **Kontrollü Deneylerde Dünya Eylem Modelleri (WAM), Görsel-Dil-Eylem (VLA) Mimarilerini Geride Bıraktı**: Benzer ölçekteki önceden eğitilmiş omurgalar (Wan2.2-TI2V-5B + dondurulmuş UMT5-XXL karşısında Qwen3-VL-8B) ve özdeş 638M parametreli akış eşleme (flow-matching) eylem uzmanı ile yapılan kontrollü kıyaslamada W-WAM, 114 görevin 62'sini kazanmış ve 20'sinde berabere kalmıştır.
- **[ArXiv] RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents**: [ArXiv] RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents: Gelişme detayları inceleniyor.
- **[ArXiv] Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure**: [ArXiv] Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure: Gelişme detayları inceleniyor.

---

## 🔬 Araştırma ve Çığır Açan Gelişmeler (Research & Breakthroughs)
### [Kontrollü Deneylerde Dünya Eylem Modelleri (WAM), Görsel-Dil-Eylem (VLA) Mimarilerini Geride Bıraktı](http://arxiv.org/abs/2612.41454v1)
**Öne Çıkanlar:**
  - Benzer ölçekteki önceden eğitilmiş omurgalar (Wan2.2-TI2V-5B + dondurulmuş UMT5-XXL karşısında Qwen3-VL-8B) ve özdeş 638M parametreli akış eşleme (flow-matching) eylem uzmanı ile yapılan kontrollü kıyaslamada W-WAM, 114 görevin 62'sini kazanmış ve 20'sinde berabere kalmıştır.
  - Bozucu etkenler altında W-WAM dayanıklılığı belirgin şekilde artmaktadır: LIBERO-Pro üzerinde başarı farkı 9,08 yüzde puanına ulaşmış, çeldiricili 4 gerçek dünya görevinde ise W-WAM %40 başarı elde ederken Q-VLA %26,67'de kalmıştır.
  - Veri hacmi arttıkça fark açılmaktadır; RoboCasa üzerinde gösterim verisi iki katına çıkarıldığında W-WAM başarısı %60,25'ten %64,92'ye yükselirken, Q-VLA performansı %57,25'ten %51,50'ye gerilemiştir.
  - Performans üstünlüğünün temel etkeni video denetimidir; video denetimi başarı oranını 10,65-16,00 puan yukarı taşımış, bu denetim devre dışı bırakıldığında W-WAM tüm senaryolarda Q-VLA'nın gerisine düşmüştür.

**Teknik Derinlik & Mimari:**
Çalışma, VLA ve WAM arasındaki mimari farkları adil bir zeminde izole etmek için Q-VLA (Qwen3-VL-8B tabanlı) ve W-WAM (Wan2.2-TI2V-5B ve dondurulmuş 5.7B UMT5-XXL metin kodlayıcısı tabanlı) modellerini aynı robot gösterimleri ve eğitim çizelgeleriyle eğitmiştir. Her iki model de bağımsız eğitilen 638 milyon parametreli özdeş akış eşleme (flow-matching) eylem uzmanına bağlanmıştır. Fast-WAM yaklaşımı benimsenerek gelecek karelerin tahmini yalnızca eğitim aşamasında bir denetim sinyali (video supervision) olarak kullanılmış; çıkarım (inference) anında ise ek bir video üretim gecikmesi yaratılmadan mevcut gözlemden doğrudan eylem üretimi sağlanmıştır. Ayrıca eylem uzmanının hem eğitim hem de çıkarım sırasında gelecekteki video belirteçlerine (video tokens) dikkat mekanizmasıyla erişmesine izin verilmesi, temel W-WAM modeline kıyasla ek 0,50 ila 4,67 puanlık başarım artışı sağlamıştır.

**Sektörel Etki & Anlamı:**
Robotik temelli yapay zekada video üretkenlik omurgalarının (dünya modelleri), saf çok modlu görsel-dil modellerine (VLA) kıyasla zamansal dinamikleri ve fiziksel etkileşimleri modellemede daha üstün bir temsil gücü sunduğu ampirik olarak kanıtlanmıştır. Fast-WAM metodolojisi sayesinde video modellerinin getirdiği yüksek çıkarım hesaplama maliyeti bertaraf edilerek, gerçek zamanlı robotik kontrol için çıkarım hızından ödün vermeden dünya modellerinin genelleme ve gürültü direnci avantajları elde edilebilmektedir. Araştırmanın kod tabanı açık kaynak olarak topluluğa sunulmuştur.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.41454v1](http://arxiv.org/abs/2612.41454v1)

---

### [[ArXiv] RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents](http://arxiv.org/abs/2612.41437v1)
**Öne Çıkanlar:**
  - [ArXiv] RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Recent advances in robot-use agents (RUAs) show that vision-language models can learn manipulation via online reinforcement learning (RL) without costly teacher demonstrations. Yet scaling tasks within a single simulator still shares one physical model; training across simulators introduces variations in appearance, dynamics, and embodiment that complicate exploration and training, but can improve generalization. We introduce RUA-R1, a generalist RUA trained from Qwen3.8-27B via online RL alone across 13,890 scenarios spanning seven simulators, five physics engines, and ten robot embodiments. To support learning at this scale, RUA-Harness enables cross-embodiment exploration through 3D geometric perception, action chunking, and a shared coordinate frame; RUA-Infra balances asynchronous rollouts despite a 20x episode-duration skew; and DAGPO (Decoupled Asynchronous Group Policy Optimization) pairs asynchronous optimization with a progressive frontier curriculum. Our central finding is that simulator diversity changes how physical generalization scales with experience. At a fixed update budget, training on more simulators improves sample efficiency and transfer. As interaction scales, uniform training in fixed domains plateaus, whereas pairing broader simulator and task coverage with frontier sampling sustains gains across unseen perturbations, simulators, and embodiments. Across LIBERO, LIBERO-PRO, RoboLab-120, and RoboTwin 2.0, RUA-R1 reaches 80.0% average success (+60.1 perc

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.41437v1](http://arxiv.org/abs/2612.41437v1)

---

### [[ArXiv] Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure](http://arxiv.org/abs/2612.41435v1)
**Öne Çıkanlar:**
  - [ArXiv] Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Hard research problems are solved over the long term. A question is posed, partial results accumulate over years, and the line of research ends only when the question is closed. Agents built on large language models can now prove research-level theorems, but one agent covers only a short part of such a line: its judgment degrades over a long session, and its work ends with the session. Here we present Ramulus, a multi-agent system for sustained research. Ramulus keeps each line of research in a tree of claims that an ordinary program maintains, so the research continues from one agent to the next and from one campaign to the next. Ramulus determined the worst-case stretch factor of planar Delaunay triangulations, a problem that had been open for nearly four decades. The best known bounds were 1.5932 from below and 1.5949 from above. Ramulus proved in two different ways that the value is exactly 1.5934986... The first proof took two campaigns: one found a candidate for the exact value, together with constructions that approach it from below, and the next started from its claims and proved the value. The second proof works directly on the triangulations, without the chains of disks through which the best bounds had been proved since 2011. We have checked both proofs, and their numerical steps are verified with interval arithmetic. Ramulus also starts lines of research. From one paragraph that describes a topic, it poses research questions and assesses the impact, novelty and fe

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.41435v1](http://arxiv.org/abs/2612.41435v1)

---

### [[ArXiv] Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning](http://arxiv.org/abs/2612.41432v1)
**Öne Çıkanlar:**
  - [ArXiv] Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Large language models (LLMs) can explain an algorithm far better than they can execute it themselves in text. Instead, we ask the LLM to write a single step of the algorithm into the weights of a block, and a looped transformer repeats the block as many times as the input needs. We call this looped weight-space programming. On Maze-Hard, a written transformer with 20K weights solves 100% of the test mazes, yet gradient descent on the same architecture solves 0%. Even with a 16x wider variant, trained with more computation than the strongest trained baselines, it still solves 0%. Because the loop repeats a single deterministic step, the written weights generalize far beyond the sizes they were checked on, up to a 100,000 x 100,000 maze. The same recipe carries to eight more benchmarks, where the written transformers reach 100% for only 1 to 37 US dollars in tokens each. We hope this work will encourage the use of written transformers as known solutions for testing optimization and interpretability methods. Code and weights are available at https://github.com/mbzuai-oryx/LoopedWSP.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.41432v1](http://arxiv.org/abs/2612.41432v1)

---

### [[ArXiv] WorldShop: Training-Free Scene Editing for Interactive World Models](http://arxiv.org/abs/2612.41455v1)
**Öne Çıkanlar:**
  - [ArXiv] WorldShop: Training-Free Scene Editing for Interactive World Models: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Autoregressive world models turn a single reference image into an explorable environment, generating unseen content chunk by chunk as the user navigates. However, while these models allow users to control how a world is explored, revising content that has already been generated remains challenging. Existing approaches either require specialized training or rely on offline editing pipelines that disrupt interactive generation. We introduce WorldShop, a training-free framework for in-rollout world editing, enabling persistent modifications to previously generated content during ongoing exploration. Our key insight is to treat the model's context memory as the editing interface. WorldShop projects overlapping memory observations into a unified panorama, applies the requested edit, and synchronizes the changes across the stored latent history. The updated memory then guides subsequent generations through the model's existing autoregressive retrieval mechanism, allowing edits to persist across camera motion and revisits. Without requiring additional training or architectural modifications, WorldShop supports object replacement, insertion, removal, and restyling guided by text or reference images. Experiments demonstrate substantial improvements over existing baselines, achieving 97.0% local and 99.0% global edit success, compared with 80.0% and 38.0% for the strongest baseline, respectively.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.41455v1](http://arxiv.org/abs/2612.41455v1)

---

### [[ArXiv] Strongly Language-Centric Causal World Models](http://arxiv.org/abs/2612.41447v1)
**Öne Çıkanlar:**
  - [ArXiv] Strongly Language-Centric Causal World Models: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
World models predict how a scene progresses given actions, instructions, or goals. Much of this progression can be effectively modeled in text, yet today's video world models mostly use language as a shallow prompt or a plan written once per clip. We define language centricity along two dimensions: language granularity, measured by text tokens per frame and text update frequency, and language integration, how closely the language model and video generator work together. Arguing that language is a more effective way than pixels for a world model to handle cause and effect, we push language centricity along both dimensions: every few frames, a language model generates the next dense state, a fine-grained description that tries to capture as much as possible, and a flow-matching video generator acts only as a renderer for whatever the text leaves out. The two share attention over the interleaved history and are trained jointly, narrowing the information gap between text and video. We evaluate on the two central challenges of world models, rollout stability (drifting) and memory, and find that this strongly language-centric design greatly improves both.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.41447v1](http://arxiv.org/abs/2612.41447v1)

---

### [[ArXiv] RSIBench: Can AI Agents Improve Their Own Harnesses?](http://arxiv.org/abs/2612.41450v1)
**Öne Çıkanlar:**
  - [ArXiv] RSIBench: Can AI Agents Improve Their Own Harnesses?: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Recursive self-improvement (RSI) rests on a simple loop: an AI system improves itself, and each updated version repeats the process. As agent harnesses increasingly shape how language models use context, tools, and feedback, evolving those harnesses offers a plausible near-term way to realize this loop. But can today's agents improve their own harnesses? Do these gains generalize to unseen tasks? Which harness changes help? To answer these questions, we introduce RSIBench, a benchmark that tests whether agents can improve their own harnesses. At each round, an agent uses task trajectories to revise its open-source Pi harness, while the model weights remain fixed. If a harness revision improves performance on training tasks, it replaces the current harness. The agent then uses the revised harness to solve tasks and propose the next revision. Unlike most prior work, we evaluate the final harness on held-out tasks. We evaluate seven models on 100 tasks across Terminal, Environment Learning, Software Engineering, and Science. We define RSI lift as the final harness's held-out score minus the initial harness's held-out score. Claude Opus 5 achieves an RSI lift of +8.33 percentage points (pp) across all held-out tasks. However, for GPT-5.5, the overall gain is small (+0.55 pp) and uneven: it improves on Science training tasks but loses 8.33 pp on held-out tasks, and cross-domain transfer varies across source-target pairs, underscoring the importance of evaluating RSI on held-out ta

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.41450v1](http://arxiv.org/abs/2612.41450v1)

---

### [[ArXiv] Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses](http://arxiv.org/abs/2612.41397v1)
**Öne Çıkanlar:**
  - [ArXiv] Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
A pluggable LLM agent harness extends its capabilities with third-party components from different carriers, namely skills, memory, and MCP tools. Prior work has proposed defenses for such components, but most apply to a single carrier. In this paper, we reveal cross-carrier composition attacks, a new class of threats in which two modified components from different carriers each pass their own security review and cause no violation individually, yet violate a security boundary when used together in a single task. To study this attack surface systematically, we specify the threat model and build CrossCraft, an automated red-teaming framework. CrossCraft decomposes a target violation into complementary parts and embeds them in existing components from two different carriers. It further maintains a generation memory that accumulates validation feedback to guide later attempts. Across all three carrier pairings, the attacks constructed by CrossCraft succeed in 50.8% of the runs on a held-out model, both components of every pair evade the state-of-the-art detectors for their carriers, and the completion rate of the modified components on their original tasks drops by only 2.8% in absolute terms. We therefore call on the community to recognize this emerging attack surface and develop defenses against harmful interactions across carriers.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.41397v1](http://arxiv.org/abs/2612.41397v1)


---

## 🛠️ Araçlar, Modeller ve Açık Kaynak (Tooling, Frameworks & Releases)
_Bugün öne çıkan araç/model sürümü bulunmamaktadır._

---

## 📚 Kaynak Rehberi ve Orijinal Bağlantılar
| # | Başlık | Kaynak | Doğrudan Link |
|---|---|---|---|
| 1 | Kontrollü Deneylerde Dünya Eylem Modelleri (WAM), Görsel-Dil-Eylem (VLA) Mimarilerini Geride Bıraktı | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.41454v1) |
| 2 | [ArXiv] RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.41437v1) |
| 3 | [ArXiv] Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.41435v1) |
| 4 | [ArXiv] Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.41432v1) |
| 5 | [ArXiv] WorldShop: Training-Free Scene Editing for Interactive World Models | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.41455v1) |
| 6 | [ArXiv] Strongly Language-Centric Causal World Models | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.41447v1) |
| 7 | [ArXiv] RSIBench: Can AI Agents Improve Their Own Harnesses? | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.41450v1) |
| 8 | [ArXiv] Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.41397v1) |

---
*Bu rapor LangGraph ve AI Multi-Agent StateGraph mimarisi ile her sabah otomatik olarak üretilmektedir.*
