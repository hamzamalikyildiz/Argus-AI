# 🤖 Yapay Zeka Günlük İstihbarat Bülteni — 2026-12-05

> 📅 **Tarih:** 2026-12-05 | 🌐 **Dil:** Türkçe | ⚡ **Durum:** Otomatik Raporlandı

## ⚡ Yönetici Özeti (TL;DR)
* **Mistral Crashtral ile Mühendislik Simülasyonlarında GPU Devrimi:** Mistral AI’ın açık ağırlıklı 1.5B parametreli fizik temel modeli Crashtral, sonlu elemanlar (FE) çarpışma simülasyonlarında geleneksel sayısal çözücülerin 24 saat süren CPU hesaplamalarını NVIDIA H200 üzerinde yaklaşık 6 dakikaya indiriyor. Yeni geometrilerde sıfırdan eğitime kıyasla 27 kata varan simülasyon tasarrufu sunan model, tescilli CAE yazılımlarına bağımlılığı kırarak otomotiv ve yapısal tasarım iş yüklerini doğrudan GPU çıkarım altyapısına taşıyor.
* **Geometrik Algılamada Sabit Modellerden Kod Üreten Dinamik Ajanlara Geçiş:** Test zamanı hesaplaması (test-time computation) kullanan ajan tabanlı yeni yaklaşım, geometrik 3B kestirim görevlerinde sabit mimarili modeller yerine çalışma anında dinamik Python kodları yazıp çalıştırarak 16 kıyaslamanın 15'inde 5,8 kata varan doğruluk artışı sağladı. Bu paradigma değişimi, otonom sürüş ve robotik sistemlerde yeniden eğitime gerek kalmadan sıfır örnekli (zero-shot) ve çalışma anında hata düzeltebilen esnek bir çıkarım mimarisi vadediyor.
* **LiteCa ile Difüzyon Transformatörlerinde (DiT) %99 Bellek Tasarrufu:** Eğitim gerektirmeyen (training-free) ve tak-çalıştır LiteCa mimarisi, Adaptif Katman Normalizasyonu parametrelerinin düşük dereceli yapısını kullanarak DiT tabanlı video ve görsel üretimindeki modül önbellek bellek tüketimini %90 ila %99 oranında azaltıyor. VRAM darboğazını ortadan kaldıran bu yöntem, kurumsal üretim ortamlarında eşzamanlı çıkarım kapasitesini dramatik ölçüde artırırken büyük modellerin kısıtlı uç donanımlarda çalıştırılmasını uygulanabilir kılıyor.

---

## 🔬 Araştırma ve Çığır Açan Gelişmeler (Research & Breakthroughs)
### [Ajan Tabanlı Geometrik Algılama: Çıkarım Zamanı Hesaplaması ile Dinamik 3B Yapı ve Hareket Kestirimi](http://arxiv.org/abs/2612.06322v1)
**Öne Çıkanlar:**
  - Geleneksel sabit çıkarım prosedürleri yerine, test zamanı hesaplaması (test-time computation) kullanılarak her girdi örneğine özel çıkarım hatları aranmakta ve dinamik olarak oluşturulmaktadır.
  - Göreve özgü ek bir eğitime ihtiyaç duymadan, kullanıma hazır bir kodlama ajanı mevcut araçları birleştirip Python kodları yazarak ve çalıştırarak geometrik problemleri çözmektedir.
  - Kamera ve nesne pozu kestirimi, nokta takibi ve yeni bakış açısı sentezi gibi 12 farklı görevi kapsayan 16 kıyaslama senaryosunun 15'inde mevcut en güçlü yöntemler geride bırakılmış, 5,8 kata varan doğruluk artışı sağlanmıştır.
  - Ajanın oluşturduğu dinamik programlar, ara sonuçları denetleyerek hataları çalışma anında düzeltmekte ve geometrik akıl yürütme için yeni araç kombinasyonları keşfetmektedir.

