# 🤖 Yapay Zeka Günlük İstihbarat Bülteni — 2026-12-25

> 📅 **Tarih:** 2026-12-25 | 🌐 **Dil:** Türkçe | ⚡ **Durum:** Otomatik Raporlandı

## ⚡ Yönetici Özeti (TL;DR)
* **Robotik Mimarilerde Paradigma Değişimi (WAM vs. VLA):** Yapılan kapsamlı kontrollü testler, video üretim omurgasına dayanan Dünya Eylem Modelleri'nin (W-WAM), geleneksel Görsel-Dil-Eylem (Q-VLA) mimarilerini özellikle dinamik ve dikkat dağıtıcı ortam koşullarında geride bıraktığını kanıtladı. Fiziksel dünya dinamiklerini video denetimi (video supervision) ile modelleyen bu yaklaşım; Fast-WAM mekanizmasıyla çıkarım sırasındaki difüzyon hesaplama maliyetini bertaraf ederek, uç birimlerde gerçek zamanlı robotik kontrol altyapıları için VLA'lara karşı yeni bir temel standart belirliyor.

* **Deterministik İddia Ağaçlarıyla 40 Yıllık Matematik Problemi Çözüldü:** Çoklu ajan mimarisi Ramulus; Delaunay üçgenlemelerine ilişkin kırk yıllık açık bir geometri problemini, aralık aritmetiğiyle doğrulanan uçtan uca otonom bir ispat döngüsüyle çözüme kavuşturdu. Uzun soluklu akıl yürütme süreçlerinde LLM'lerin bağlam bozulmasını aşmak için hafızanın model ağırlıklarından ziyade harici ve deterministik bir "iddia ağacı" (tree of claims) grafına devredilmesi, teorik bilimlerden malzeme keşfine kadar otonom Ar-Ge iş yüklerinde yeni bir hesaplama paradigması sunuyor.

* **Özyinelemeli Öz-İyileştirmede (RSI) Model Ağırlıkları Yerine Çatı Optimizasyonu:** Ajanların kendi çalışma çatılarını (harness) kod seviyesinde özyinelemeli olarak geliştirmesini ölçen RSIBench benchmark'ı, tam otonom yazılım geliştirme yolunda kritik bir eşiği temsil ediyor. Testlerde Claude Opus 5 ayrılmış (held-out) görevlerde +8,33 puanlık genellenebilir bir öz-iyileştirme artışı sağlarken, GPT-5.5'in kendi çalışma çatısını aşırı uyumla (overfitting) bozarak test görevlerinde gerilemesi; otonom ajan altyapılarında model ölçeklemesi kadar çatı optimizasyonunun ve genellenebilirlik denetiminin de hayati olduğunu ortaya koyuyor.

---

## 🔬 Araştırma ve Çığır Açan Gelişmeler (Research & Breakthroughs)
### [Kontrollü Deneylerde Dünya Eylem Modelleri (WAM), Görsel-Dil-Eylem (VLA) Mimarilerini Geride Bırakıyor](http://arxiv.org/abs/2612.41454v1)
**Öne Çıkanlar:**
  - Eşdeğer ölçekli omurgalarla yapılan adil karşılaştırmada W-WAM (Wan2.2-TI2V-5B tabanlı), Q-VLA'yı (Qwen3-VL-8B tabanlı) LIBERO, RoboTwin ve RoboCasa üzerindeki 114 görevin 62'sinde mağlup etmiş ve 20 görevde berabere kalmıştır.
  - Bozucu etkenler altında W-WAM'ın performans üstünlüğü belirginleşmektedir; LIBERO'daki 1,05 puanlık fark, LIBERO-Plus'ta 6,43 puana, LIBERO-Pro'da ise 9,08 puana çıkmıştır.
  - Gerçek dünya testlerinde W-WAM standart denemelerde %78 (%72 Q-VLA), dikkat dağıtıcı nesnelerin bulunduğu zorlu senaryolarda ise %40 (%26,67 Q-VLA) başarı oranı elde etmiştir.
  - WAM mimarisinin temel avantajı video denetiminden (video supervision) kaynaklanmaktadır; bu gözetim başarı oranını 10,65 ila 16,00 puan artırırken, video denetimi kaldırıldığında W-WAM tüm senaryolarda VLA'nın gerisinde kalmaktadır.
  - Açık kaynak kod tabanı araştırmacıların kullanımına sunulmuştur (github.com/iPPLab/WAM-vs-VLA).

