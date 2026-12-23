# 🤖 Yapay Zeka Günlük İstihbarat Bülteni — 2026-12-23

> 📅 **Tarih:** 2026-12-23 | 🌐 **Dil:** Türkçe | ⚡ **Durum:** Otomatik Raporlandı

## ⚡ Yönetici Özeti (TL;DR)
* **Telekomünikasyon Altyapısında Derin Öğrenme Atılımı (5G/6G Planlaması):** Kentsel morfolojiye dayalı baz istasyonu ve verici konumlandırma gibi NP-zor optimizasyon problemleri, derin öğrenme vekil modelleriyle klasik ızgara aramalarına kıyasla **en az 8 kat daha hızlı** ve **%99'un üzerinde optimum başarımla** çözülebiliyor. Bu yaklaşım, ağır simülasyon yüklerini tek adımlı kestirimlerle ikame ederek telekom operatörlerinin hesaplama altyapısı ve saha dağıtım maliyetlerini radikal biçimde düşürüyor.

* **Bilimsel Makine Öğreniminde (SciML) Dağılım Dışı Dayanıklılık ve Korunum Dengesi:** Heterojen ortamlarda dalga yayılımı ve ısı iletimi problemlerinde uygulanan *kaynak-göreceli modülasyon*, seyahat süresi kestirim hatasını %35,2'ye varan oranlarda azaltarak geleneksel evrişimli ağların uzamsal koordinat zaafını aşıyor. Çok ölçekli koşullandırmanın ayrık fiziksel korunum yasaları ile uzamsal doğruluk arasında yarattığı takas (trade-off), fizik tabanlı yapay zeka mimarilerinde kayıp fonksiyonlarının ve mimari kısıtların yeniden tasarlanması gerektiğini gösteriyor.

* **Otonom Kodlama Ajanlarında Güvenlik ve Karar Güvenilirliği:** Kodlama ajanlarına güvenlik odaklı muhakeme kabiliyetlerinin entegrasyonu (PurpAgent) ile LLM'lerin stratejik oyunlar ve tartışma süreçlerindeki belirsizlik/karar dinamiklerinin modellenmesi; mühendislik ekiplerinin salt kod tamamlama yerine güvenlik açıklarını önceden tespit eden, denetlenebilir ve stratejik tutarlılığa sahip ajan mimarilerine odaklanmasını zorunlu kılıyor.

---

## 🔬 Araştırma ve Çığır Açan Gelişmeler (Research & Breakthroughs)
### [[ArXiv] PurpAgent: Integrating Security Reasoning into Coding Agents](http://arxiv.org/abs/2612.37651v1)
**Öne Çıkanlar:**
  - [ArXiv] PurpAgent: Integrating Security Reasoning into Coding Agents: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Large language model (LLM) agents increasingly automate software development, yet functionally correct implementations can still introduce security vulnerabilities. Integrating security review into these agents requires feedback that supports successful repair within a limited execution budget. In this paper, we introduce PurpAgent Harness, the first scaffold that seamlessly integrates security reasoning into coding agents. Its key idea is to translate repository evidence into explicit security obligations that guide verification and repair in the original coding trajectory. We further develop PurpAgent 27B by applying mutual supervised fine-tuning on synthesized coding and security-review trajectories, equipping a single model to perform both agent roles natively. On SusVibes, PurpAgent Harness improves the joint functional and security pass rate (SecPass) by 2.15-14.52 percentage points over mini-SWE-agent across seven LLM backends, while maintaining or improving the functional pass rate (FuncPass) in general. Within the same harness, PurpAgent 27B achieves 36.56% FuncPass and 17.74% SecPass, improving over its base model by 11.29 and 6.99 percentage points, respectively, and leading open-source models of comparable size on both metrics. Third-party red-teaming further shows that PurpAgent Harness increases the proportion of Secure Apps from 35.0% to 55.0% with PurpAgent 27B, demonstrating improved robustness against adaptive exploitation attempts.

