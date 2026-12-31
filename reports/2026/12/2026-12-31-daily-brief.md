# 🤖 Yapay Zeka Günlük İstihbarat Bülteni — 2026-12-31

> 📅 **Tarih:** 2026-12-31 | 🌐 **Dil:** Türkçe | ⚡ **Durum:** Otomatik Raporlandı

## ⚡ Yönetici Özeti (TL;DR)
- **Gürültülü Eşlik Öğrenimi İçin En Uygun Bellek Alt Sınırının İspatı**: Garg ve ekibinin (RANDOM 2021) gürültülü eşlik öğrenimi (LPN) için öne sürdüğü Omega(n^2/epsilon^2) bellek gereksinimi varsayımı matematiksel olarak kanıtlanmıştır.
- **Alibaba Qwen Releases Qwen-Audio-4 Live, ASR and TTS Voice Models**: Alibaba Qwen Releases Qwen-Audio-4 Live, ASR and TTS Voice Models: Gelişme detayları inceleniyor.
- **AnthroVLA: İnsansı Robotlar İçin İnsan Benzeri Tüm Vücut Zekası ve Kesintisiz Lokomanipülasyon Mimarisi**: İki Kademeli Hiyerarşi (S1/S0): Yüksek seviyeli Sistem 1 (S1) politikası 50.000 saatlik birinci şahıs videosu ile önceden eğitilerek yalnızca el ve ayak bileği pozlarını üretirken, 4.000 saatlik hareket verisiyle eğitilen Sistem 0 (S0) takipçisi tüm vücut kinematiğini tamamlamaktadır.

---

## 🔬 Araştırma ve Çığır Açan Gelişmeler (Research & Breakthroughs)
### [Gürültülü Eşlik Öğrenimi İçin En Uygun Bellek Alt Sınırının İspatı](http://arxiv.org/abs/2612.49123v1)
**Öne Çıkanlar:**
  - Garg ve ekibinin (RANDOM 2021) gürültülü eşlik öğrenimi (LPN) için öne sürdüğü Omega(n^2/epsilon^2) bellek gereksinimi varsayımı matematiksel olarak kanıtlanmıştır.
  - 0 < epsilon <= 1 aralığında, x vektörünü en az 2^(-n/200) olasılıkla geri getiren her algoritmanın Omega(n^2/epsilon^2) bit bellek veya 2^Omega(n) denklem gerektirdiği gösterilmiştir.
  - Elde edilen bellek alt sınırı, epsilon >= 2^(-n/201) şartını sağlayan tüm gürültü parametreleri için bir sabit katsayı farkıyla tamamen sıkıdır (tight).
  - Genel kavram sınıfları için önceki en iyi bellek sınırı olan Omega(kd/epsilon) değeri, en uygun seviye olan Omega((k+r)(d+r)/epsilon^2) veya 2^Omega(r) örnek gereksinimine yükseltilmiştir.
  - Elde edilen yöntem, gürültülü seyrek eşliklerin (sparse parity with noise) öğrenilmesinde logaritmik faktör hassasiyetinde sıkı bellek alt sınırı türetilmesini sağlamıştır.

**Teknik Derinlik & Mimari:**
Çalışma, akış (streaming) ortamında rastgele doğrusal denklemler üzerinden n boyutlu ikili bir vektörün çözüldüğü gürültülü eşlik öğrenimi (Learning Parity with Noise - LPN) problemini ele almaktadır. Her denklemin (1+epsilon)/2 olasılığıyla doğru olduğu bu senaryoda, Garg ve diğerlerinin ortaya koyduğu Omega(n^2/epsilon) alt sınırı ve bu sınırın karesel bir gürültü ölçeğine sahip olması gerektiği yönündeki varsayım doğrulanmıştır. Geliştirilen analitik yöntem yalnızca LPN ile sınırlı kalmayıp, kavramların sütunları ve sorgu örneklerinin satırları oluşturduğu +/-1 girdili genel kavram sınıfı matrislerine uygulanmıştır. Bir alt matrisin en az 2^(-k) satır ve 2^(-d) sütun kesrini içermesi durumunda girdilerin mutlak ortalamasının 2^(-r) ile sınırlandığı matris yapılarında, bellek alt sınırı Omega((k+r)(d+r)/epsilon^2) veya 2^Omega(r) örnek karmaşıklığı olarak türetilmiş ve bu sınırların genel matris uzayında en uygun (optimal) olduğu ispatlanmıştır.