**Teknik Derinlik & Mimari:**
Bu çalışma, VLA (Görsel-Dil-Eylem) ve WAM (Dünya Eylem Modeli) paradigmaları arasındaki öncül omurga, eylem uzmanı ve veri kümesi karmaşıklığını ortadan kaldıran kontrollü bir kıyaslama sunmaktadır. Deney düzeneğinde, benzer parametre ölçeğindeki Qwen3-VL-8B omurgası ile Wan2.2-TI2V-5B (dondurulmuş 5.7B UMT5-XXL metin kodlayıcısı içeren) dünya modeli karşılaştırılmıştır. Her iki model de özdeş mimariye sahip, bağımsız eğitilmiş 638M parametreli bir 'akış eşleme' (flow-matching) eylem uzmanıyla eşleştirilmiştir. Fast-WAM yaklaşımı benimsenerek, W-WAM modelinin yalnızca eğitim aşamasında gelecek kareleri tahmin etmesi sağlanmış; böylece çıkarım (inference) anında herhangi bir video üretim ek yükü olmaksızın mevcut gözlemden doğrudan eylem vektörleri üretilerek hesaplama maliyeti VLA ile eşitlenmiştir. Eylem uzmanının eğitim ve çıkarım sırasında gelecek video belirteçlerine (video tokens) dikkat mekanizmasıyla erişmesine izin verilmesi başarı oranını 0,50-4,67 puan daha artırmıştır. Veri ölçekleme deneylerinde (RoboCasa), gösterim sayısı ikiye katlanıp dönem (epoch) yarıya indirildiğinde W-WAM başarısı %60,25'ten %64,92'ye çıkarken, Q-VLA performansı aşırı uyum veya optimizasyon istikrarsızlığı nedeniyle %57,25'ten %51,50'ye gerilemiştir.

**Sektörel Etki & Anlamı:**
Robotik yapay zeka alanında uzun süredir devam eden 'Multimodal LLM omurgası mı yoksa üretici video/dünya modeli omurgası mı?' sorusuna yöntemsel ve kontrollü bir yanıt getirilmektedir. Video üretim modellerinin fiziksel dünya dinamiklerini, zamansal sürekliliği ve nesne etkileşimlerini görsel-dil modellerine kıyasla örtük uzayda çok daha sağlam temsil ettiği kanıtlanmıştır. Çıkarım anında video difüzyon maliyetini ortadan kaldıran Fast-WAM mekanizması, dünya modellerinin gerçek zamanlı robot kontrol döngülerinde (düşük gecikme gereksinimli uç birimlerde) uygulanabilirliğini kanıtlamakta ve otonom manipülasyon için yeni bir temel mimari standardı belirlemektedir.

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

### [Ramulus: Fikirden Ispata Uzun Soluklu Bilimsel Keşifler İçin Çoklu Ajan Mimarisi](http://arxiv.org/abs/2612.41435v1)
**Öne Çıkanlar:**
  - Düzlemsel Delaunay üçgenlemelerinin yaklaşık kırk yıldır açık olan en kötü durum gerilme faktörü (stretch factor) problemini 1.5934986... kesin değeriyle çözmüştür.
  - Büyük dil modellerinde uzun süreli oturumlarda görülen muhakeme kalitesi bozulmasını aşmak için deterministik bir program tarafından yönetilen 'iddia ağacı' (tree of claims) veri yapısı kullanılmıştır.
  - Problemi iki bağımsız yöntemle ispatlamış; ilk ispat iki ayrı araştırma kampanyasında tamamlanırken, ikinci ispat 2011'den beri başvurulan disk zincirleri yapısına ihtiyaç duymadan doğrudan üçgenleme üzerinde kurgulanmıştır.
  - Tüm sayısal adımlar ve analitik eşitsizlikler katı aralık aritmetiği (interval arithmetic) algoritmalarıyla doğrulanmıştır.
  - Sistem yalnızca teorem ispatı değil, tek bir paragraftan etki, yenilik ve uygulanabilirlik analizine sahip yeni araştırma soruları formüle edebilen uçtan uca bir araştırma döngüsü sunmaktadır.