**Sektörel Etki & Anlamı:**
Tooling alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.37651v1](http://arxiv.org/abs/2612.37651v1)

---

### [[ArXiv] Certainly Rational? What LLM Uncertainty Quantification Can Reveal in Strategic Games](http://arxiv.org/abs/2612.37656v1)
**Öne Çıkanlar:**
  - [ArXiv] Certainly Rational? What LLM Uncertainty Quantification Can Reveal in Strategic Games: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Large language models (LLMs) increasingly make strategic decisions in settings where optimal actions depend on the behavior of other decision-makers. While prior work has examined the strategic rationality of LLMs, considerably less is known about what their uncertainty reveals about individual decisions and collective outcomes in strategic games. We evaluate uncertainty quantification methods based on self-consistency, reflexive assessment, and token-probabilities across nine classical game families and five open-weight LLMs. Self-consistency in strategy space predicts best responses to specified opponent strategies with a mean AUROC of 0.89. When averaged across the two players, it predicts whether they reach a Nash equilibrium with a mean AUROC of 0.81 in single-turn games. In repeated games, this mean AUROC increases from 0.82 in the first round to 0.89 in the fifth. In common-value auctions, however, self-consistency can decrease as bidders receive more information. Uninformed bidders exhibit higher self-consistency than informed bidders, and providing an additional public signal further reduces self-consistency. Among LLM bidders with the same information, self-consistency nonetheless predicts whether a bidder correctly estimates the expected value of the auctioned item given its information, with a mean AUROC of 0.88. These findings suggest that LLM uncertainty can reveal both individual rationality and collective strategic outcomes, while greater self-consistency need

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.37656v1](http://arxiv.org/abs/2612.37656v1)

---

### [[ArXiv] Do LLM Debaters Mention the Votes That Change Their Answers?](http://arxiv.org/abs/2612.37633v1)
**Öne Çıkanlar:**
  - [ArXiv] Do LLM Debaters Mention the Votes That Change Their Answers?: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
When a language model changes its mind about which argument is more convincing, does its explanation mention the votes that swayed it? Three copies of a model judged each of 499 argument pairs. After a two-to-one split, we replayed the dissenter's decision eight times with the votes and eight times without them. The relative reduction in switches when we hid the votes estimates the minimum share that required the message. Across three models, this bound exceeded the share of explanations with a detected peer reference by 17.7 to 32.1 percentage points, even when we asked what prompted the switch and counted missing labels as mentions. In an exploratory comparison with the same choices presented as random draws, the gap remained positive for DeepSeek and GLM but was inconclusive for Qwen. In 872 exam replies across five models, Gemma detected peer references in at least four in five reasoning traces but fewer than one in ten explanations from the same replies.

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.37633v1](http://arxiv.org/abs/2612.37633v1)

---

### [Şehir Haritalarından Doğrudan Koşullu ve Ortak Verici Konumlandırmayı Öğrenme](http://arxiv.org/abs/2612.37681v1)
**Öne Çıkanlar:**
  - Koşullu verici yerleşiminde (mevcut bir baz istasyonunun yanına yenisini ekleme), aday sahaların hedef değerini kestiren model optimum başarımın %98,6'sına ulaştı.
  - İki vericinin eşzamanlı ortak yerleşiminde, önerilen yöntem tek bir yayılım modeli değerlendirmesiyle optimumun %97,6'sını, ortalama 86 değerlendirmeyle ise %99,1'ini yakaladı.
  - Benzer başarıma sahip klasik ızgara araması (grid search) algoritmalarına kıyasla hesaplama süresinde en az 8 kat hızlanma sağlandı.
  - Model, 60.000 kentsel harita verisi üzerinde kapsama alanı, sinyal-parazit-gürültü oranı (SINR) ve ağ kapasitesi hedefleriyle eğitilip doğrulandı.

**Teknik Derinlik & Mimari:**
Geleneksel verici yerleştirme yöntemleri, pekiştirmeli öğrenme ya da klasik optimizasyon aracılığıyla her yeni harita için yayılım modelini yüzlerce kez yinelemeli olarak çalıştırarak yüksek hesaplama maliyeti yaratır. Bu çalışmada problem, doğrudan harita özniteliklerinden mekânsal hedef fonksiyonunu tahmin eden bir sinir ağı mimarisine dönüştürülmüştür. İki temel senaryo ele alınmaktadır: Koşullu yerleşimde ağ, mevcut radyo haritasını girdi olarak alıp eklenecek yeni vericinin konumunu doğrudan tahmin eder. İki vericinin ortak yerleşiminde ise kombinatoryal çift patlamasını engellemek amacıyla marjinal bir değer fonksiyonu kurgulanmıştır; her bir saha, kendisini içeren en iyi ikili kombinasyonun değeriyle etiketlenir. En yüksek skora sahip adaylar koşullu yerleşim modeli ile eşleştirilerek, yayılım modeli değerlendirme sayısı radikal biçimde düşürülmüş ve çıkarım süresi minimize edilmiştir.

**Sektörel Etki & Anlamı:**
5G ve 6G altyapı planlamalarında baz istasyonu ve verici konumlandırması, kentsel morfolojinin karmaşıklığı nedeniyle NP-zor bir optimizasyon problemidir. Bu araştırma, simülasyon temelli ağır hesaplamaları derin öğrenme tabanlı tek adımlı tahminleme mekanizmasıyla ikame ederek telekomünikasyon operatörleri için dağıtım maliyetlerini ve planlama sürelerini ciddi ölçüde azaltmaktadır. En az 8 katlık hızlanma ve %99'un üzerindeki optimum başarım, kentsel ölçekte otonom ağ planlama araçları için kritik bir dönüm noktası teşkil etmektedir.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.37681v1](http://arxiv.org/abs/2612.37681v1)

---

### [Heterojen Ortamlarda Çözüm Operatörlerinin Öğrenilmesi İçin Kaynak-Göreceli Koşullandırma](http://arxiv.org/abs/2612.37678v1)
**Öne Çıkanlar:**
  - Kaynak-Göreceli Modülasyon: Beş ayrı çözünürlük seviyesinde, kaynak noktasından her öznitelik konumuna olan işaretli yer değiştirme (signed displacement) vektörü kanal bazlı çarpanlara dönüştürülerek evrişimli ağlara doğrudan enjekte edilmektedir.
  - Seyahat Süresinde Yüksek Doğruluk: OpenFWI veri setinde hem hız modeli ailesi hem de kaynak alanı eşzamanlı değiştiğinde, önerilen yöntem ortalama mutlak seyahat süresi hatasını iki transfer yönünde sırasıyla %35,2 ve %22,8 oranında azaltmıştır.
  - Isı İletimi Hata İyileştirmesi: Kararlı durum ısı iletimi problemlerinde yöntem, bağıl L2 hatasını bilinen korelasyon uzunluklarında %7,407'den %6,560'a, daha uzun korelasyon uzunluklarında ise %5,785'ten %5,258'e düşürmüştür.
  - Korunum Yasası ve Çözünürlük Değiş Tokuşu: Koşullandırmanın beş çözünürlüğün tamamında uygulanması, yalnızca en kaba çözünürlükte uygulanmasına kıyasla ortalama ısı dengesizliğini artırmakta ve ayrık fiziksel korunum ile uzamsal doğruluk arasında bir denge olduğunu göstermektedir.

**Teknik Derinlik & Mimari:**
Çalışma, heterojen katsayı alanlarına sahip ortamlarda yerelleştirilmiş kaynakların hareketini modelleyen vekil (surrogate) sinir ağlarında kaynak konumunun ağa nasıl iletileceğini ele almaktadır. Standart yaklaşım olan öğrenilmiş bir kaynak vektörünün uzamsal olarak yayınlanması (broadcasting) yerine, çeyrek dönüş eşdeğişken (quarter-turn equivariant) bir mimari üzerinde kaynak-göreceli koşullandırma mekanizması tasarlanmıştır. Bu mekanizma, piramitsel mimarinin beş farklı çözünürlük katmanının her birinde, kaynaktan ilgili öznitelik hücresine uzanan işaretli göreceli yer değiştirme vektörünü kanal bazlı ölçekleme çarpanlarına eşler. İlk varış seyahat süreleri (first-arrival traveltimes) ve kararlı ısı iletimi denklemleri üzerinde yapılan deneyler, kaynağın göreceli konum bilgisinin ağın genelleme kapasitesini doğrudan artırdığını doğrulamaktadır. Bununla birlikte, eğitim sırasında ısı kaynaklarının sadece merkezi bölgeyle sınırlandırılması çevre (periferik) bölgelerde büyük hatalara yol açarken; koşullandırmanın tüm çözünürlük seviyelerine yayılması ayrık korunum metriği olan ortalama ısı dengesizliğini (heat imbalance) olumsuz etkilemektedir.

**Sektörel Etki & Anlamı:**
Bilimsel makine öğrenimi (SciML) ve jeofiziksel ters problemler (ör. sismik dalga modelleme, OpenFWI) alanında çalışan mühendisler için vekil modellerin kaynak konumu kaymalarına ve ortam heterojenliğine karşı dayanıklı olması kritik bir gereksinimdir. Geleneksel evrişimli ağların mutlak uzamsal koordinatları kavramadaki zaafını göreceli yer değiştirme tabanlı modülasyonla çözen bu yaklaşım, dağılım dışı (OOD) transfer başarımını belirgin şekilde yükseltmektedir. Ayrıca çok ölçekli koşullandırmanın korunum yasaları üzerindeki yan etkilerini ortaya koyması, fizik tabanlı sinir ağı mimarilerinin tasarımında kısıt ve korunum fonksiyonlarının nasıl yapılandırılması gerektiğine dair somut sınırlar çizmektedir.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.37678v1](http://arxiv.org/abs/2612.37678v1)


---

## 🛠️ Araçlar, Modeller ve Açık Kaynak (Tooling, Frameworks & Releases)
_Bugün öne çıkan araç/model sürümü bulunmamaktadır._

---

## 📚 Kaynak Rehberi ve Orijinal Bağlantılar
| # | Başlık | Kaynak | Doğrudan Link |
|---|---|---|---|
| 1 | [ArXiv] PurpAgent: Integrating Security Reasoning into Coding Agents | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.37651v1) |
| 2 | [ArXiv] Certainly Rational? What LLM Uncertainty Quantification Can Reveal in Strategic Games | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.37656v1) |
| 3 | [ArXiv] Do LLM Debaters Mention the Votes That Change Their Answers? | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.37633v1) |
| 4 | Şehir Haritalarından Doğrudan Koşullu ve Ortak Verici Konumlandırmayı Öğrenme | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.37681v1) |
| 5 | Heterojen Ortamlarda Çözüm Operatörlerinin Öğrenilmesi İçin Kaynak-Göreceli Koşullandırma | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.37678v1) |

---
*Bu rapor LangGraph ve AI Multi-Agent StateGraph mimarisi ile her sabah otomatik olarak üretilmektedir.*