**Teknik Derinlik & Mimari:**
Geometrik algılama (görsel verilerden 3B yapı ve hareket çıkarımı), standart mimarilerde ya salt ileri beslemeli (feed-forward) derin ağlarla ya da önceden tanımlanmış deterministik optimizasyon boru hatlarıyla gerçekleştirilir. Bu statik yapılar, dağılım dışı veya karmaşık verilerde hata düzeltme kabiliyetinden yoksundur. Agentic Geometric Perception (Ajan Tabanlı Geometrik Algılama) paradigması ise çıkarım prosedürünün kendisini bir arama uzayı olarak tanımlar. Sistem mimarisinde, temel geometrik algoritmalar ve mevcut modeller birer API/araç olarak konumlandırılır. Doğal dil tabanlı görev tanımı ve görsel girdilerle yönlendirilen harici bir kodlama ajanı, göreve özgü veri akışını yöneten özel programlar sentezler. Ajan; ara çıktıları, epipolar geometri tutarsızlıklarını veya yeniden yansıtma (reprojection) hatalarını inceleyerek stratejisini çalışma anında dinamik olarak uyarlar. Bu test zamanı hesaplama yaklaşımı, model ağırlıklarını güncellemeden yalnızca araç kompozisyonu ve sembolik yürütme üzerinden yüksek genelleme kabiliyeti sağlar.

