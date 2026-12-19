# 🤖 Yapay Zeka Günlük İstihbarat Bülteni — 2026-12-19

> 📅 **Tarih:** 2026-12-19 | 🌐 **Dil:** Türkçe | ⚡ **Durum:** Otomatik Raporlandı

## ⚡ Yönetici Özeti (TL;DR)
- **ParaTTT ile Sabit Bellekli Uzun Bağlam ve Donanım Dostu Çıkarım:** Liquid AI, test anı eğitimini (TTT) paralelleştirerek Transformer mimarilerinin KV-önbellek darboğazına güçlü bir alternatif sundu. Triton çekirdekleriyle MIT lisansı altında açık kaynak olarak yayımlanan mimari; 1K-128K bağlam aralığında sabit bellek ayak izi ve ~14 ms sabit üretim gecikmesi sergilerken, 8 adet AMD MI325X GPU üzerinde TTT-MLP'ye kıyasla 7,3 kat daha yüksek eğitim verimi elde etti.
- **Meta Muse Realtime ile Gerçek Zamanlı Seste Agresif Maliyet Kırılması:** Meta, derin akıl yürütmeyi arka plan metin modellerine asenkron olarak devreden yeni ses mimarisiyle ilk yanıt süresini 0,88 saniyeye indirirken saatlik operasyonel maliyeti ~1,41 dolara düşürdü. Gemini Live ($3,59) ve GPT-Live ($7,50) gibi alternatiflerin yarı fiyatına inen bu delegasyon yaklaşımı, yüksek hesaplama yükünü ses üretim hattından izole ederek kurumsal sesli ajan altyapılarının ölçeklenme eşiğini kökten aşağı çekiyor.
- **Yerel Altyapı ve Uç Cihazlarda Özelleşmiş Modellerin Hakimiyeti:** Google DeepMind'ın 1 GB altındaki (LiteRT ile <200 MB) çok modlu biyotıp modeli EmbeddingGemma; klinik not, radyoloji ve tek hücre gen verilerini tek vektör uzayında toplayarak medikal RAG başarımını %10'dan %95'e çıkardı. DARC'ın Jetson AGX Thor üzerinde video dünya modellerine getirdiği 3 katlık eğitim gerektirmeyen hızlanma ile birlikte bu gelişmeler, regüle ve gecikme-kritik sektörlerde çıkarımın devasa bulut sistemlerinden yerel ve gömülü hızlandırıcılara kaydığını gösteriyor.

---

## 🔬 Araştırma ve Çığır Açan Gelişmeler (Research & Breakthroughs)
### [Ayrık Difüzyon Modellerinde Bağımsız Örnekleme Sorununa Çözüm: Birleşik Ayrık Difüzyon (JoDD)](http://arxiv.org/abs/2612.29437v1)
**Öne Çıkanlar:**
  - Dondurulmuş difüzyon gövdesi üzerine eklenen yaklaşık 100 bin parametreli doğrusal zincirli Koşullu Rastgele Alan (CRF) başlığı ile eksik tokenlar üzerinde kesin tam sözlük normalizasyonu, marjinalizasyonu ve ortak örnekleme sağlanmaktadır.
  - iLLaDA, Dream, MDLM ve Duo olmak üzere dört farklı temel modelde, yarı adım sayısında (%50 daha az adım) yerel kod çözüme kıyasla 1.9 kat daha yüksek verim (throughput) elde edilmiştir.
  - Standart ELBO eğitimindeki komşu token zayıf denetim kısıtını aşmak için tüm eksik tokenları aynı anda puanlayan 'reveal-all' (tümünü açığa çıkarma) hedef fonksiyonu geliştirilmiştir.
  - iLLaDA üzerindeki insan değerlendirmeli Text-Arena testlerinde kullanıcılar, JoDD'yi 1.7 kat daha yavaş olan ince ayarlı modellerden ve diğer birleşik yaklaşımlardan belirgin şekilde daha üstün bulmuştur.
  - Tek bir alanlar arası paylaşımlı başlık, matematik ve kodlama görevlerinde ince ayarlı model başarımını koruyarak yaklaşık 1.2 kat çıkarım hızlanması sağlamıştır.