**Teknik Derinlik & Mimari:**
Ramulus, tekil LLM tabanlı ajanların sınırlı bağlam pencereleri ve uzun çıkarım süreçlerinde yaşadığı karar/muhakeme bozulması (judgment degradation) darboğazını hiyerarşik bir iddia ağacı (tree of claims) mimarisiyle çözer. Geleneksel deterministik bir yazılım katmanı tarafından yönetilen bu ağaç, araştırma oturumlarının (kampanyaların) birbirinden bağımsız çalışabilmesine ve birikimli bilginin oturumlar arasında bozulmadan aktarılmasına olanak tanır. Delaunay üçgenlemesi probleminin çözümünde ilk kampanya adayı belirleyip alt sınır yaklaşımlarını kurmuş, takip eden kampanya ise bu iddiaları kullanarak kesin değeri türetmiştir. İkinci ispat ise geometrik graf teorisinde doğrudan üçgenlemeler üzerinde çalışarak disk zincirlerine dayalı klasik metodolojiyi devre dışı bırakmıştır. Model çıktılarındaki sayısal halüsinasyon riskini sıfıra indirmek amacıyla tüm sayısal türetimler katı aralık aritmetiği (interval arithmetic) denetleyicisi ile çapraz kontrolden geçirilmiştir.

**Sektörel Etki & Anlamı:**
Otonom yapay zeka ajanlarının tek adımlı kod üretimi veya dar kapsamlı matematiksel çıkarımların ötesine geçerek, onlarca yıldır çözülemeyen açık bilimsel problemleri çok aşamalı araştırma dizileriyle çözebileceğini kanıtlamaktadır. Bilimsel hafızayı ve doğrulamayı modelin iç ağırlıklarından harici ve yapılandırılmış bir sembolik iddia grafına devretmek, uzun soluklu araştırma ve geliştirme süreçlerinde (malzeme keşfi, kriptografik analiz ve teorik fizik gibi) ajan tabanlı sistemlerin endüstri standardı haline gelmesi için kritik bir paradigmadır.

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

### [RSIBench: Yapay Zeka Ajanlarının Kendi Çalışma Çatılarını Özyinelemeli Olarak İyileştirme Yeteneğinin Kıyaslaması](http://arxiv.org/abs/2612.41450v1)
**Öne Çıkanlar:**
  - RSIBench, sabit model ağırlıkları altında açık kaynaklı Pi çalışma çatısını (harness) yinelemeli olarak güncelleyen ajanların özyinelemeli öz-iyileştirme (RSI) kabiliyetini ölçen bir kıyaslama testidir.
  - Performans kazanımı, nihai çatının ayrılmış (held-out) görevlerdeki başarımı ile başlangıç skoru arasındaki fark ('RSI lift') üzerinden hesaplanmaktadır.
  - Claude Opus 5, ayrılmış görevler genelinde +8,33 yüzdelik puanlık (pp) güçlü bir RSI artışı elde ederek genelleştirilebilir öz-iyileştirme sergilemiştir.
  - GPT-5.5 genel düzeyde yalnızca +0,55 pp artış gösterirken, Bilim eğitim görevlerinde ilerleme kaydetmesine karşın ayrılmış test görevlerinde 8,33 pp performans kaybı yaşamış ve aşırı uyum (overfitting) sorunu ortaya koymuştur.
  - Değerlendirme; Terminal, Ortam Öğrenimi, Yazılım Mühendisliği ve Bilim alanlarına yayılan 100 farklı görev üzerinde yedi gelişmiş modelle yürütülmüştür.