**Sektörel Etki & Anlamı:**
Bu çalışma, bilgisayarlı görü ve robotik disiplinlerinde sabit mimarili uçtan uca modellerden, çıkarım anında kod üreten otonom ajanlara doğru kritik bir paradigma değişimini simgelemektedir. Otonom sürüş, uzamsal bilişim (spatial computing) ve robotik manipülasyonda beklenmeyen çevresel koşullara dinamik olarak adapte olabilen, sıfır örnekli (zero-shot) hata düzeltme mekanizmalarının uygulanabilirliğini kanıtlamaktadır. Ayrıca ajanın keşfettiği yenilikçi araç kombinasyonları ve geometrik akıl yürütme kalıpları, geleceğin 3B temel modellerinin tasarımına doğrudan teorik ve pratik rehberlik sunmaktadır.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.06322v1](http://arxiv.org/abs/2612.06322v1)

---

### [LiteCa: Difüzyon Modellerini Hızlandırmak İçin Bellek Verimli Öznitelik Önbellekleme Mimarisi](http://arxiv.org/abs/2612.06318v1)
**Öne Çıkanlar:**
  - LiteCa, Difüzyon Transformatörleri (DiT) mimarisinde modül düzeyindeki öznitelik önbellekleme bellek tüketimini %90 ile %99 oranında azaltmaktadır.
  - Model parametrelerini yeniden eğitmeyi gerektirmeyen (training-free) ve tak-çalıştır (plug-and-play) şeklinde çalışan bir çerçevedir.
  - Adaptif Katman Normalizasyonu (AdaLN) modülasyon parametrelerinin düşük dereceli (low-rank) yapısından faydalanarak ayarlanabilir bütçeli kompakt bir önbellek temsili oluşturur.
  - Öngörü tabanlı çıkarım kalitesini korumak ve artırmak adına Test Sırası Düzeltme (Test-Time Correction) mekanizmasını entegre eder.

**Teknik Derinlik & Mimari:**
Difüzyon Transformatörlerinde (DiT) ara katman özniteliklerinin zaman adımları boyunca tahmini (forecasting) ve önbelleğe alınması çıkarımı hızlandırsa da, tarihsel durumların ve yüksek boyutlu tensörlerin saklanması ciddi VRAM darboğazları yaratmaktadır. LiteCa, AdaLN modülasyon parametrelerinin zaman ekseninde düşük dereceli (low-rank) bir manifold üzerinde evrildiği tespiti üzerine kuruludur. LiteCa, doğrudan modül çıkış özniteliklerini saklamak yerine AdaLN parametrelerini düşük dereceli matris ayrışımlarıyla sıkıştırarak bellek ayak izini minimize eder ve farklı donanım bütçelerine göre kademeli rank ayarlamasına olanak tanır. Ayrıca, zaman adımı tahminleme hatalarını dengelemek amacıyla mevcut kestirim algoritmasını bozmadan çalışan bir Test Sırası Düzeltme (Test-Time Correction) mekanizması ekleyerek hem çıkarım gecikmesini düşürmekte hem de FID ve benzeri üretim kalitesi metriklerini iyileştirmektedir.

**Sektörel Etki & Anlamı:**
Büyük ölçekli Difüzyon Transformatörlerinin (DiT) video ve yüksek çözünürlüklü görüntü üretiminde yaygınlaşması, donanım çıkarım maliyeti ve GPU VRAM kapasitesi sınırlarına çarpmaktadır. LiteCa'nın eğitim gerektirmeyen düşük dereceli önbellekleme yaklaşımı, önbellek belleğini %99'a varan oranda temizleyerek yüksek kaliteli difüzyon modellerinin kısıtlı uç cihazlarda veya yüksek eşzamanlılık gerektiren sunucu ortamlarında çok daha düşük gecikmeyle çalıştırılmasını mümkün kılmaktadır.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.06318v1](http://arxiv.org/abs/2612.06318v1)

---

### [[ArXiv] Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours](http://arxiv.org/abs/2612.06312v1)
**Öne Çıkanlar:**
  - [ArXiv] Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Autoregressive video diffusion has emerged as a promising approach for training expressive world models which can simulate complex interactions in dynamic environments. However, existing video diffusion models are typically highly expensive to train, which can often limit open-source research to fine-tuning of existing models or inference-time approaches with limited flexibility. In this work, we introduce WDDQ, a computationally efficient training recipe for a world model for Minecraft. In particular, we develop an autoencoder with a highly compressed latent space, a high-fidelity causal diffusion decoder, and a world model architecture combining an efficient masked predictor with a diffusion model that generates latent frames conditional on predictor outputs. Using this recipe, we train a world model that outperforms existing open-source models while training from scratch using less than 50 GPU hours. Unlike prior work, we accomplish this without distilling pretrained visual encoders, overfitting on specific scenes, or leveraging privileged information about 3D positions or geometry

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.06312v1](http://arxiv.org/abs/2612.06312v1)

---

### [[ArXiv] MINDI: The Missing Instance Dimension in Visual Foundation Models](http://arxiv.org/abs/2612.06304v1)
**Öne Çıkanlar:**
  - [ArXiv] MINDI: The Missing Instance Dimension in Visual Foundation Models: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Modern visual foundation models have demonstrated remarkable semantic representation capabilities. Yet, their dense features often lack the instance-level discrimination needed to separate individual objects, particularly those belonging to the same category. As a result, extracting instance-level predictions from frozen backbones commonly requires sophisticated task-specific decoders. We challenge this paradigm with MINDI, a representation-learning framework that explicitly incorporates category-agnostic instance discrimination into visual foundation models while preserving their semantic capabilities. By jointly optimizing instance discrimination and semantic knowledge distillation, MINDI learns complementary representations within a single backbone. Extensive experiments across six diverse benchmarks (COCO, PASCAL VOC, Cityscapes, ADE20K, LVIS, and iSAID) demonstrate improved instance separability and successful transfer to unseen categories and visual domains, while retaining competitive semantic quality. MINDI-L/16 substantially improves instance ARI over the original DINOv3-L/16 by 20.7 points on LVIS novel, whose vocabulary comprises 1,124 categories, all unseen during MINDI supervision. Crucially, the resulting frozen features support effective instance segmentation through a non-parametric procedure, without a learned downstream decoder or gradient-based adaptation. This direct usability underscores the value of learning instance-discriminative structure within the b

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.06304v1](http://arxiv.org/abs/2612.06304v1)

---

### [[ArXiv] Learning to Learn Experiential Knowledge](http://arxiv.org/abs/2612.06319v1)
**Öne Çıkanlar:**
  - [ArXiv] Learning to Learn Experiential Knowledge: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Language models remain limited at improving across a stream of tasks by learning from experience. We study experiential knowledge accumulation: converting earlier task trajectories into reusable knowledge in free-form text that improves performance on later tasks. Although memory harnesses and workflows are effective, they are insufficient alone: models often fail to abstract rules or procedures that are salient for reuse, and instead record task-specific details that do not generalize to future tasks. We therefore propose to learn the memory update policy from outcomes on later tasks, using a minimal harness that leaves the model free to decide what to retain. Our method, NoteTaker, trains a notebook model that rewrites a persistent notebook after each task, in two stages: SFT on teacher-generated notebook updates, followed by RL on short task streams, where each update receives credit only from the rewards of subsequent tasks it can influence. On 40-task streams from AppWorld, ALFWorld, and MiniGrid, with Qwen3.5-9B solving the tasks, our trained 9B notebook model raises average held-out success from 33.6 to 53.8, outperforming prior memory harnesses paired with the untrained model, as well as several much larger notebook models. These gains also transfer to held-out tools and environments, to trajectories from other task models, to streams longer than those seen in training, and to other benchmarks in most cases. Our analysis shows that our causal accumulated reward learns

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.06319v1](http://arxiv.org/abs/2612.06319v1)

---

### [[ArXiv] Sphere Encoders for One-Step Text-to-Image Generation](http://arxiv.org/abs/2612.06311v1)
**Öne Çıkanlar:**
  - [ArXiv] Sphere Encoders for One-Step Text-to-Image Generation: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
One-step text-to-image generators are typically distilled or fine-tuned from pretrained multi-step diffusion models, as training them from scratch remains challenging. Sphere encoders are an emerging alternative to diffusion that natively support fast, single-step generation. We extend the sphere approach to text-to-image generation while leveraging the latent space of a standard frozen visual encoder. To achieve strong single-pass performance, we introduce a new self-compression loss that trains the one-step prediction to match the model's current few-step generation from the same starting point, resulting in single-pass images that match the quality of a more expensive multi-step pipeline. Trained from scratch, our model achieves 0.82 on GenEval in a single forward pass without guidance. Operating on dense visual latents, the model also performs zero-shot edits on images by deleting, moving, rescaling a subject's tokens, remapping tokens to follow a painted layout, or shifting their latents along attribute directions--each in one forward pass without inversion. Interpolating captions or latents on the sphere produces coherent intermediate images. With brief fine-tuning, the same model handles one-step inpainting, outpainting, spatial control, and instruction-based editing in a single forward pass.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.06311v1](http://arxiv.org/abs/2612.06311v1)

---

### [[ArXiv] Take It with a Grain of Salt: When Watermarking Undermines Uncertainty Quantification for LLMs](http://arxiv.org/abs/2612.06243v1)
**Öne Çıkanlar:**
  - [ArXiv] Take It with a Grain of Salt: When Watermarking Undermines Uncertainty Quantification for LLMs: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Uncertainty quantification (UQ) methods detect hallucinations by assigning each LLM response a confidence score based on its token probabilities, self-consistency among sampled responses, or the model's self-assessment. Regulation increasingly requires watermarking of LLM-generated text, which changes how the model selects tokens and thereby alters the signals that UQ methods rely on. We evaluate UQ on watermarked LLMs and find that its performance can drop considerably when confidence scores are computed from watermarked token probabilities or from repeated generations that share the same watermark key, two settings that users of commercial APIs may face. Under SynthID and GumbelSoft, mean AUROC over models and datasets decreases by 0.05--0.09 for token-probability-based scorers and by 0.10--0.15 for self-consistency scorers. To recover the performance of self-consistency scorers, the conventional approach when token probabilities are unavailable, we propose \emph{echoed-salt generation}, a black-box method that prompts the model to begin each sampled response with a distinct random string and discards the string before scoring. Across four watermarking schemes, five open-weight LLMs and four short-form datasets, echoed-salt generation restores the AUROC of self-consistency scorers to within 0.01 of standard sampling without a watermark and recovers most of the lost AUROC on two commercial LLMs.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.06243v1](http://arxiv.org/abs/2612.06243v1)


---

## 🛠️ Araçlar, Modeller ve Açık Kaynak (Tooling, Frameworks & Releases)
### [Mistral AI, Araç Çarpışma Simülasyonları İçin 1.5B Parametreli Fizik Temel Modeli Crashtral'ı Duyurdu](https://www.marktechpost.com/2026/12/04/mistral-crashtral-crash-simulation-foundation-model/)
**Öne Çıkanlar:**
  - Crashtral, 1.5 milyar parametreli en büyük varyantının yanı sıra 29M (S) ve 358M (M) varyantlarına sahip, sonlu elemanlar (FE) ağları üzerinde çalışan ilk fizik temel modelidir.
  - Otoregresif zaman adımlarına ihtiyaç duymayan tek bir ileri geçiş mimarisiyle, belirli bir t anındaki düğüm yer değiştirmelerini, von Mises gerilmelerini ve plastik şekil değiştirmeyi doğrudan tahmin eder.
  - Ayrılmış 128 çarpışma testinde Yolcu Yükü Kriteri'ni (OLC) 0.56 g ortalama mutlak hata (R² = 0.96) ve tepe yavaşlamayı 2.1 g MAE (R² = 0.97) ile başarıyla öngörmüştür.
  - Yeni ve daha önce görülmemiş araç geometrilerinde ince ayar (fine-tuning) yaparken sıfırdan eğitime kıyasla 6.8x ila 27x kat daha az çözücü simülasyonuna ihtiyaç duyarak veri verimliliğinde radikal bir sıçrama sağlar.
  - NVIDIA H200 üzerinde 20 milyon düğümlü devasa bir ağ için kare başına çıkarım süresi yalnızca 9 saniyedir; geleneksel sayısal çözücülerde 24 saati bulan 200 ms'lik tam simülasyon yaklaşık 6 dakikada tamamlanmaktadır.

**Teknik Derinlik & Mimari:**
Crashtral, yapısal sonlu elemanlar hiyerarşisini (düğüm, eleman, parça ve araç bütünü) doğrudan modelleyen Armadillo adlı çok ölçekli transformatör mimarisine dayanır. Mimaride her araç parçası, ağın jeodezik mesafeleri boyunca azami 128 eleman içeren 'jeodezik yamalara' (geodesic patches) bölünür; bu işlem yaklaşık 1 milyon elemanlık bir geometriyi 10 bin yama belirtecine sıkıştırarak bellek karmaşıklığını yönetilebilir kılar. Model; yamalar arası küresel öz-dikkat, parça etkileşimleri için parça düzeyinde dikkat ve punta kaynağı, cıvata veya yapıştırıcı gibi mekanik birleşimleri temsil eden 'bağlayıcı belirteçler' (connector tokens) ile yamalar arasında çapraz dikkat (cross-attention) işletir. Çözücü katmanı kaba-ince (coarse-to-fine) bir dekoder yapısına sahiptir: önce parça düzeyinde rijit hareket, ardından yama düzeyinde kuadratik düzeltmeler ve en son düğüm düzeyindeki artık (residual) gerilme-deformasyon vektörleri hesaplanır. Bellek tüketimi ağ boyutuyla doğrusal büyüdüğünden, bağlam paralelliği (context parallelism) kullanılarak 4 adet H200 GPU üzerinde 60 milyon düğüme kadar devasa ağlar paralel olarak işlenebilmektedir.

**Sektörel Etki & Anlamı:**
Geleneksel bilgisayar destekli mühendislik (CAE) süreçlerinde sonlu elemanlar analizleri (FEA), OpenRadioss veya LS-DYNA gibi açık çözücülerle CPU kümelerinde yüz binlerce saatlik yüksek hesaplama maliyetleri gerektirir. Crashtral, otomotiv yapısal dayanım ve çarpışma güvenliği tasarımında genel amaçlı temel modellerin, tekil araç modellerine kıyasla ölçeklendikçe daha yüksek genelleme yeteneğine ulaştığını kanıtlamaktadır. 27 kata varan simülasyon tasarrufu ve saniyeler mertebesindeki çıkarım süresi, araç tasarım döngülerinde gerçek zamanlı optimizasyonu ve üretken tasarım döngülerini mümkün kılarken, model ağırlıklarının açık olarak paylaşılması fizik tabanlı yapay zeka ekosisteminde tescilli yazılımlara bağımlılığı kırabilecek stratejik bir adımdır.

📎 *Kaynak Bağlantısı:* [https://www.marktechpost.com/2026/12/04/mistral-crashtral-crash-simulation-foundation-model/](https://www.marktechpost.com/2026/12/04/mistral-crashtral-crash-simulation-foundation-model/)


---

## 📚 Kaynak Rehberi ve Orijinal Bağlantılar
| # | Başlık | Kaynak | Doğrudan Link |
|---|---|---|---|
| 1 | Mistral AI, Araç Çarpışma Simülasyonları İçin 1.5B Parametreli Fizik Temel Modeli Crashtral'ı Duyurdu | `www.marktechpost.com` | [İncele](https://www.marktechpost.com/2026/12/04/mistral-crashtral-crash-simulation-foundation-model/) |
| 2 | Ajan Tabanlı Geometrik Algılama: Çıkarım Zamanı Hesaplaması ile Dinamik 3B Yapı ve Hareket Kestirimi | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.06322v1) |
| 3 | LiteCa: Difüzyon Modellerini Hızlandırmak İçin Bellek Verimli Öznitelik Önbellekleme Mimarisi | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.06318v1) |
| 4 | [ArXiv] Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.06312v1) |
| 5 | [ArXiv] MINDI: The Missing Instance Dimension in Visual Foundation Models | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.06304v1) |
| 6 | [ArXiv] Learning to Learn Experiential Knowledge | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.06319v1) |
| 7 | [ArXiv] Sphere Encoders for One-Step Text-to-Image Generation | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.06311v1) |
| 8 | [ArXiv] Take It with a Grain of Salt: When Watermarking Undermines Uncertainty Quantification for LLMs | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.06243v1) |

---
*Bu rapor LangGraph ve AI Multi-Agent StateGraph mimarisi ile her sabah otomatik olarak üretilmektedir.*
