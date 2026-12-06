# 🤖 Yapay Zeka Günlük İstihbarat Bülteni — 2026-12-06

> 📅 **Tarih:** 2026-12-06 | 🌐 **Dil:** Türkçe | ⚡ **Durum:** Otomatik Raporlandı

## ⚡ Yönetici Özeti (TL;DR)
**Yönetici Özeti (TL;DR) — Günün Öne Çıkan 3 Gelişmesi**

* **Sakana AI'dan HilbNets ile Geometrik Derin Öğrenmede Radikal Hesaplama Verimliliği:** Sakana AI'ın duyurduğu Hilbert demeti temelli HilbNets çatısı, ayrık grafikler ile sürekli fonksiyon uzaylarını birleştirerek yalnızca 11 bin ila 190 bin parametreli ultra kompakt mimarilerle milyonlarca parametreli modellere rakip performans sergiliyor. Döner konumsal kodlama (RoPE) ve dikkat mekanizmalarının paralel taşımayla modellenmesi, gelecekte transformatör mimarilerini ve bağlam pencerelerini çok daha düşük hesaplama maliyetleriyle optimize etmenin kapısını aralıyor.
* **Amazon'dan Metin Odaklı Zaman Serisi Temel Modeli (Chronos-3):** Amazon, doğal dil girdileriyle doğrudan yönlendirilebilen 1.5 milyar parametreli Chronos-3 modelini piyasaya sürdü. Zaman serisi tahminleme iş yüklerini LLM mantığıyla birleştiren bu model; kurumsal tahmin altyapılarında metinsel bağlam ile sayısal desenleri tek bir temel model üzerinde harmanlayarak operasyonel karar destek sistemleri için yeni bir standart belirliyor.
* **Plato's Key ile Heterojen LLM Temsillerinin Birlikte Çalışabilirliği:** "Plato's Key" araştırması, farklı mimarilere sahip büyük dil modellerinin içsel temsillerinin basit bir rotasyon ve genel ölçekleme (global scale) işlemiyle birbirleri tarafından kullanılabileceğini ortaya koydu. Bu bulgu; modeller arası vektör aktarımı, ortak temsiller üzerinden çıkarım ve sıfırdan eğitim maliyetlerini azaltan heterojen model işbirlikleri için altyapı mühendislerine kritik bir tasarruf potansiyeli sunuyor.

---

## 🔬 Araştırma ve Çığır Açan Gelişmeler (Research & Breakthroughs)
### [Plato's Key-a rotation and a global scale let an LLM use other's representations](https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key)
**Öne Çıkanlar:**
  - Plato's Key-a rotation and a global scale let an LLM use other's representations: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Article URL: https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key Comments URL: https://news.ycombinator.com/item?id=50780294 Points: 83 # Comments: 22

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key](https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key)


---

## 🛠️ Araçlar, Modeller ve Açık Kaynak (Tooling, Frameworks & Releases)
### [Amazon Releases Chronos-3, a 1.5B Time Series Model Steered by Text](https://www.marktechpost.com/2026/12/05/amazon-chronos-3-time-series-foundation-model/)
**Öne Çıkanlar:**
  - Amazon Releases Chronos-3, a 1.5B Time Series Model Steered by Text: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Amazon released Chronos-3, an Apache 2.0 time series foundation model family from 25M to 1.5B parameters. It forecasts zero-shot with 32K context and can be steered with plain-text notes about holidays or launches. The post Amazon Releases Chronos-3, a 1.5B Time Series Model Steered by Text appeared first on MarkTechPost .

**Sektörel Etki & Anlamı:**
LLM Release alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://www.marktechpost.com/2026/12/05/amazon-chronos-3-time-series-foundation-model/](https://www.marktechpost.com/2026/12/05/amazon-chronos-3-time-series-foundation-model/)

---