**Sektörel Etki & Anlamı:**
Gürültülü Eşlik Öğrenimi (LPN), hesaplamalı öğrenme teorisi ve özellikle kuantum sonrası latis tabanlı modern kriptografinin temel güvenlik varsayımlarından biridir. Bellek ve örnek sayısı arasındaki ödünleşimi (memory-sample tradeoff) gürültü katsayısına bağlı olarak kesinleştiren bu sonuç, bellek kısıtlı algoritmaların veya donanımların gürültülü veriden öğrenme yaparken karşılaşacağı teorik fiziksel bariyerleri netleştirmekte ve açık bir matematiksel varsayımı kesin çözüme kavuşturmaktadır.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.49123v1](http://arxiv.org/abs/2612.49123v1)

---

### [AnthroVLA: İnsansı Robotlar İçin İnsan Benzeri Tüm Vücut Zekası ve Kesintisiz Lokomanipülasyon Mimarisi](http://arxiv.org/abs/2612.49157v1)
**Öne Çıkanlar:**
  - İki Kademeli Hiyerarşi (S1/S0): Yüksek seviyeli Sistem 1 (S1) politikası 50.000 saatlik birinci şahıs videosu ile önceden eğitilerek yalnızca el ve ayak bileği pozlarını üretirken, 4.000 saatlik hareket verisiyle eğitilen Sistem 0 (S0) takipçisi tüm vücut kinematiğini tamamlamaktadır.
  - Sabitlenmiş Gerçek Zamanlı Eylem Parçalama (A-RTC): Hareket halindeki robot gövdesi referans çerçevesinde üretilen eylem parçacıklarını duraksama olmadan birbirine bağlayan A-RTC tekniği, simülasyon ortamında standart yöntemlere kıyasla parça geçişlerindeki sıçramaları yaklaşık 10 kat azaltmaktadır.
  - Bacak Odometrisi Yeterliliği: Modelin konuşlandırılmasında milimetrik mutlak konumlandırma yerine eğitim ve çıkarım arasında göreceli tutarlılığın yeterli olduğu kanıtlanmış, pahalı harici algılayıcılar yerine yalnızca bacak odometrisi kullanılmıştır.
  - Fiziksel Robot Başarımı: Unitree G1 üzerinde yürütülen 4 lokomanipülasyon görevinde (görev başına 200 robot ve 1.000 insan gösterimiyle eğitilmiş) %82,5 ortalama başarı elde edilmiş ve insan teleoperasyonundan daha akıcı hareket dinamikleri sergilenmiştir.

**Teknik Derinlik & Mimari:**
AnthroVLA, insansı robotlarda lokomanipülasyon (yürüme ve eş zamanlı manipülasyon) sırasında karşılaşılan kesintili, sarsıntılı hareket ve yörünge sapması problemlerini çözmek amacıyla biyomekanik kısıtları ayrıştıran iki katmanlı bir kontrol mimarisi sunar. Yüksek seviyeli politika olan Sistem 1 (S1), çevreyle doğrudan temas kuran uç birimlere (el bilekleri ve ayak bilekleri) odaklanarak eylem uzayını radikal biçimde daraltır; bu politika 50.000 saatlik birinci şahıs insan videoları üzerinde önceden eğitilmiştir. Sistem 0 (S0) ise 4.000 saati aşkın insan hareket verisiyle eğitilmiş evrensel bir tüm vücut takipçisi (whole-body tracker) olarak işlev görür ve yüksek serbestlik dereceli kinematiği insan doğallığında çözer. Lokomasyon sırasında robotun referans çerçevesi sürekli yer değiştirdiğinden ötürü ortaya çıkan zamansal tutarsızlıklar, 'Anchored Real-Time Chunking' (A-RTC) algoritması ile giderilmiştir. A-RTC, her bir eylem parçacığını (action chunk) tahmin edildiği referans çerçevesine sabitler ve bir sonraki parçacığa geçişi robotu duraklatmadan dinamik olarak enterpole eder. Ayrıca sistem, global lokalizasyon doğruluğuna değil, eğitim ve çıkarım fazları arasındaki yerel odometri tutarlılığına dayandığı için sadece bacak kinematiğinden gelen odometri girdileriyle kararlı bir kapalı döngü kontrolü sağlayabilmektedir.

**Sektörel Etki & Anlamı:**
İnsansı robotların dinamik ortamlarda gerçek zamanlı görev icra edebilmesi için en büyük darboğaz, yürüme ile nesne manipülasyonunun birleştirildiği anlarda hareketlerin robotik, kesintili ve hesaplama gecikmelerine duyarlı olmasıdır. AnthroVLA, büyük ölçekli pasif insan videolarını düşük serbestlik dereceli temas noktası tahminleriyle robotik eyleme dönüştürerek veri verimliliğinde yeni bir standart belirlemektedir. Yalnızca 200 robot gösterimi ile karmaşık zincirleme görevlerin (%82,5 başarı oranıyla) çözülebilmesi, insansı robot filolarının endüstriyel ortamlara uyarlanma maliyetini ve sürelerini dramatik biçimde düşürecek bir mimari tasarım şablonu sağlamaktadır.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.49157v1](http://arxiv.org/abs/2612.49157v1)

---

### [[ArXiv] In-context calibration enables universal motor decoding across individuals, tasks and species](http://arxiv.org/abs/2612.49156v1)
**Öne Çıkanlar:**
  - [ArXiv] In-context calibration enables universal motor decoding across individuals, tasks and species: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Motor decoders translate brain activity into movement, yet recorded neural populations rarely share a fixed correspondence across individuals or remain stable over time. As a result, even large pretrained motor decoders require fine-tuning or new unit embeddings whenever a subject, task or session changes. Here we introduce PANEA, a motor decoder that generalizes to novel brains across species without fine-tuning. By combining in-context estimation with population functional inversion, PANEA adapts to new subjects without any weight updates. Given a few calibration trials pairing neural activity with movement, an in-context estimator infers a functional descriptor independently for each unit or channel. A temporal decoder then performs population functional inversion, combining incoming neural activity with the calibration context to predict continuous movement in a single forward pass. Pretrained solely on macaque motor-execution recordings and simulated trajectories, PANEA transferred directly to unseen macaques, novel effectors and clinical human motor imagery. Across all nine offline velocity benchmarks, it ranked first with ten calibration trials and widened its lead under 75% channel loss. Crucially, calibration takes under 2s, orders of magnitude faster than fine-tuning competing neural decoders. PANEA also generalized to unobserved movement directions and reoriented the output coordinate frame using calibration labels alone. Without explicit supervision, the inferred 

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.49156v1](http://arxiv.org/abs/2612.49156v1)

---

### [[ArXiv] Steering and certified editing with nearest prototypes](http://arxiv.org/abs/2612.49148v1)
**Öne Çıkanlar:**
  - [ArXiv] Steering and certified editing with nearest prototypes: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Editing a fact in a language model, or steering its hidden states, can disturb answers that should stay the same. We limit this with a few stored points in the model's representation space, called prototypes. To edit a fact, we store points for its subject and a vector that brings out the new answer. A vector is added only where a text's representation comes close to a stored point, and it is the vector of the nearest one. Each point's radius is half its distance to the closest reference text whose predictions must not change, so no radius is trained or tuned. One run of the unedited model shows which prompts are reached by an edit. All others are certified: up to rounding, their predictions stay the same, so only the reached ones need a new test. After $2{,}000$ CounterFact edits, Llama-3-8B-Instruct prefers the new answer to the old one on $96\%$ of rephrased questions, and its score on questions about related subjects falls by two percentage points. Only two of the published editors we compare match both scores, and they change the model's weights. The edits also work in three mixture-of-experts models. To steer a model that sorts texts into classes, we push its hidden states, so that chosen texts get a new label while the others keep theirs. Here the prototypes are the average hidden states of the classes, and a text's distances to them predict the strongest push that leaves its label unchanged. In two 7B models, with $95\%$ of these labels kept on average, this predictio

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.49148v1](http://arxiv.org/abs/2612.49148v1)

---

### [[ArXiv] Loocas: a skillful small looped neural network for global weather forecasting](http://arxiv.org/abs/2612.49145v1)
**Öne Çıkanlar:**
  - [ArXiv] Loocas: a skillful small looped neural network for global weather forecasting: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
A numerical weather model forecasts the atmosphere by applying the same equations again and again. Learned transformer weather models have mostly taken another path to skill: they stack more layers, each with its own weights, and have grown to hundreds of millions or billions of parameters. We ask whether a learned model can also gain depth by reuse. In every forecast step, Loocas passes the state of the atmosphere four times through the same few blocks: two Transformer blocks that connect all places on the globe, and two convolutional blocks that refine the fine detail. It predicts 69 variables on a global 1.4° grid with only 9.9 million parameters. In controlled experiments, training the loop with a fixed number of passes gives 3 to 5% lower errors than drawing the number at random. At equal size, the looped model is about 2% more accurate than one without shared weights. Letting the loop also work at full grid resolution lowers the error by a further 6% without additional parameters. One small noise layer, with 0.7% of the parameters, acts in every pass and turns the deterministic forecast into an ensemble. On WeatherBench 2 for 2020, the 50-member ensemble has a lower CRPS than the operational IFS-ENS for 96% of the evaluated variables and lead times from day 1 to 10, and its CRPS is about 5% lower on average. The deterministic forecast has a lower RMSE than IFS-HRES for all of these variables and lead times. For the Atlantic hurricanes of 2020, the ensemble's track error

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.49145v1](http://arxiv.org/abs/2612.49145v1)

---

### [[ArXiv] Shared Weights, Uneven Forgetting: Unlearning in Looped Language Models](http://arxiv.org/abs/2612.49111v1)
**Öne Çıkanlar:**
  - [ArXiv] Shared Weights, Uneven Forgetting: Unlearning in Looped Language Models: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Looped language models scale test-time computation by repeatedly applying a block of transformer layers. Despite weight sharing across loops, we find that a model can recall seemingly forgotten facts by running for fewer or more loops. On TOFU, negative preference optimization (NPO) induces forgetting at whichever loop we supervise in Ouro-2.6B, but not at all four loops. Even when we inject and unlearn facts only at loop 4, some remain accessible at loop 1. We observe uneven forgetting across loops with four different unlearning objectives and in four of the five model families we study. This phenomenon also extends to knowledge acquired during pretraining. Our controlled experiments show that weight sharing facilitates cross-loop transfer. However, on Ouro, forgetting at the final loop builds up over successive applications of the updated block. We propose LoopNPO, which averages NPO losses at selected loops. On Ouro-2.6B, LoopNPO achieves consistent forgetting across all four loops and outperforms last-loop NPO on the TOFU retain set. On Huginn, supervising only loops 1, 2, 4 and 8 induces forgetting across all 64 loops, saving 62% in GPU time compared to NPO at loop 32. We therefore suggest supervising a few early loops and one deeper loop during unlearning, and evaluating forgetting at every loop users can query.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.49111v1](http://arxiv.org/abs/2612.49111v1)

---

### [[ArXiv] Meta-Rubrics: Learning to Discover Rubrics at Deployment for Efficient Task Adaptation](http://arxiv.org/abs/2612.49083v1)
**Öne Çıkanlar:**
  - [ArXiv] Meta-Rubrics: Learning to Discover Rubrics at Deployment for Efficient Task Adaptation: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Large language model (LLM) agents are increasingly deployed in open-ended environments where task objectives are under-specified and no task-specific evaluator is available. Reinforcement learning (RL) and inference-time search have driven major gains in verifiable domains such as math and coding, but these gains rely on a verification-generation (VG) gap: checking a solution is easier than producing one. In open-ended tasks, however, this gap cannot be assumed, because a verifier must first infer what constitutes success. This raises a central question: can an agent construct or widen such a gap at deployment time from a small amount of environment interaction and use this gap to aid policy adaptation? We formulate this as a reward discovery setting and propose a framework, Meta-Rubrics, which infers a reward function, represented as a natural-language rubric, which can accurately assign credit to guide policy behavior at deployment time. In this framework, a rubric generator infers task-specific evaluation criteria, and an LLM judge applies these criteria to produce scalar scores and criterion-level feedback for candidate trajectories. The generator and judge are jointly optimized with RL over branched rollouts so that induced scores recover oracle reward orderings on held-out trajectories. At deployment time, this inferred reward can rank candidate responses or supply a signal for lightweight policy optimization with RL. We evaluate Meta-Rubrics on user simulation in Human

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.49083v1](http://arxiv.org/abs/2612.49083v1)


---

## 🛠️ Araçlar, Modeller ve Açık Kaynak (Tooling, Frameworks & Releases)
### [Alibaba Qwen Releases Qwen-Audio-4 Live, ASR and TTS Voice Models](https://www.marktechpost.com/2026/12/31/qwen-audio-4-live-asr-tts/)
**Öne Çıkanlar:**
  - Alibaba Qwen Releases Qwen-Audio-4 Live, ASR and TTS Voice Models: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Alibaba Qwen has released Qwen-Audio-4, a series of 3 hosted speech models. Live handles full-duplex conversation at $0.039 per active minute, ASR covers 153 languages, and TTS covers 138 languages with separate voice and style control. The post Alibaba Qwen Releases Qwen-Audio-4 Live, ASR and TTS Voice Models appeared first on MarkTechPost .

**Sektörel Etki & Anlamı:**
LLM Release alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://www.marktechpost.com/2026/12/31/qwen-audio-4-live-asr-tts/](https://www.marktechpost.com/2026/12/31/qwen-audio-4-live-asr-tts/)


---

## 📚 Kaynak Rehberi ve Orijinal Bağlantılar
| # | Başlık | Kaynak | Doğrudan Link |
|---|---|---|---|
| 1 | Gürültülü Eşlik Öğrenimi İçin En Uygun Bellek Alt Sınırının İspatı | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.49123v1) |
| 2 | Alibaba Qwen Releases Qwen-Audio-4 Live, ASR and TTS Voice Models | `www.marktechpost.com` | [İncele](https://www.marktechpost.com/2026/12/31/qwen-audio-4-live-asr-tts/) |
| 3 | AnthroVLA: İnsansı Robotlar İçin İnsan Benzeri Tüm Vücut Zekası ve Kesintisiz Lokomanipülasyon Mimarisi | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.49157v1) |
| 4 | [ArXiv] In-context calibration enables universal motor decoding across individuals, tasks and species | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.49156v1) |
| 5 | [ArXiv] Steering and certified editing with nearest prototypes | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.49148v1) |
| 6 | [ArXiv] Loocas: a skillful small looped neural network for global weather forecasting | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.49145v1) |
| 7 | [ArXiv] Shared Weights, Uneven Forgetting: Unlearning in Looped Language Models | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.49111v1) |
| 8 | [ArXiv] Meta-Rubrics: Learning to Discover Rubrics at Deployment for Efficient Task Adaptation | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.49083v1) |

---
*Bu rapor LangGraph ve AI Multi-Agent StateGraph mimarisi ile her sabah otomatik olarak üretilmektedir.*