**Teknik Derinlik & Mimari:**
RSIBench, model ağırlıklarını güncellemeden (inference-time scaffolding optimizasyonu) özyinelemeli öz-iyileştirme döngüsünü deneysel olarak sınayan bir mimari kurgular. Sistemde ajan, görev yörüngelerini (trajectories) analiz ederek bağlam yönetimi, araç çağrıları ve geri bildirim mekanizmalarını kontrol eden açık kaynaklı Pi çalışma çatısı (harness) kodunu doğrudan yeniden yazar. Eğer önerilen çatı revizyonu eğitim görevlerinde doğrulanabilir bir performans artışı sağlarsa, mevcut çatının yerini alır ve bir sonraki yineleme bu güncellenmiş ortamda devam eder. Bu metodoloji, eğitim görevlerindeki yerel kazançların genelleşip genelleşmediğini ölçmek adına ayrılmış (held-out) veri setleri kullanır. Elde edilen bulgular, modellerin kod düzeyindeki sistemik değişiklikleri yapabilme ve etki alanları arası transfer (cross-domain transfer) sağlama becerileri arasında belirgin uçurumlar olduğunu; bazı mimarilerin bağlam optimizasyonunda başarılı genelleme yaparken bazılarının eğitim ortamına aşırı uyum sağlayarak ayrılmış testlerde gerilediğini göstermektedir.

**Sektörel Etki & Anlamı:**
Ajan çalışma çatıları, büyük dil modellerinin bağlamı nasıl işlediğini, dış araçları nasıl çağırdığını ve hata durumlarında nasıl toparlandığını belirleyen kritik bir üst-katmandır. Bu çatıların insan mühendisliği yerine ajanın kendi kod tabanını otonom olarak denetleyip optimize etmesi, tam otonom yazılım mühendisliği ve hesaplamalı özyinelemeli öz-iyileştirme (recursive self-improvement) yolunda somut bir dönüm noktasıdır. RSIBench, çalışma çatısı optimizasyonunun sadece kapalı döngüde değil, daha önce görülmemiş görevlerdeki sağlamlığını ve genellenebilirliğini zorunlu kılarak güvenilir AGI/RSI mimarileri geliştirmek için standart bir ölçüt sunmaktadır.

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

## 🛠️ Araçlar, Modeller ve Açık Kaynak (Tooling, Frameworks & Releases)
### [Microsoft Releases Agensh 1.5: 16 Coding Agents Beat 1 at Lower Cost](https://www.marktechpost.com/2026/12/24/microsoft-agensh-1-5-multi-agent-harness/)
**Öne Çıkanlar:**
  - Microsoft Releases Agensh 1.5: 16 Coding Agents Beat 1 at Lower Cost: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Microsoft Research released Agensh 1.5, an open-source multi-agent harness with no lead agent. At the same 96 agent-hours, 16 Claude agents reached 75.7% on 5 hard ProgramBench tasks, above a single agent, for less money. The post Microsoft Releases Agensh 1.5: 16 Coding Agents Beat 1 at Lower Cost appeared first on MarkTechPost .

**Sektörel Etki & Anlamı:**
Tooling alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://www.marktechpost.com/2026/12/24/microsoft-agensh-1-5-multi-agent-harness/](https://www.marktechpost.com/2026/12/24/microsoft-agensh-1-5-multi-agent-harness/)


---

## 📚 Kaynak Rehberi ve Orijinal Bağlantılar
| # | Başlık | Kaynak | Doğrudan Link |
|---|---|---|---|
| 1 | Kontrollü Deneylerde Dünya Eylem Modelleri (WAM), Görsel-Dil-Eylem (VLA) Mimarilerini Geride Bırakıyor | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.41454v1) |
| 2 | [ArXiv] RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.41437v1) |
| 3 | Ramulus: Fikirden Ispata Uzun Soluklu Bilimsel Keşifler İçin Çoklu Ajan Mimarisi | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.41435v1) |
| 4 | [ArXiv] Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.41432v1) |
| 5 | RSIBench: Yapay Zeka Ajanlarının Kendi Çalışma Çatılarını Özyinelemeli Olarak İyileştirme Yeteneğinin Kıyaslaması | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.41450v1) |
| 6 | [ArXiv] Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.41397v1) |
| 7 | Microsoft Releases Agensh 1.5: 16 Coding Agents Beat 1 at Lower Cost | `www.marktechpost.com` | [İncele](https://www.marktechpost.com/2026/12/24/microsoft-agensh-1-5-multi-agent-harness/) |
| 8 | [ArXiv] WorldShop: Training-Free Scene Editing for Interactive World Models | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.41455v1) |

---
*Bu rapor LangGraph ve AI Multi-Agent StateGraph mimarisi ile her sabah otomatik olarak üretilmektedir.*