**Teknik Derinlik & Mimari:**
Ayrık difüzyon tabanlı dil modelleri tokenları paralel üretebilse de, her difüzyon adımında tokenların birbirinden bağımsız örneklenmesi varsayımı düşük adım bütçelerinde ciddi kalite kayıplarına yol açmaktadır. Birleşik Ayrık Difüzyon (JoDD), dondurulmuş bir omurga üzerine entegre edilen hafif bir doğrusal zincir CRF başlığı ile bu ortak dağılımı modeller. Yaklaşımın pratikliğini iki temel matematiksel yöntem belirler: İlki, hesaplama karmaşıklığını en aza indiren ve tam sözlük boyutunda kesin çıkarımı uygulanabilir kılan ikili geçişlerin düşük dereceli bağlamsal parametrizasyonudur (low-rank contextual parameterization). İkincisi ise 'reveal-all' eğitim hedefidir; standart küçük ölçekli maske açma (small-reveal) ELBO optimizasyonunun komşu token bağımlılıklarını seyrek denetlemesi sorununu ortadan kaldırarak tüm eksik tokenları tek seferde cezalandırır/ödüllendirir. Bu optimizasyon, eklenen tek bir CRF başlığının değişken gürültü giderme bütçelerine dinamik olarak uyum sağlamasına olanak tanır.

