# 🤖 Yapay Zeka Günlük İstihbarat Bülteni — 2026-12-18

> 📅 **Tarih:** 2026-12-18 | 🌐 **Dil:** Türkçe | ⚡ **Durum:** Otomatik Raporlandı

## ⚡ Yönetici Özeti (TL;DR)
* **Mistral'dan Açık Ağırlıklı MoE Hamlesi (Flash 5 ve Nano) — Kurumsal Çıkarım ve Donanım Verimliliğinde Yeni Eşik:** Mistral AI; tek bir Nvidia H100 üzerinde çalışabilen Nano ve DeepSeek V4.1 Flash seviyesinde başarım sunan 422 milyar parametrelik Flash 5 modellerini duyurdu. Moonshot Kimi K3.1'e kıyasla 7 kat daha küçük ayak izine sahip olan Flash 5, veri egemenliği ve yerel (on-prem) altyapı dağıtımı hedefleyen kurumlara, kapalı kaynaklı dev modellere karşı yüksek işlem hacimli ve maliyet-etkin açık ağırlıklı bir alternatif sunuyor.

* **Fiziksel Yapay Zeka ve Uç Donanımlarda Hesaplama Devrimi (DARC ve ATOM):** Robotik ve otonom sistemlerde çıkarım maliyetlerini düşüren iki kritik mimari optimizasyon geliştirildi: DARC, difüzyon tabanlı video dünya modellerini yeniden eğitmeye gerek kalmaksızın Jetson AGX Thor üzerinde 2,4x–3,0x hızlandırıp enerji tüketimini %70'e kadar azaltırken; ATOM mimarisi sahne yoğunluğuna duyarlı dinamik belirteçleme (tokenization) ile 3B mekânsal algılama modellerindeki işlem yükünü (GFLOPs) 5,7 kat düşürerek kaynak kısıtlı donanımlarda gerçek zamanlı çalışmanın önünü açıyor.

* **Sıralı Kod Çözüm Darboğazına Mimari Müdahaleler (JoDD ve Molmo 3):** Klasik oto-regresif ve metin tabanlı çıkarım boru hatları tensör seviyesinde yeniden yapılandırılıyor: JoDD, dondurulmuş difüzyon modellerine eklenen minimal (~100k parametre) bir CRF başlığıyla çıkarım adımlarını yarıya indirerek işlem hacmini (throughput) 1,9 kat artırırken; Molmo 3'ün vLLM entegrasyonu, mekânsal segmentasyonu metin token'ı üretiminden çıkarıp doğrudan tensör seviyesi dikkat başlıklarına taşıyarak yüksek verimli çıkarım motorlarının multimodal mimarilere adaptasyon standardını belirliyor.

---