### [Sakana AI'dan HilbNets: Fonksiyon Değerli Veriler İçin Birleşik Geometrik Derin Öğrenme Çerçevesi](https://www.marktechpost.com/2026/12/05/sakana-ai-hilbnets-geometric-deep-learning-framework/)
**Öne Çıkanlar:**
  - HilbNets, uzaydaki her düğümün veya noktanın basit bir öznitelik vektörü yerine sonsuz boyutlu bir fonksiyon (zaman serisi veya dağılım) taşıdığı Hilbert demetleri mimarisini sunar.
  - Grafik Evrişim Ağları (GCN), demet (sheaf) ağları, ayar-eşdeğişken (gauge-equivariant) ağlar ve uzamsal-zamansal modelleri tek bir teorik çatıda özel durumlar olarak birleştirir.
  - Belkin ve Niyogi (2008) yakınsama teorisini fonksiyon değerli verilere genişleterek, çift ayrıklaştırma altında sürekli bağlantı Laplasyenine yakınsama garantisi (Teorem 1 ve 2) sağlar.
  - METR-LA trafik tahmin kıyaslamasında öğrenilmiş paralel taşıma, 60 dakikalık ufukta MAE değerini 3,938 seviyesine çekerek dondurulmuş özdeşlik varyantına kıyasla yüzde 14,5 hata indirimi sağlamıştır.
  - Açık kaynaklı MIT lisanslı uygulama, PyTorch 2.2.2 üzerinde 5.756 ila 190.268 parametre aralığındaki hafif mimarilerle çalışmaktadır.

**Teknik Derinlik & Mimari:**
HilbNets, klasik evrişimsel ve geometrik derin öğrenme paradigmalarını diferansiyel geometrideki Hilbert demetleri (Hilbert bundles) ile genelleştirir. Temel mimari üç bileşenden oluşur: bir taban uzayı (domain), her noktada tanımlı veri lifi (fiber) ve noktalar arası transferi düzenleyen bir taşıma kuralı (transport rule). Komşu noktalardaki fonksiyonel sinyallerin doğrudan karşılaştırılamaması problemi, diferansiyel geometrideki paralel taşıma kavramına dayanan 'önce hizala, sonra karşılaştır' (align, then compare) mekanizmasıyla çözülür. Evrişim operatörü olarak manifoldlardaki Laplace-Beltrami operatörünü genelleştiren bağlantı Laplasyeni (connection Laplacian) kullanılır. Model inşası üç adımdan oluşur: tüm uzay üzerinde tanımlı sürekli filtre, n adet noktanın örneklenmesiyle kurulan Hilbert demet Laplasyeni ve her sinyalin d koordinatına kesilmesiyle elde edilen sonlu boyutlu (n, d)-HilbNet. Teorem 1 ve 2, örneklem boyutu n ve kesme boyutu d büyüdükçe çift ayrıklaştırılmış Laplasyenin sürekli operatöre ortalama karede yakınsadığını ispatlar; bu da modelin bir örneklem üzerinde eğitilip farklı bir örneklem üzerinde genelleştirilmesine imkan tanır.

**Sektörel Etki & Anlamı:**
HilbNets, geometrik derin öğrenmeyi parçalı ve alana özgü formülasyonlardan kurtararak sürekli uzaylar ile ayrık grafikler arasında teorik bir köprü kurmaktadır. Sadece 11 bin ila 119 bin parametre içeren son derece kompakt mimarilerin, milyonlarca parametreli modellere (örneğin 1,3M parametreli STAEformer) yakın performans sergilemesi, yüksek parametre verimliliğini kanıtlamaktadır. Ayrıca döner konumsal kodlama (RoPE) ve dikkat mekanizmasının paralel taşıma kurallarıyla geometrik olarak açıklanabilmesi, mimarinin ileride 'Geometrik Derin Öğrenme 2.0' çerçevesinde transformatör katmanlarını ve uzun bağlam pencerelerini matematiksel olarak optimize etmek için kullanılabileceğini göstermektedir.

📎 *Kaynak Bağlantısı:* [https://www.marktechpost.com/2026/12/05/sakana-ai-hilbnets-geometric-deep-learning-framework/](https://www.marktechpost.com/2026/12/05/sakana-ai-hilbnets-geometric-deep-learning-framework/)


---

## 📚 Kaynak Rehberi ve Orijinal Bağlantılar
| # | Başlık | Kaynak | Doğrudan Link |
|---|---|---|---|
| 1 | Plato's Key-a rotation and a global scale let an LLM use other's representations | `hazyresearch.stanford.edu` | [İncele](https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key) |
| 2 | Amazon Releases Chronos-3, a 1.5B Time Series Model Steered by Text | `www.marktechpost.com` | [İncele](https://www.marktechpost.com/2026/12/05/amazon-chronos-3-time-series-foundation-model/) |
| 3 | Sakana AI'dan HilbNets: Fonksiyon Değerli Veriler İçin Birleşik Geometrik Derin Öğrenme Çerçevesi | `www.marktechpost.com` | [İncele](https://www.marktechpost.com/2026/12/05/sakana-ai-hilbnets-geometric-deep-learning-framework/) |

---
*Bu rapor LangGraph ve AI Multi-Agent StateGraph mimarisi ile her sabah otomatik olarak üretilmektedir.*