**Sektörel Etki & Anlamı:**
Paralel üretim yapabilen difüzyon tabanlı dil modelleri, otoregresif mimarilerin KV-önbellek ve sıralı token üretim kısıtlarına güçlü bir alternatif sunsa da örnekleme bağımsızlığı nedeniyle kalite/hız dengesinde zorlanmaktaydı. JoDD, mevcut devasa modelleri yeniden eğitme maliyetine girmeden, yalnızca ~100k parametrelik tak-çıkar bir CRF katmanıyla adım sayısını yarıya indirerek verimi 1.9 katına çıkarmaktadır. Bu gelişme, özellikle gerçek zamanlı yanıt gerektiren sistemlerde ve matematik/kod üretimi gibi tokenlar arası yerel bağımlılıkların kritik olduğu alanlarda difüzyon modellerinin üretim ortamlarında doğrudan uygulanabilirliğini önemli ölçüde artırmaktadır.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.29437v1](http://arxiv.org/abs/2612.29437v1)

---

### [Seyrek Otokodlayıcı (SAE) Özniteliklerinin Yürütülebilir Doğrusal Eşik Fonksiyonlarıyla Açıklanması](http://arxiv.org/abs/2612.29416v1)
**Öne Çıkanlar:**
  - Mevcut LLM tabanlı SAE öznitelik açıklamaları, dengeli doğruluk metriklerinde başarılı görünse de doğal yaygınlık düzeyinde (10^-4) 0.01-0.05 F1 skoruna gerilemekte ve hedeften 40-200 kat daha geniş kavramları tanımlamaktadır.
  - Öznitelik açıklaması problemi, belirteç (token) ve göreli konumu (offset) üzerindeki bire-bir kodlamalar üzerinden monoton doğrusal eşik fonksiyonu (LTF) öğrenen deterministik bir Boole dedektörü olarak yeniden formüle edilmiştir.
  - Yöntem, GemmaScope sözlüklerindeki 147.000 özniteliği boru hattında hiçbir LLM çıkarımı kullanmadan, tek bir dörtlü GH200 düğümünde yalnızca 7 saatte etiketlemiş ve doğal yaygınlıkta 5-24 kat daha yüksek başarım sağlamıştır.
  - Herhangi bir mimari değişiklik yapılmadan bir protein dil modeline uygulandığında algoritma; çinko parmağı aralıkları, Kelch tekrarları ve P-loop motifleri gibi biyolojik yapıları yalnızca dizi temsillerinden başarıyla tespit etmiştir.

**Teknik Derinlik & Mimari:**
Çalışma, mekanistik yorumlanabilirlikte (mechanistic interpretability) yaygın olarak kullanılan seyrek otokodlayıcıların (SAE) anlaşılmasındaki temel bir metodolojik açığı hedeflemektedir. SAE öznitelikleri veri setlerinde yaklaşık 10^-4 yaygınlıkta (prevalence) seyrek olarak ateşlenirken, geleneksel LLM tabanlı metinsel açıklamalar dengeli (balanced) veri kümelerinde değerlendirilmekte; bu durum sahte pozitiflerin etkisini gizlemektedir. Araştırmacılar, serbest metin üreten LLM'ler yerine, her bir özniteliği (ofset, belirteç) girdileri üzerinde çalışan bir monoton doğrusal eşik fonksiyonu (LTF) olarak modellemiştir. Bu yaklaşım, özniteliğin tetiklenme mekanizmasını belirteç düzeyinde doğrudan yürütülebilir (executable) bir Boole fonksiyonuna dönüştürür. Elde edilen LTF ağırlıkları; çok dilli kavramları, şablonlaşmış metin bloklarını ve süperpozisyon (superposition) olgusunu doğrudan matematiksel katsayılar üzerinden görünür kılar. Doğrulama aşamasında ayrık tutulan metinler üzerinde doğrudan dedektör olarak çalıştırılan bu yapılar, standart SAE değerlendirme kıstaslarında LLM açıklamalarını geride bırakmıştır.

**Sektörel Etki & Anlamı:**
Büyük modellerin içsel temsillerini anlamak için yürütülen SAE çalışmalarında en büyük darboğaz, yüz binlerce özniteliğin pahalı LLM çağrılarıyla etiketlenmesi ve bu etiketlerin doğrulanamaz, aşırı genelleştirilmiş metinlerden ibaret olmasıydı. Öznitelik açıklamasını yürütülebilir ve ölçeklenebilir bir optimizasyon problemine indirgemek, yorumlanabilirlik araştırmalarının çıkarım maliyetini dramatik biçimde düşürürken doğruluk payını katbekat artırmaktadır. Kodların ve ağırlıkların açık kaynak olarak sunulması ve yaklaşımın protein dizilimleri gibi dil dışı biyolojik modellere doğrudan genellenebilmesi, güvenlik denetimi ve biyoinformatik modelleme süreçlerinde deterministik denetim mekanizmalarının önünü açmaktadır.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.29416v1](http://arxiv.org/abs/2612.29416v1)

---

### [Fizik Simülasyonlarında Hibrit Analitik Türevlenebilirlik: GPU Tabanlı MuJoCo İçin Kararlı ve Sabit Bellekli Gradyanlar](http://arxiv.org/abs/2612.29429v1)
**Öne Çıkanlar:**
  - MuJoCo XLA gibi geleneksel tensör tabanlı diferansiyellenebilir simülatörlerin çözücü adımlarını geriye doğru açma (unrolling) yöntemi terk edilerek, yakınsayan çözüm üzerinden tek bir doğrusal çözümle çalışan örtük diferansiyelleme (implicit differentiation) mimarisine geçilmiştir.
  - Yeni yaklaşım; örtük diferansiyelleme, standart otomatik türevleme (autodiff) ve kinematik/eylemsizlik ağacı özyinelemeleri için yazılan özel analitik türevleri harmanlayan hibrit bir yapı kurmaktadır.
  - İleri simülasyon dinamiklerini, kısıt çözücüsünü veya bütünleştiriciyi (integrator) yapay düzeltmelerle bozmadan, NVIDIA Warp tabanlı MuJoCo Warp üzerinde iterasyon sayısından bağımsız sabit bellek (O(1) memory) karmaşıklığı sağlanmıştır.
  - Yöntem; ilk değer problemleri (IVP), yörünge optimizasyonu ve sistem kimliklendirme (system identification) gibi kritik robotik ve kontrol senaryolarında test edilerek kararlı gradyanlar ürettiği doğrulanmıştır.

**Teknik Derinlik & Mimari:**
GPU üzerinde toplu (batched) simülasyon yürüten sistemlerde geriye doğru otomatik türevleme yapıldığında, çözücü döngüleri (solver iterations) adım adım açılarak bellekte saklanır. Bu durum hem bellek maliyetini iterasyon sayısına bağlı olarak doğrusal artıran hem de yakınsanan fiziksel çözüm yerine çözücünün izlediği sayısal yolu türevleyen dengesiz bir gradyan problemine yol açar. Önerilen hibrit analitik türevlenebilirlik çerçevesi, MuJoCo'nun dışbükey ivme optimizasyonu olarak formüle edilen yumuşak temas ve yumuşak kısıt dinamiklerinden yararlanır. Sistem üç ana bileşenden oluşur: 1) Kısıt çözücüsünün yakınsadığı son noktada ileri çözücünün kendi Hessian matrisi kullanılarak tek bir doğrusal denklem çözümüyle gradyanı çıkaran örtük diferansiyelleme; 2) Döngüsüz çekirdekler ve temas geometrileri için standart otomatik türevleme; 3) Standart otomatik türevlemenin yetersiz kaldığı kinematik ve eylemsizlik ağacı özyinelemeleri için geliştirilen özel analitik türevler. Bu yapı, NVIDIA Warp alanı özel dilinde (DSL) ileri simülasyon kod tabanına müdahale edilmeksizin entegre edilmiştir.

**Sektörel Etki & Anlamı:**
Pekiştirmeli öğrenme, model öngörülü kontrol (MPC) ve yörünge optimizasyonu gibi alanlarda diferansiyellenebilir fizik motorları, gradyan tabanlı optimizasyonun hızından yararlanmak için kritik bir araçtır. Ancak mevcut simülatörlerin kararlı gradyan üretememesi nedeniyle araştırmacılar fizik kurallarını yapay olarak yumuşatmak veya basitleştirmek zorunda kalıyordu. Bu çalışma, simülasyon doğruluğundan ödün vermeden GPU bellek kısıtlamalarını aşarak sabit bellekli ve yüksek hassasiyetli gradyan hesaplamasını mümkün kılmakta; robotik sistem kimliklendirme ve uçtan uca kontrolcü tasarımında ölçeklenebilirliği ciddi ölçüde artırmaktadır.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.29429v1](http://arxiv.org/abs/2612.29429v1)

---

### [DARC: Uç Cihazlarda Video Dünya Modellerini Kusur-Uyarlamalı Yeniden Çapalama ile Hızlandırma](http://arxiv.org/abs/2612.29444v1)
**Öne Çıkanlar:**
  - DARC (Defect-Adaptive Reanchoring Controller), eğitim gerektirmeyen (training-free) bir önbellekleme ve yeniden çapalama mekanizması sunmaktadır.
  - Edge sınıfı Jetson AGX Thor üzerinde uçtan uca 2.4-3.0 kat hızlanma ve %59-70 enerji tasarrufu sağlarken, beş farklı GPU platformunda 3.8 kata kadar hızlanma elde edilmiştir.
  - Yönlendirme sinyali, yeniden kullanım hatasını önceki önbellekleme yöntemlerine kıyasla çok daha yüksek bir korelasyonla (Spearman rho=0.95 vs <=0.50) takip etmektedir.
  - Dört farklı dünya modeli ailesi ve yedi test kümesinde, yerel zaman çizelgesini veya çözücüyü değiştirmeden referans model kalitesini korumaktadır.

**Teknik Derinlik & Mimari:**
Video dünya modelleri, örnekleme yörüngeleri boyunca yoğun sinir ağı hesaplamalarına ihtiyaç duyar. Önbellekleme stratejileri bu değerlendirmeleri atlamaya çalışsa da, atlanan adımlardaki hatalar doğrudan gözlemlenemez ve yörünge kaymalarına yol açar. DARC, her taze sinirsel değerlendirmeyi çift amaçla kullanır: gelecekteki tam model çıktılarını tahmin etmek için bir 'çapa' (anchor) ve yerini aldığı önceki tahmine dönük bir geri bildirim sinyali. Sistem, gizil durum (latent-state) ve zaman adımı geometrisini kullanarak son çapalardan tahmin üretir ve çağrı öncesi tahmin hatalarını baz alarak bu tahmin mekanizmasını kalibre eder. Biriken kestirim sapması model çıktısının güvenilmez olduğunu gösterdiğinde denetleyici otomatik olarak yeniden çapalama (reanchoring) tetikler. Bu süreçte atlanan adımlara fazladan hiçbir sinirsel değerlendirme yükü binmez ve yerel difüzyon/akış zaman çizelgesi ile diferansiyel denklem çözücüsü değiştirilmeden korunur.

**Sektörel Etki & Anlamı:**
Video dünya modellerinin robotik, otonom sürüş ve etkileşimli simülasyon sistemleri için uç cihazlarda (edge AI) gerçek zamanlı çalıştırılması donanımsal kısıtlar nedeniyle ciddi bir darboğazdı. DARC, mevcut ağırlıkları yeniden eğitmeye gerek kalmadan uçtan uca çıkarım gecikmesini 3 kata kadar azaltırken enerji tüketimini dramatik ölçüde düşürür. Bu durum, Jetson AGX Thor gibi gömülü mimarilerde yüksek doğruluklu fiziksel dünya modellemesini ve gerçek zamanlı uç çıkarımı uygulanabilir hale getirmektedir.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.29444v1](http://arxiv.org/abs/2612.29444v1)

---

### [ATOM: 3B Maskeli Otokodlayıcılar İçin Sürpriz Odaklı Uyarlanabilir Belirteçleme](http://arxiv.org/abs/2612.29421v1)
**Öne Çıkanlar:**
  - Sabit geometrik öncüller (voksel ızgaraları veya FPS) yerine, sahne karmaşıklığına göre dinamik belirteç (token) tahsis eden ATOM çerçevesi geliştirilmiştir.
  - Büyük ve homojen yüzeyler az sayıda belirteçle temsil edilirken, geometrik detayların yoğun olduğu bölgeler daha fazla belirteçle ayrıştırılmaktadır.
  - ScanNet kıyaslamasında, Volt-B mimarisine kıyasla 5,5 kat daha az belirteç ve 5,7 kat daha düşük hesaplama maliyeti (GFLOPs) ile rekabetçi veya üstün başarım sergilemiştir.
  - Maskelenmiş belirteçlerden konumsal bilgi sızıntısını engellemek amacıyla bağımsız voksel maskeleme yöntemi tasarlanmıştır.

**Teknik Derinlik & Mimari:**
ATOM (Adaptive TOkens for Masked autoencoders), etiket gerektirmeyen self-supervised bir yaklaşımla çalışır. Sistem, hafif (lightweight) bir sinir ağı kullanarak çevresel bağlamdan maskelenmiş 3B noktaları tahmin eder. Bu tahminlerin gradyan/değişim gösterdiği sınır bölgeleri 'sürpriz' (surprise) metriği olarak değerlendirilir ve belirteç sınırları bu yüksek varyanslı bölgelere yerleştirilir. Düz ve öngörülebilir yüzeyler geniş hacimli tekil belirteçlere dönüştürülürken, yüksek entropili yapısal detaylar yoğun biçimde tokenize edilir. Geleneksel 3B Maskeli Otokodlayıcılarda (MAE) görülen konumsal sızıntı problemini bertaraf etmek için bağımsız voksel maskeleme entegre edilmiştir. Bu hibrit mimari; anlamsal bölütleme (segmentation), görsel temellendirme (visual grounding) ve 3B soru yanıtlama görevlerinde daha az dönüştürücü (Transformer) dikkat işlemiyle yüksek temsil doğruluğu sağlar.

**Sektörel Etki & Anlamı:**
3B nokta bulutlarının işlenmesinde kendini-dikkat (self-attention) mekanizmasının karesel işlem karmaşıklığı, geniş sahnelerde büyük bir çıkarım ve bellek darboğazı yaratmaktadır. Düz duvar veya zemin gibi anlamsal açıdan seyrek bölgelere aşırı hesaplama bütçesi harcayan klasik yaklaşımların aksine ATOM, hesaplama kaynaklarını yalnızca kritik geometrik ayrıntılara yönlendirir. GFLOPs ve belirteç sayısında elde edilen 5 kattan fazla düşüş, otonom sürüş, robotik algılama ve mekansal bilişim sistemlerinde yüksek çözünürlüklü 3B MAE modellerinin uç birimlerde gerçek zamanlı çalışabilmesinin önünü açmaktadır.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.29421v1](http://arxiv.org/abs/2612.29421v1)


---

## 🛠️ Araçlar, Modeller ve Açık Kaynak (Tooling, Frameworks & Releases)
### [Liquid AI'dan ParaTTT: Test Anı Eğitimini Paralelleştirerek TTT-MLP'ye Kıyasla 7.3 Kat Hızlı Eğitim ve Yüksek Geri Çağırma Sağlıyor](https://www.marktechpost.com/2026/12/19/liquid-ai-parattt-parallel-test-time-training/)
**Öne Çıkanlar:**
  - ParaTTT, 340M model ölçeğinde 8 adet AMD MI325X GPU üzerinde saniyede 56.900 token işleyerek TTT-MLP'ye göre 7,3 kat daha yüksek eğitim verimliliği sağladı.
  - SWDE bilgi çıkarma testinde 340M ölçeğinde %41,9 ve 1.3B ölçeğinde %62,8 skor elde ederek Gated DeltaNet ve Mamba-2 modellerini geride bıraktı.
  - Ardışık gradyan güncellemelerini paralelleştirmek için N=2 turlu iteratif yörünge düzeltme algoritması kullanarak bellek güncelleme süresini 75 ms'den 2 ms'ye indirdi.
  - Çıkarım sırasında 1K ile 128K bağlam aralığında sabit bellek boyutuyla belirteç başına yaklaşık 14 ms sabit üretim gecikmesi sergiledi.
  - Çalışmanın kodları Triton çekirdekleri ve Flash Linear Attention desteğiyle MIT lisansı altında açık kaynak olarak yayınlandı.

**Teknik Derinlik & Mimari:**
Test anı eğitimi (Test-Time Training - TTT) katmanları, bağlamı küçük bir yapay sinir ağının (bu mimaride gizli genişliği kafa boyutuna eşit olan 2 katmanlı bir MLP) ağırlıklarında gradyan inişi ile saklar. Klasik TTT-MLP modellerinde bu güncellemeler ardışık yapıldığı için eğitim paralelleştirilememekte ve blok tabanlı kaba yaklaşımlara mahkum kalmaktadır. ParaTTT, tüm güncelleme yörüngesini tek seferde tahmin edip sabit nokta iterasyonu ile iyileştiren bir algoritma sunar. Her iyileştirme turunda yığın paralel (chunkwise-parallel) üç geçiş yapılır: MLP bellek ileri geçişi, kapılı delta kuralı (gated delta rule) ile tam okuma geçişi ve yeni bir yörünge tahmini üreten geri geçiş. Eğitim ve ön doldurma (prompt processing) aşamasında N=2 tur uygulanarak analitik yakınsama sağlanırken; otoregresif üretim aşamasında belirteç başına 1 adet tam bellek güncellemesi işletilerek O(1) sabit bellek durumu korunur.

**Sektörel Etki & Anlamı:**
Geleneksel Transformer modellerinde KV-önbellek (KV-cache) büyüklüğü bağlam uzadıkça doğrusal olarak artarak donanım belleğini tüketmektedir. Mamba-2 ve Gated DeltaNet gibi doğrusal durum modelleri sabit bellek boyutu sağlasa da karmaşık geri çağırma (recall) görevlerinde ifade gücü sınırlarına takılmaktadır. ParaTTT, doğrusal olmayan derin belleklerin de yüksek paralellikle ve modern hızlandırıcı kernel'larıyla eğitilebileceğini kanıtlamaktadır. Her ne kadar standart dikkat mekanizmalarının mutlak geri çağırma başarısının bir miktar gerisinde kalsa da, devasa bağlam pencerelerinde sabit bellek ayak izi ile yüksek doğruluk sunması kurumsal çıkarım maliyetlerini kökten düşürme potansiyeli taşımaktadır.

📎 *Kaynak Bağlantısı:* [https://www.marktechpost.com/2026/12/19/liquid-ai-parattt-parallel-test-time-training/](https://www.marktechpost.com/2026/12/19/liquid-ai-parattt-parallel-test-time-training/)

---

### [Meta, Gerçek Zamanlı Konuşmadan-Konuşmaya Modeli Muse Realtime Voice'u Duyurdu: Dakikası 0,02 Dolar ile Arka Planda Temsilci Yönlendirmesi](https://www.marktechpost.com/2026/12/18/meta-muse-realtime-voice-speech-to-speech/)
**Öne Çıkanlar:**
  - Asenkron Temsilci Yönlendirmesi: Model basit replikleri doğrudan işlerken, derin akıl yürütme veya araç çağırma gerektiren karmaşık görevleri arka planda çalışan metin tabanlı temsilcilere devreder ve bu süreçte kullanıcıyla kesintisiz konuşmayı sürdürür.
  - Performans ve Kıyaslama: Artificial Analysis S2S Endeksinde 87 puan elde etmiştir; Big Bench Audio testinde %98,4 doğruluk ve 1052 Arena Elo skoruna sahipken, görev tamamlama başarısı rakiplerinin gerisinde kalarak %82,7 seviyesinde kalmıştır.
  - Gecikme ve Çıkarım Dinamikleri: İlk ses yanıt süresi (TTFA) 0,88 saniye, uç nokta tespit gecikmesi (endpointing delay) ise 200 ile 1.000 ms arasında yapılandırılabilir durumdadır.
  - Maliyet Avantajı: Oturum süresi dakika başına 0,02 dolar olarak ücretlendirilir; arka plandaki Muse Ember çıkarım belirteçleriyle birlikte saatlik toplam maliyet ~1,41 dolara ulaşarak Gemini Live ($3,59) ve GPT-Live ($7,50) gibi rakiplerine göre agresif bir fiyat avantajı sunar.
  - Dağıtım Modeli: Açık ağırlıklar paylaşılmamış olup, Meta Cosmos platformu üzerinde barındırılan WebSocket API aracılığıyla istemci ve sunucu taraflı araç entegrasyonuyla sunulmaktadır.

**Teknik Derinlik & Mimari:**
Muse Realtime Voice, uçtan uca konuşmadan-konuşmaya (S2S) mimarisini asenkron bir görev devretme (delegation) mekanizmasıyla ayrıştıran iki katmanlı bir işlem yapısı kullanır. Birincil model, ses akışını doğrudan işleyerek ultra düşük gecikmeyle (0,88 saniye TTFA) konuşma dinamiğini ve prozodiyi yönetir. Model karmaşık bir akıl yürütme gereksinimi tespit ettiğinde diyalog akışını kesmeden bir 'delegasyon sinyali' yayar. Bu süreç istemci tarafında yerel kod/araç yürütümüyle veya sunucu tarafında Muse Ember 1.0 (Max) gibi bir akıl yürütme modeli aracılığıyla eşzamansız olarak işletilir. Araç çağrılarının ara durumları sessiz ilerleme bildirimleri olarak modele beslenir ve nihai bağlam, kullanıcı sözünü bitirdiği anda bir sonraki diyalog turuna entegre edilir. Böylece büyük dil modellerinin yüksek gecikmeli 'düşünme' süreleri, ses ön yüzünün gerçek zamanlı konuşma yeteneğiyle maskelenir. Sistem WebSocket oturumları üzerinden çalışmakta, 60 dakikaya kadar süren oturumlarda 200-1.000 ms aralığında ayarlanabilir uç nokta tespiti (endpointing) sunmaktadır.

**Sektörel Etki & Anlamı:**
Gerçek zamanlı sesli asistan mimarilerinde en büyük darboğaz, karmaşık akıl yürütme modellerinin getirdiği yüksek çıkarım gecikmesidir. Meta'nın geliştirdiği asenkron delegasyon mimarisi, yüksek hesaplama gerektiren görevleri ses üretim hattından izole ederek insan benzeri kesintisiz diyalog akışını mümkün kılıyor. Ayrıca saatlik 1,41 dolarlık operasyonel maliyet, OpenAI ve Google'ın sunduğu benzer sesli çıkarım servislerinin yarısından daha düşük bir maliyet profili çizerek kurumsal müşteri hizmetleri, gerçek zamanlı çeviri ve otonom sesli ajanların ticarileşme eşiğini ciddi oranda aşağı çekmektedir.

📎 *Kaynak Bağlantısı:* [https://www.marktechpost.com/2026/12/18/meta-muse-realtime-voice-speech-to-speech/](https://www.marktechpost.com/2026/12/18/meta-muse-realtime-voice-speech-to-speech/)

---

### [Google DeepMind'dan Sağlık Alanına Özel Çok Modlu Vektör Temsil Modeli: EmbeddingGemma for Biomedicine](https://www.marktechpost.com/2026/12/18/google-deepmind-embeddinggemma-for-biomedicine-open-medical-embedding-model/)
**Öne Çıkanlar:**
  - 740M toplam parametreye sahip model; metin ve görüntü için 440M, yalnızca metin için 270M aktif parametre kullanarak medikal görselleri, klinik notları ve tek hücre gen dizilimlerini 768 boyutlu tek bir ortak vektör uzayında toplar.
  - Google'ın 33 birincil biyotıp değerlendirmesinin 32'sinde en yüksek başarıyı elde etmiştir; 800M parametreli MedSigLIP'i 27 görevin 26'sında geride bırakmış ve MIMIC-CXR Recall@5 skorunda %13,66'ya karşı %49,96 elde etmiştir.
  - Boylamsal FHIR elektronik sağlık kayıtları (EHR) getirme testlerinde %98,49 Recall@5 başarısı göstermiş ve MedGemma 2 tabanlı RAG mimarisinde kapalı devre yanıt doğruluğunu %10,76'dan %95,00'e taşımıştır.
  - 8.192 token'lık ortak bağlam penceresi ve Matryoshka temsili öğrenimi (MRL) desteği sunar; bfloat16 formatında ~880 MB bellek kaplar ve LiteRT-LM ile cihaz içi uygulamalarda 200 MB altına indirilebilir.

**Teknik Derinlik & Mimari:**
EmbeddingGemma 2 omurgasından ince ayar (fine-tuning) ile geliştirilen mimari, 24 katmanlı çift yönlü (bidirectional) bir kodlayıcı, ortalama havuzlama (mean pooling) ve 512'den 768 boyuta projeksiyon katmanı içerir; nihai çıktılar L2 normalizasyonuna tabi tutulur. Model; 270M metin (130M omurga + 140M gömücü), 170M görsel kodlayıcı ve 300M dondurulmuş ses kodlayıcı barındırır. Görseller, yerel en-boy oranları korunarak 70 ila 1.120 arasında ölçeklenebilen (varsayılan 280) yumuşak token'lar (soft tokens) biçiminde kodlanır. Tek hücre transkriptomik verilerinde profil başına 2.048 gen (azami 6.400 token) işlenebilir. Matryoshka Temsili Öğrenimi (MRL) ile eğitilen modelde, vektör boyutu 768'den 256'ya düşürüldüğünde 33 görevlik biyotıp başarım ortalaması 65,46'dan yalnızca 64,78'e geriler. Model ağırlıkları Hugging Face, GGUF, vLLM ve MLX platformlarında açık erişime sunulmuştur.

**Sektörel Etki & Anlamı:**
Sağlık kuruluşlarının hassas klinik ve genomik verileri üçüncü taraf bulut sağlayıcılarına aktarmadan, tamamen yerel sunucularda veya uç cihazlarda çalıştırmasına olanak tanır. Farklı modaliteler (radyoloji, patoloji, klinik EHR ve genetik veri) için ayrı ayrı çalıştırılan çoklu kodlayıcı ihtiyacını tek bir hafif (sub-1GB) kontrol noktasına indirgeyerek çıkarım maliyetini ve altyapı karmaşıklığını önemli ölçüde azaltır. Klinik RAG hatlarında sağladığı yüksek erişim başarımı, medikal karar destek sistemlerinde halüsinasyon riskini minimize eder.

📎 *Kaynak Bağlantısı:* [https://www.marktechpost.com/2026/12/18/google-deepmind-embeddinggemma-for-biomedicine-open-medical-embedding-model/](https://www.marktechpost.com/2026/12/18/google-deepmind-embeddinggemma-for-biomedicine-open-medical-embedding-model/)


---

## 📚 Kaynak Rehberi ve Orijinal Bağlantılar
| # | Başlık | Kaynak | Doğrudan Link |
|---|---|---|---|
| 1 | Ayrık Difüzyon Modellerinde Bağımsız Örnekleme Sorununa Çözüm: Birleşik Ayrık Difüzyon (JoDD) | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.29437v1) |
| 2 | Seyrek Otokodlayıcı (SAE) Özniteliklerinin Yürütülebilir Doğrusal Eşik Fonksiyonlarıyla Açıklanması | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.29416v1) |
| 3 | Fizik Simülasyonlarında Hibrit Analitik Türevlenebilirlik: GPU Tabanlı MuJoCo İçin Kararlı ve Sabit Bellekli Gradyanlar | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.29429v1) |
| 4 | Liquid AI'dan ParaTTT: Test Anı Eğitimini Paralelleştirerek TTT-MLP'ye Kıyasla 7.3 Kat Hızlı Eğitim ve Yüksek Geri Çağırma Sağlıyor | `www.marktechpost.com` | [İncele](https://www.marktechpost.com/2026/12/19/liquid-ai-parattt-parallel-test-time-training/) |
| 5 | Meta, Gerçek Zamanlı Konuşmadan-Konuşmaya Modeli Muse Realtime Voice'u Duyurdu: Dakikası 0,02 Dolar ile Arka Planda Temsilci Yönlendirmesi | `www.marktechpost.com` | [İncele](https://www.marktechpost.com/2026/12/18/meta-muse-realtime-voice-speech-to-speech/) |
| 6 | Google DeepMind'dan Sağlık Alanına Özel Çok Modlu Vektör Temsil Modeli: EmbeddingGemma for Biomedicine | `www.marktechpost.com` | [İncele](https://www.marktechpost.com/2026/12/18/google-deepmind-embeddinggemma-for-biomedicine-open-medical-embedding-model/) |
| 7 | DARC: Uç Cihazlarda Video Dünya Modellerini Kusur-Uyarlamalı Yeniden Çapalama ile Hızlandırma | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.29444v1) |
| 8 | ATOM: 3B Maskeli Otokodlayıcılar İçin Sürpriz Odaklı Uyarlanabilir Belirteçleme | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.29421v1) |

---
*Bu rapor LangGraph ve AI Multi-Agent StateGraph mimarisi ile her sabah otomatik olarak üretilmektedir.*