## 🔬 Araştırma ve Çığır Açan Gelişmeler (Research & Breakthroughs)
### [Perplexity Releases Hydra 1 Flash, a 321B Open-Weight Research Model](https://www.marktechpost.com/2026/12/17/perplexity-releases-hydra-1-flash-a-321b-open-weight-research-model/)
**Öne Çıkanlar:**
  - Perplexity Releases Hydra 1 Flash, a 321B Open-Weight Research Model: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Perplexity has released Perplexity Hydra 1 Flash, an open-weight model for web research. It can work alone or as a team of agents sharing the same weights. For developers, the draw is cost: Vals AI measured $0.09 per legal research task. TL;DR Size: 321B total parameters, 8 of 288 experts active per token, 1M-token context. [&#8230;] The post Perplexity Releases Hydra 1 Flash, a 321B Open-Weight Research Model appeared first on MarkTechPost .

**Sektörel Etki & Anlamı:**
LLM Release alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://www.marktechpost.com/2026/12/17/perplexity-releases-hydra-1-flash-a-321b-open-weight-research-model/](https://www.marktechpost.com/2026/12/17/perplexity-releases-hydra-1-flash-a-321b-open-weight-research-model/)

---

### [Birleşik Ayrık Difüzyon (JoDD): Doğrusal Zincirli CRF Başlığı ile Hızlı ve Doğru Token Örneklemesi](http://arxiv.org/abs/2612.29437v1)
**Öne Çıkanlar:**
  - Dondurulmuş difüzyon omurgalarına yalnızca ~100k parametrelik doğrusal zincirli Koşullu Rastgele Alan (CRF) başlığı eklenerek eksik tokenların birleşik dağılımı modellenmiştir.
  - Dört farklı model omurgasında (iLLaDA, Dream, MDLM ve Duo) yerel kod çözüme kıyasla yarı adım sayısında çalışarak 1.9 kat işlem hacmi (throughput) artışı sağlanmıştır.
  - Standart ELBO küçük açığa çıkarma darboğazını aşmak için tüm eksik tokenları tek seferde puanlayan 'hepsini açığa çıkarma' (reveal-all) eğitim hedefi geliştirilmiştir.
  - Paylaşılan tek bir çapraz alan başlığı, eşzamanlı token örneklemesinin zor olduğu matematik ve kod üretim görevlerinde ince ayarlı modellerin doğruluğunu yaklaşık 1.2 kat daha hızlı yakalamıştır.

**Teknik Derinlik & Mimari:**
Ayrık difüzyon dil modelleri tokenları paralel üretebilse de, her adımda tokenları birbirinden bağımsız örnekledikleri için düşük gürültü giderme (denoising) adımlarında çıktı kalitesi ciddi şekilde düşmektedir. Birleşik Ayrık Difüzyon (JoDD), bu sorunu çözmek için dondurulmuş omurganın üzerine doğrusal zincirli bir CRF (linear-chain CRF) başlığı entegre eder. Bu başlık; tam kelime dağarcığı normalizasyonu, marjinalleştirme ve örneklemeyi kesin (exact) hesaplama yoluyla gerçekleştirir. Hesaplama yükünü minimumda tutmak adına, çift yönlü geçişler bağlamsal düşük ranklı parametrelendirme (low-rank contextual parameterization) ile formüle edilmiştir. Eğitim aşamasında ise standart ELBO'nun komşu token bağımlılıklarını zayıf denetleyen kısıtlı açığa çıkarma yaklaşımı yerine, tüm eksik tokenları aynı anda skorlayan 'reveal-all' (hepsini açığa çıkarma) hedef fonksiyonu kullanılmıştır. Bu mekanizma, başlığın dinamik adım bütçelerine esnek biçimde uyum sağlamasına olanak tanır.

**Sektörel Etki & Anlamı:**
Oto-regresif modellerin token-token sıralı üretim darboğazına alternatif sunan difüzyon tabanlı dil modelleri, çıkarım gecikmesini düşürmede kritik bir potansiyele sahiptir. JoDD, mevcut dondurulmuş açık ağırlıklı modellerin (iLLaDA, MDLM vb.) mimarisini baştan eğitmeye gerek kalmaksızın, minimal bir ek yükle çıkarım adımlarını yarıya indirerek GPU maliyetlerini dramatik biçimde düşürmektedir. Özellikle metin tutarlılığı, kod tamamlama ve matematiksel akıl yürütme gibi yüksek korelasyonlu token dizilimleri gerektiren senaryolarda difüzyon LLM'lerinin üretim ortamlarında uygulanabilirliğini ciddi ölçüde hızlandırır.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.29437v1](http://arxiv.org/abs/2612.29437v1)

---

### [Kusur-Uyarlamalı Yeniden Çapalama ile Uç Cihazlarda Video Dünya Modellerinin Hızlandırılması: DARC](http://arxiv.org/abs/2612.29444v1)
**Öne Çıkanlar:**
  - DARC, Jetson AGX Thor uç donanımında referans kaliteyi koruyarak 2,4x ile 3,0x arasında uçtan uca hızlanma ve %59 ile %70 enerji tasarrufu sağlar.
  - Beş GPU platformunda 3,8 kata varan hızlanma kaydedilmiş, dört farklı dünya modeli ailesinde ve yedi kıyaslama testinde önceki önbellekleme yöntemlerini geride bırakmıştır.
  - Hata izleme korelasyonunda önceki önbellek mekanizmalarının en fazla 0,50 olan Spearman korelasyon katsayısını kendi hata metriğinde 0,95 seviyesine çıkarmıştır.
  - Model ağırlıklarının yeniden eğitilmesini gerektirmez (training-free); yerel örnekleme çizelgesini ve diferansiyel çözücüyü değiştirmeden sıfır ek sinirsel değerlendirme ek yüküyle çalışır.

**Teknik Derinlik & Mimari:**
Video dünya modelleri, ardışık örnekleme yörüngeleri boyunca yüksek hesaplama maliyetli sinirsel değerlendirmelere ihtiyaç duyar. Klasik önbellekleme (caching) yaklaşımları bazı adımları atlasa da, her yaklaşık çıktı sonraki yörüngeyi saptırır ve adım atlandığında bu hata gözlemlenemez hale gelir. DARC (Defect-Adaptive Reanchoring Controller), her tam sinirsel değerlendirmeyi çift amaçla kullanan eğitim gerektirmeyen bir denetleyicidir: taze değerlendirmeler hem sonraki çıktıları tahmin etmek için bir çapa (anchor) hem de yerini aldığı önceki öngörü için bir geri bildirim sinyali olarak işlenir. DARC; gizil durum (latent-state) ve zaman adımı geometrisini kullanarak son çapalardan model çıktılarını tahmin eder, çağrı öncesi öngörü hatalarından bu tahmin mekanizmasını dinamik olarak kalibre eder ve birikmiş hata maruziyeti tahminin güvenilmez olduğunu gösterdiğinde sistemi yeniden çapalar. Atlanan adımlarda ek bir sinirsel değerlendirme yapmadığı için çıkarım yükünü asgariye indirir.

**Sektörel Etki & Anlamı:**
Otonom araçlar, insansı robotlar ve uç bilgi işlem sistemleri için video tabanlı dünya modellerinin gerçek zamanlı çalıştırılması yüksek çıkarım maliyeti ve enerji tüketimi nedeniyle kritik bir darboğaz oluşturmaktadır. DARC, modellerin temel mimarisini veya difüzyon çözücülerini değiştirmeden Jetson AGX Thor gibi uç sınıfı donanımlarda kayda değer enerji ve gecikme kazanımı sağlayarak, fiziksel yapay zeka ajanlarının yerel donanımlarda gerçek zamanlı simülasyon ve planlama yapabilmesinin önünü açmaktadır.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.29444v1](http://arxiv.org/abs/2612.29444v1)

---

### [ATOM: 3B Maskeli Otokodlayıcılar İçin Şaşkınlık Odaklı Uyarlanabilir Belirteçleme](http://arxiv.org/abs/2612.29421v1)
**Öne Çıkanlar:**
  - ATOM mimarisi, ScanNet kıyaslamasında en yüksek doğruluk ayarında Volt-B modeline kıyasla 5,5 kat daha az belirteç ve 5,7 kat daha düşük hesaplama maliyeti (GFLOPs) harcar.
  - Sabit geometrik ön kabuller (voksel ızgaraları veya en uzak nokta örneklemesi) yerine, sahnenin bilgi yoğunluğuna göre dinamik belirteç sınırları belirleyen etiketsiz bir öğrenme mekanizması sunar.
  - Bölgesel homojenliğe göre düz yüzeyler az sayıda geniş belirtece indirgenirken, karmaşık ve ayrıntılı 3B bölgeler çok sayıda küçük belirtece ayrıştırılır.
  - Maskelenmiş belirteçlerin konumsal bilgi sızdırmasını önlemek adına 'bağımsız voksel maskeleme' (independent voxel masking) yöntemiyle eğitilen bir maskeli otokodlayıcı (MAE) yaklaşımı kullanır.
  - 3B segmentasyon, görsel dayanaklandırma (visual grounding) ve 3B soru-cevap görevlerinde mevcut MAE ve uyarlanabilir belirteçleme yöntemleriyle rekabetçi veya üstün başarım sağlar.

**Teknik Derinlik & Mimari:**
Klasik 3B nokta bulutu kodlayıcıları, en uzak nokta örneklemesi (FPS) veya düzenli voksel ızgaraları gibi katı uzamsal ön kabullere dayanır; bu durum, geometrik olarak boş veya düz yüzeylere yüksek bilgi içeren karmaşık nesnelerle eşit miktarda hesaplama ayrılmasına neden olur. ATOM (Adaptive TOkens for Masked autoencoders), bu hesaplama israfını çözmek için şaşkınlık/tahmin edilebilirlik odaklı hafif bir ön kestirim modeli kullanır. Bu hafif model, maskelenmiş noktaları çevreleyen bağlamdan kestirir ve kestirim çıktılarının ani değişim gösterdiği gradyan veya kırılma sınırlarını belirteç sınırları olarak atar. Böylelikle tekdüze yüzeyler minimum belirteçle temsil edilirken detaylı bölgeler yoğun biçimde ayrıştırılır. Kendini denetimli öğrenme sürecinde, uyarlanabilir belirteçlerin koordinat yapısını sızdırmasını engellemek amacıyla 'bağımsız voksel maskeleme' tekniği entegre edilerek modelin sadece anlamsal temsilleri öğrenmesi güvence altına alınmıştır.

**Sektörel Etki & Anlamı:**
3B uzamsal yapay zekâ ve bilgisayarlı görü modelleri, nokta bulutlarının yüksek boyutu ve transformatör mimarilerinin kuadratik dikkat maliyeti nedeniyle ağır çıkarım ve eğitim darboğazlarıyla karşılaşmaktadır. ATOM'un içerik duyarlı belirteçleme yaklaşımı, model doğruluğundan ödün vermeksizin belirteç sayısını 5,5 kat, GFLOPs yükünü ise 5,7 kat azaltarak 3B algılama modellerinin robotik, otonom araçlar ve artırılmış gerçeklik gibi kaynak kısıtlı uç cihazlarda gerçek zamanlı çalışmasının önünü açmaktadır.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.29421v1](http://arxiv.org/abs/2612.29421v1)


---

## 🛠️ Araçlar, Modeller ve Açık Kaynak (Tooling, Frameworks & Releases)
### [Mistral AI Releases Mistral 5 Flash and Nano Open-Weight MoE Models](https://www.marktechpost.com/2026/12/18/mistral-5-flash-nano-open-weight-moe/)
**Öne Çıkanlar:**
  - Mistral AI Releases Mistral 5 Flash and Nano Open-Weight MoE Models: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Mistral AI released Mistral 5 Flash (422B total, 24B active) and Mistral 5 Nano (95B total, 6.7B active), open-weight MoE previews with 1M-token context, co-pretrained with NVIDIA. The post Mistral AI Releases Mistral 5 Flash and Nano Open-Weight MoE Models appeared first on MarkTechPost .

**Sektörel Etki & Anlamı:**
LLM Release alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://www.marktechpost.com/2026/12/18/mistral-5-flash-nano-open-weight-moe/](https://www.marktechpost.com/2026/12/18/mistral-5-flash-nano-open-weight-moe/)

---

### [Mistral'dan Açık Ağırlıklı Hamle: Mistral Nano ve Flash 5 Modelleri Duyuruldu](https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/)
**Öne Çıkanlar:**
  - Mistral Flash 5, 422 milyar parametre boyutuyla DeepSeek V4.1 Flash ile eşdeğer zeka düzeyine ulaşırken, Moonshot Kimi K3.1'den yedi kat daha küçük bir ayak izi sunuyor.
  - Mistral Nano, standart öncü modellerin onda biri ölçeğinde olmasına rağmen, altı kat daha büyük Thinking Machines Inkling 2 Small modelini geride bırakıyor ve Claude Haiku 5.5 ile başa baş performans sergiliyor.
  - Çıkarım donanımı gereksinimlerinde Nano tek bir Nvidia H100 GPU üzerinde çalışabilirken; Flash 5 modeli sekiz H100, dört H200 veya iki B200/B300 GPU konfigürasyonu gerektiriyor.
  - Artificial Analysis değerlendirmesine göre Flash 5, zeka endeksinde Amazon'un Ergo modelini geride bırakmayı başarıyor.

**Teknik Derinlik & Mimari:**
Her iki model de Nvidia ortaklığıyla sıfırdan ön eğitime tabi tutulmuş olup, optimize edilmiş yeni bir nöral mimariye dayanmaktadır. Özellikle uzun bağlamlı ve otonom etmen (agentic) iş akışlarını hedefleyen özel bir dikkat mekanizması (attention mechanism) varyantı mimarinin merkezinde yer almaktadır. Nano modeli, yüksek frekanslı ve yoğun token tüketimi gerektiren doküman analizi gibi görevlerde düşük bellek ayak izi ve yüksek üretim hızı sağlamak üzere optimize edilmiştir. 422 milyar parametreli Flash 5 ise finansal modelleme, siber savunma ve karmaşık etmen mühendisliği için gereken derin mantıksal çıkarım kapasitesini, parametre verimliliği yüksek bir mimariyle sunmaktadır.

**Sektörel Etki & Anlamı:**
Açık ağırlıklı (open-weight) yapay zeka ekosisteminde Çin menşeli modellerin (DeepSeek, Moonshot) yükselişine karşı Avrupa merkezli bağımsız bir alternatif oluşturan bu modeller; veri egemenliği, eğitim verisi izlenebilirliği ve yerel (on-prem) altyapı dağıtımı arayan kurumsal aktörler için stratejik bir kazanım niteliğindedir. Parametre/çıkarım performansı oranının radikal biçimde iyileştirilmesi, işletmelerin daha düşük hesaplama maliyetleriyle öncü seviyede otonom etmenler kurmasına olanak tanımaktadır.

📎 *Kaynak Bağlantısı:* [https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/](https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/)

---

### [Lies, Damned Lies, and AI Benchmarks](https://hamel.dev/blog/posts/benchmarks/)
**Öne Çıkanlar:**
  - Lies, Damned Lies, and AI Benchmarks: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Article URL: https://hamel.dev/blog/posts/benchmarks/ Comments URL: https://news.ycombinator.com/item?id=50948647 Points: 32 # Comments: 9

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://hamel.dev/blog/posts/benchmarks/](https://hamel.dev/blog/posts/benchmarks/)

---

### [Molmo 3 için vLLM Altyapısına Metinsiz Noktalama ve Segmentasyon Yeteneklerinin Entegrasyonu](https://huggingface.co/blog/allenai/molmo3-vllm)
**Öne Çıkanlar:**
  - Geleneksel koordinat metni üretimi yerine kabadan inceye (28x28 yama, 14x14 alt yama, 3.5x3.5 piksel konum) hiyerarşik dikkat tabanlı işaretleme ve maske başlıkları kullanılmıştır.
  - vLLM ardışık düzenindeki mimari sınırlamaları aşmak için özel belirteçler (ör. <|PATCH_591|>) ve bfloat16 içinde taban-256 sayı formatıyla paketlenmiş genişletilmiş öznitelik tensörleri gibi yan kanal mekanizmaları geliştirilmiştir.
  - Oto-regresif üretim adımları arasında durum takibi sağlanarak çıkarım sırasında doğru belirteç dizilimi (<|PATCH|> ardından <|SUBPATCH|>) kısıtlanmış ve RoPE tabanlı göreli mesafe kodlaması entegre edilmiştir.
  - Molmo 3 açık ağırlıkları Hugging Face üzerinde, vLLM eklenti kaynak kodları ise açık kaynaklı GitHub deposunda erişime açılmıştır.

**Teknik Derinlik & Mimari:**
Molmo 3, Vision Transformer (ViT) ve dil modelini birleştiren klasik mimarileri mekansal topraklama (grounding) için dönüştürmektedir. Girdi görüntüsü ViT tarafından 14x14 yamalar halinde işlendikten sonra bağlayıcı (connector) katmanı bu öznitelikleri 28x28 yama boyutuna havuzlar. Geleneksel modellerin metinsel koordinat (ör. 'x=64, y=45') üretme verimsizliğini ortadan kaldırmak amacıyla model; yama, alt yama ve 3.5x3.5 piksellik alt bölgeleri temsil eden üç seviyeli anahtar (key) tensörleri oluşturur. Sözlüğe eklenen <|PATCH|>, <|SUBPATCH|>, <|LOCATION|> ve <|MASK|> belirteçleri etkinleştiğinde, son gizli durumdan türetilen sorgu (query) vektörleri ile bu anahtarlar arasında skaler çarpım dikkat mekanizması çalıştırılarak en yüksek skorlu konum kimlikleri (location ID) seçilir. Bu karmaşık veri akışını yüksek verimli vLLM altyapısına uyarlamak adına, ViT ara öznitelikleri ve koordinat eşleme meta verileri bfloat16 tensör boyut kontrollerini atlatacak şekilde genişletilmiş tensörlere taban-256 basamaklarına bölünerek paketlenmiş, vLLM'in önbellekleme mekanizması bozulmadan forward aşamasına taşınmıştır. Kod çözme (decoding) aşamasında ise durum takibi yapılarak bir önceki adımın konum kimliği bir sonraki belirtecin gömme vektörüne eklenmiştir.

**Sektörel Etki & Anlamı:**
Bu çalışma, optimize edilmiş yüksek verimli çıkarım motorları (vLLM gibi) ile hızla evrilen multimodal mimariler arasındaki artan altyapı uyumsuzluğunu gözler önüne sermektedir. Mekansal akıl yürütme ve segmentasyon işlemlerinin metin tabanlı token üretiminden çıkarılıp doğrudan tensör seviyesinde dikkat başlıklarına taşınması, çıkarım gecikmesini düşürüp hassasiyeti artırırken; vLLM gibi standart kütüphanelerin salt dil ve klasik VLM boru hatlarının ötesine geçerek durum bilgisi tutan özel başlıkları yerel olarak desteklemesi gerektiğini kanıtlamaktadır.

📎 *Kaynak Bağlantısı:* [https://huggingface.co/blog/allenai/molmo3-vllm](https://huggingface.co/blog/allenai/molmo3-vllm)


---

## 📚 Kaynak Rehberi ve Orijinal Bağlantılar
| # | Başlık | Kaynak | Doğrudan Link |
|---|---|---|---|
| 1 | Mistral AI Releases Mistral 5 Flash and Nano Open-Weight MoE Models | `www.marktechpost.com` | [İncele](https://www.marktechpost.com/2026/12/18/mistral-5-flash-nano-open-weight-moe/) |
| 2 | Perplexity Releases Hydra 1 Flash, a 321B Open-Weight Research Model | `www.marktechpost.com` | [İncele](https://www.marktechpost.com/2026/12/17/perplexity-releases-hydra-1-flash-a-321b-open-weight-research-model/) |
| 3 | Mistral'dan Açık Ağırlıklı Hamle: Mistral Nano ve Flash 5 Modelleri Duyuruldu | `techcrunch.com` | [İncele](https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/) |
| 4 | Birleşik Ayrık Difüzyon (JoDD): Doğrusal Zincirli CRF Başlığı ile Hızlı ve Doğru Token Örneklemesi | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.29437v1) |
| 5 | Lies, Damned Lies, and AI Benchmarks | `hamel.dev` | [İncele](https://hamel.dev/blog/posts/benchmarks/) |
| 6 | Molmo 3 için vLLM Altyapısına Metinsiz Noktalama ve Segmentasyon Yeteneklerinin Entegrasyonu | `huggingface.co` | [İncele](https://huggingface.co/blog/allenai/molmo3-vllm) |
| 7 | Kusur-Uyarlamalı Yeniden Çapalama ile Uç Cihazlarda Video Dünya Modellerinin Hızlandırılması: DARC | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.29444v1) |
| 8 | ATOM: 3B Maskeli Otokodlayıcılar İçin Şaşkınlık Odaklı Uyarlanabilir Belirteçleme | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.29421v1) |

---
*Bu rapor LangGraph ve AI Multi-Agent StateGraph mimarisi ile her sabah otomatik olarak üretilmektedir.*
