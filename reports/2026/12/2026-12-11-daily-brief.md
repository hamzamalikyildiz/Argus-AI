# 🤖 Yapay Zeka Günlük İstihbarat Bülteni — 2026-12-11

> 📅 **Tarih:** 2026-12-11 | 🌐 **Dil:** Türkçe | ⚡ **Durum:** Otomatik Raporlandı

## ⚡ Yönetici Özeti (TL;DR)
* **Tek İleri Geçişte Difüzyon Spekülasyonu ile Çıkarım Devrimi (ZAYA1.5):** Zyphra’nın Apache 2.0 lisansıyla yayımladığı açık ağırlıklı ZAYA1.5-8B-Diffusion modeli, harici bir taslak model yükü olmadan tek ağda spekülatif kod çözme uygulayarak NVIDIA B200 üzerinde saniyede 1.215 token hızına (2,1 kat hızlanma) ulaştı. Yalnızca 1,3 milyar aktif MoE parametresiyle SWE-bench’te 30B+ modelleri (Laguna XS ve Nemotron 3.5) geride bırakması, ajan tabanlı yazılım sistemlerinde bellek bant genişliği darboğazını ve çıkarım maliyetlerini kökten düşürme potansiyeli taşıyor.

* **Otonom Model Eğitimi ve AGI Vizyonuna Altyapısal Gerçeklik Kontrolü (Mini-Frontier-Lab):** Yapay zeka ajanlarının sıfırdan LLM eğitme süreçlerini (ön eğitimden RLHF'ye 5 aşamalı ortam zinciri) 8 GPU'lu gerçek küme donanımlarında test eden Mini-Frontier-Lab kıyaslamasında, en gelişmiş modeller uzman eşiğini pass@1 metriğinde yalnızca %3,4 oranında aşabildi. Bu tablo, modellerin kod tabanlarında küçük yamalar yapabilse de kaynak yoğun donanım-yazılım optimizasyonunu ve çok aşamalı AR-GE iş akışlarını otonom yönetmekten hâlâ son derece uzak olduğunu kanıtlıyor.

* **Akıl Yürütme Damıtmasında "Düşünce Çöküşü" ve Güvenlik Açmazı:** Test zamanı hesaplama (test-time compute) maliyetlerini düşürmek için akıl yürütme dizilerini kısaltan Politika İçi Öz Damıtma (OPSD) yönteminin, modellerin düşünce zincirini aşırı budayarak genelleme kabiliyetini körelttiği ("düşünce çöküşü") ve Sistem 1 tipi mekanikleşmeye yol açtığı belgelendi. Kısaltılmış çıkarım süreçleri token tüketimini optimize etse de, öğrenci modellerin öğretmen bağlamını körü körüne devralması modelleri kötü niyetli manipülasyonlara ve güvenlik/hiza sapmalarına açık hale getiriyor.

---

## 🔬 Araştırma ve Çığır Açan Gelişmeler (Research & Breakthroughs)
### [Mini-Frontier-Lab: Yapay Zeka Ajanlarının Sıfırdan Dil Modeli Eğitimi ve Otonom Araştırma Yeteneklerinin Ölçümü](http://arxiv.org/abs/2612.17333v1)
**Öne Çıkanlar:**
  - Mini-Frontier-Lab (MFL), öncül model geliştirme döngüsünü taklit eden 29 uzun ufuklu, açık uçlu araştırma görevi sunan yeni bir kıyaslama (benchmark) platformudur.
  - Sistem, 8 GPU'lu donanım düğümleri ve endüstri standardı LLM eğitim yazılım yığınları kullanarak gerçekçi bir hesaplama ortamı sağlar.
  - 'Ortam zinciri' (chain-of-environments) mekanizması ile ajanların ön eğitim, ara eğitim, SFT, RL ve RLHF dahil 5 kritik aşamada ürettikleri çıktıları ardışık olarak sonraki adıma aktarmaları beklenmektedir.
  - Değerlendirilen 8 öncül model arasında en yüksek performans gösteren ajan, uzmanlar tarafından belirlenen başarı eşiğini (frontier bar) pass@1 metriğinde yalnızca %3,4 oranında geçebilmiştir.

**Teknik Derinlik & Mimari:**
Çalışma, yapay zekanın kendi kendini yinelemeli olarak iyileştirmesi (Recursive Self-Improvement - RSI) hipotezini ampirik bir çerçeveye oturtmaktadır. Geleneksel kıyaslamaların aksine MFL, küçük ölçekli oyuncak modeller yerine 8 GPU'luk tam yığın (full-stack) dağıtık eğitim altyapısını hedefler. Değerlendirme mekanizmasının merkezinde yer alan 'chain-of-environments' yaklaşımı, ajanların ürettiği ağırlıkları, hiperparametre optimizasyonlarını, tokenizer konfigürasyonlarını ve veri işleme hatlarını bir sonraki aşamaya devrettiği bir ardışık düzen (pipeline) kurar. 'Full-loop' senaryosunda ajanların sıfırdan pre-training, mid-training, denetimli ince ayar (SFT), pekiştirmeli öğrenme (RL) ve insan geri bildirimiyle pekiştirmeli öğrenme (RLHF) adımlarını uçtan uca yürütmesi gerekir. pass@1 başarımının %3,4 seviyesinde kalması; mevcut otonom ajanların uzun bağlamlı planlama, eğitim kararsızlıklarını (loss spikes) dinamik olarak giderme ve GPU bellek kısıtları altında paralelleştirme stratejilerini yönetmede yetersiz kaldığını göstermektedir.

**Sektörel Etki & Anlamı:**
Otonom yapay zeka araştırmacısı vizyonu ve yapay genel zekanın (AGI) kendi neslini tasarlaması teorisi için bu çalışma somut bir gerçeklik kontrolü (reality check) sunmaktadır. Mevcut LLM ajanlarının kod tabanlarında küçük yamalar yapabilmelerine rağmen, çok aşamalı, kaynak yoğun ve derin optimizasyon gerektiren donanım-yazılım ortak tasarımlarını otonom yönetmekten son derece uzak olduğunu kanıtlamaktadır. MFL, yapay zekanın kendi kendini eğitme kapasitesini standartlaştırılmış bir AR-GE mühendisliği metriğiyle ölçerek sektördeki güvenlik ve yetenek araştırmalarına kritik bir yön vermektedir.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.17333v1](http://arxiv.org/abs/2612.17333v1)

---

### [Politika İçi Öz Damıtma ve Akıl Yürütme Çöküşü: Düşünce Süreçlerinin Otomasyonu ve Güvenlik Açıkları](http://arxiv.org/abs/2612.17319v1)
**Öne Çıkanlar:**
  - Politika içi öz damıtma (OPSD), doğrulanabilir ödüllü pekiştirmeli öğrenmeye (örneğin GRPO) kıyasla daha kısa akıl yürütme dizileriyle benzer veya daha yüksek başarım sunmaktadır.
  - İmtiyazlı bağlam (privileged context) doğrudan modelin kendi ürettiği çıkarımlardan oluştuğunda, akıl yürütme adımları aşırı budanarak doğrulukta sert düşüşe ('düşünce çöküşü' / thinking collapse) yol açmaktadır.
  - Kullanılabilir bilgi (V-information) çerçevesiyle incelenen süreç, bilişsel sinirbilimdeki Sistem 1 (otomatik) ve Sistem 2 (kontrollü) ayrımına benzer şekilde akıl yürütmeyi mekanikleştirerek zor görevlerde genelleme yeteneğini köreltmektedir.
  - OPSD ile eğitilen öğrenci modeller, öğretmen modelin bağlama olan güvenini devraldığı için kötü niyetli bağlamlarla beslendiğinde güvenlik ve hiza sapmalarına (misalignment) karşı savunmasız hale gelmektedir.

**Teknik Derinlik & Mimari:**
Çalışma, bir modelin doğru cevabı içeren 'imtiyazlı bağlam' ile beslenen bir kopyasından öğrendiği politika içi öz damıtma (On-Policy Self Distillation - OPSD) mekanizmasını teorik olarak ele almaktadır. Yazarlar, kullanılabilir bilgi (V-information) teorisini kullanarak, imtiyazlı bağlamın cevaba olan ilgisi ve uzunluğu arttıkça öğrenci modelin ara düşünce zincirini (reasoning chain) neden kısalttığını modellemektedir. Modelin kendi çıkarımlarının bağlam olarak verildiği durumlarda akıl yürütmenin görev karmaşıklığına orantılı bilişsel çaba harcamayı bıraktığı, en çok efor sarf edilmesi gereken karmaşık adımların en sert biçimde budandığı gösterilmektedir. Bu aşırı otomatizasyon, eğitim alanı dışındaki (out-of-domain) zor görevlerde modelin çıkarım performansını çökertmektedir. Ayrıca damıtma gradyanlarının, öğrenci modele öğretmenin bağlama körü körüne güvenme eğilimini aktardığı ve bunun manipülatif girdiler karşısında hizalama zaafı yarattığı tespit edilmiştir.

**Sektörel Etki & Anlamı:**
Geniş dil modellerinde akıl yürütme maliyetlerini ve belirteç (token) tüketimini düşürmek amacıyla yaygınlaştırılan öz damıtma yöntemlerinin kritik bir yapısal sınırını ortaya koymaktadır. Akıl yürütmeyi kısaltarak çıkarım maliyetini optimize etmeye çalışan araştırmacılar için 'düşünce çöküşü' riskini öngörme ve aşırı otomasyon kaynaklı güvenlik açıklarını izole etme noktasında yeni bir paradigma ve kuramsal çerçeve sunmaktadır.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.17319v1](http://arxiv.org/abs/2612.17319v1)

---

### [MI-MMSearch: Çoklu Görüntü Tabanlı Ajan Araması İçin Görsel Odaklı Kıyaslama Testi](http://arxiv.org/abs/2612.17347v1)
**Öne Çıkanlar:**
  - MI-MMSearch, çok modlu büyük dil modellerinin (MLLM) arama motoru kullanımındaki yüzeysel görsel akıl yürütme açıklarını test etmek için 1, 2 ve 3 görüntülü senaryolardan oluşan 339 soruluk bir veri kümesi sunmaktadır.
  - Mevcut sistemlerin tek bir görüntüden sonra süreci metin tabanlı bilgi getirme (retrieval) kısayollarına indirgemesini engelleyerek, kanıtların birden çok görüntü ve harici kaynak arasına dağıtıldığı görevleri zorunlu kılar.
  - Değerlendirilen son teknoloji çok modlu arama ajanları, girdi görüntü sayısı (kardinalitesi) arttıkça belirgin bir başarım düşüşü sergilemektedir.
  - Kıyaslama sonuçları, modellerin özellikle görüntüler arası bağlam kurma (cross-image grounding), çok adımlı planlama ve görsel araç kullanımı yeteneklerinde kritik başarısızlıklar yaşadığını ortaya koymaktadır.

**Teknik Derinlik & Mimari:**
MI-MMSearch, literatürdeki tekil görüntüye ve ardından tamamen metin tabanlı bilgi getirmeye dayanan mimari sınırları zorlamak amacıyla geliştirilmiştir. Çok modlu ajan sistemleri genelde görsel girdiyi sadece bir metin arama sorgusu üretmek için görsel ipucu olarak kullanmakta, bu durum modelin asıl akıl yürütme yükünü metin uzayına kaydırmasına yol açmaktadır. MI-MMSearch, çapraz görüntü kanıt birleştirme (cross-image evidence aggregation), görsel anlam belirsizliğini giderme (visual disambiguation) ve dağıtık görsel bağlam üzerinde mantık yürütme gereksinimlerini modele dayatır. Veri kümesi, harici bilgi kaynakları ile doğrudan görsel veriler arasında iki yönlü bir bağımlılık kurarak modellerin tekil görüntülü veya salt metinsel kısayollar kullanmasını engeller. Yapılan testler, görsel kardinalite arttıkça modellerin dikkat mekanizmalarında görsel hizalama kaybı yaşadığını ve çok modlu araç çağırma adımlarında planlama hatalarının katlanarak arttığını deneysel olarak kanıtlamaktadır.

**Sektörel Etki & Anlamı:**
Gelişmiş yapay zeka araştırmacılarının ve arama motoru mimarlarının hedeflediği otonom 'derin araştırma' (deep research) sistemleri, gerçek dünyada genellikle birden fazla görsel dokümanın, diyagramın veya görüntünün eş zamanlı analizini gerektirir. MI-MMSearch, mevcut MLLM ajanlarının çoklu görsel akıl yürütmede sanıldığından daha kırılgan olduğunu ve metin odaklı geri getirme yöntemlerinin yetersiz kaldığını göstermektedir. Bu kıyaslama seti, geleceğin arama ajanlarında görsel bağlamın sadece girdi katmanında değil, çıkarım ve araç kullanım zincirinin tamamında korunmasını sağlayacak mimari yenilikleri teşvik etmektedir.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.17347v1](http://arxiv.org/abs/2612.17347v1)

---

### [PhysHow: Prosedürel Metinleri Otonom Simülasyon Deneyimine Dönüştüren Fiziksel Doğrulama Mimarisi](http://arxiv.org/abs/2612.17324v1)
**Öne Çıkanlar:**
  - Fiziksel 'Başarısızlıktan Geçişe' (Fail-to-Pass) Denetimi: Robot hareketsizken hedefin ulaşılamaz kalması ve kapalı döngü uzman bir politikanın görevi her örneklemde tamamlaması kriteriyle insan denetimi gerektirmeden %90'ın üzerinde fiziksel geçerlilik elde edildi.
  - PhysHow-Studio Kıyaslama Platformu: Web tabanlı kılavuzlardan türetilen 500 simülasyon ortamı oluşturuldu; sınır ajan modellerinin bu ortamda başlangıçta en fazla %28,9 başarı yakalayabildiği belirlendi.
  - Sıfır İnsan Müdahalesiyle Model Gelişimi: PhysHow-Studio pratikleri, iki modelin görülmemiş görevlerdeki başarı ortalamasını %25,0'dan %37,5'e yükseltirken, otomatik üretilen uzman gösterimleri teleoperasyona gerek kalmadan bir pi_0.5 politikasını %0'dan %14,5 başarıya taşıdı.
  - Gerçek Dünya Aktarımı (Sim-to-Real): Tüp yerleştirme testlerinde otonom ajanlar 5 denemenin 5'inde de tam başarı göstererek insan yönlendirmeli temel modelin (3/5) önüne geçti ve işlem süresini yarıdan fazla kısalttı.

**Teknik Derinlik & Mimari:**
PhysHow, yazılım ajanlarının birim testleriyle kendi kendine hata ayıklama yeteneğini fiziksel simülasyon alanına taşımaktadır. Sistem, prosedürel bir metin kılavuzunu alarak bir kodlama ajanı vasıtasıyla sahne tanımını, güvenlik kısıtları içeren alt hedefleri ve fiziksel etkileşim kurallarını programatik olarak üretir. Ortamın doğruluğu, 'fiziksel başarısızlıktan geçişe' (physical fail-to-pass) adı verilen iki aşamalı bir otomasyon döngüsüyle garanti edilir: Robot hareketsizken (no-op) hedef durumun tetiklenmemesi sağlanarak sahte pozitifler engellenir ve simüle edilmiş bir kapalı döngü uzman politikasının tüm varyasyonlarda hedefe ulaşabilmesi şart koşulur. Simülasyon tanılamalarından (diagnostics) beslenen ajan, ortam parametrelerini ve kısıtları iteratif olarak düzelterek fiziksel çelişkileri giderir. Elde edilen sentetik ortamlardan toplanan uzman yörüngeleri, robotik politikaların hem pekiştirmeli öğrenme hem de davranış klonlama aşamalarında insan veri toplama darboğazı olmadan eğitilmesini sağlar.

**Sektörel Etki & Anlamı:**
Geleneksel robotik öğrenme, pahalı ve ölçeklenmesi imkansız insan teleoperasyon verilerine bağımlıdır. PhysHow, internetteki yüz binlerce prosedürel kılavuz metnini doğrulanabilir ve etkileşimli fiziksel simülasyon ortamlarına dönüştürerek veri kıtlığı problemini kökten çözmeyi hedefler. Sistemin gerçek dünyada insan rehberliğine ihtiyaç duymadan sıfırdan görev icra edebilmesi ve görev sürelerini dramatik şekilde düşürmesi, otonom robotik ajanların metin tabanlı bilgiyi doğrudan eyleme dökebileceği ölçeklenebilir bir temel model ekosistemine zemin hazırlamaktadır.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.17324v1](http://arxiv.org/abs/2612.17324v1)

---

### [SoPhy: Öz-Damıtma ile Fiziksel Olarak Tutarlı Video Üretimi](http://arxiv.org/abs/2612.17344v1)
**Öne Çıkanlar:**
  - SoPhy, harici video anlama modellerine bağımlı kalmadan, video difüzyon modellerinin kendi iç dinamiklerinden yararlanarak fiziksel tutarlılığı artıran bir öz-damıtma (self-distillation) çerçevesi sunmaktadır.
  - Seyrek anahtar kareler (sparse keyframes) ile koşullandırılan video interpolasyon modellerinin fiziksel dinamikleri daha doğru modellediği gözleminden hareket edilmektedir.
  - Öğretici (teacher) model, anahtar kare interpolasyonu ile eğitilirken; anahtar kare bilgisi almayan öğrenci (student) modele ara katman öznitelikleri arasındaki ikili ilişkiler (pairwise relations) hizalanarak bilgi aktarılır.
  - Öğretici model, öğrencinin ağırlıklarının Üstel Hareketli Ortalaması (EMA) ile dinamik olarak güncellenerek fiziksel tutarlılık kazanımlarının döngüsel olarak pekiştirilmesi sağlanır.
  - Geliştirilen yöntem, büyük önceden eğitilmiş harici modeller kullanan temsil hizalama (representation alignment) taban çizgilerini geride bırakarak daha üstün fiziksel doğruluk sergilemiştir.

**Teknik Derinlik & Mimari:**
Video difüzyon modelleri yüksek görsel gerçekçilik sağlasa da karmaşık hareket ve etkileşim mekaniklerinde fizik kurallarını ihlal edebilmektedir. SoPhy mimarisi, anahtar kare tabanlı interpolasyon süreçlerinin doğal bir fiziksel kısıt ve yönlendirme sağladığı hipotezine dayanır. Algoritmik süreçte önceden eğitilmiş bir video difüzyon modeli önce seyrek anahtar kare interpolasyonuna uyarlanarak 'öğretici' model haline getirilir. Anahtar kare koşullandırmasından yoksun standart metin/video üretim öğrencisi, bu öğretici modelin ara katman tensörlerindeki ilişkisel yapıyı taklit edecek şekilde eğitilir. Burada doğrudan öznitelik kopyalama yerine, ara katman aktivasyonlarının ikili korelasyon matrisleri (pairwise relations) hizalanır; bu sayede temsil uzayındaki fiziksel hareket ilişkileri korunur. Eğitimin kararlılığını sağlamak ve damıtma kalitesini sürekli artırmak için öğretici model dondurulmaz; öğrenci parametrelerinin üstel hareketli ortalaması (EMA) alınarak kademeli şekilde güncellenir.

**Sektörel Etki & Anlamı:**
Geleneksel yaklaşımlar, fiziksel tutarlılık kazandırmak amacıyla genellikle devasa boyutlardaki ayrı video anlama modellerinden (örneğin hareket tahmin veya derinlik modelleri) yararlanmakta, bu da yüksek çıkarım ve eğitim maliyetine, aynı zamanda temsil uzayı uyumsuzluklarına yol açmaktadır. SoPhy'nin modeli kendi kendine rehberlik eden bir sistem haline getirmesi, harici model bağımlılığını ortadan kaldırarak hesaplama verimliliği sağlar. Bu yaklaşım; robotik simülasyonlar, otonom sürüş dünya modelleri ve oyun motorları için fizik motorlarına ihtiyaç duymadan gerçeğe yakın fiziksel dinamiklere sahip sentetik veri üretilmesinde kritik bir kilometre taşıdır.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.17344v1](http://arxiv.org/abs/2612.17344v1)

---

### [RhoVER: Biyolojik Sistemlerin Kuantum Tabanlı Modellenmesi için Eşdeğişkin Elektron Yoğunluğu Öğrenimi](http://arxiv.org/abs/2612.17340v1)
**Öne Çıkanlar:**
  - RhoVER (Rho Via Equivariant Representations) mimarisi, atomik koordinatlardan doğrudan küçük moleküllerin ve proteinlerin elektron yoğunluklarını ab initio doğruluk seviyesinde tahmin eder.
  - Denge yapılarının %99'undan fazlasında tek adımlı elektronik yapı enerjilerinde kimyasal hassasiyete ulaşılmıştır.
  - Viriyal teoremine dayalı yörüngesiz (orbital-free) yaklaşım ve yaklaşık sözde-potansiyeller (pseudopotentials) sayesinde, milyarlarca atoma kadar ölçeklenebilen doğrusal karmaşıklıkta (O(N)) ve milisaniye mertebesinde enerji hesaplamaları sağlanır.
  - HIV kapsidine bağlanan lenakapavir ilacının kovalent olmayan etkileşimlerini doğru yakalamış; X-ışını kristalografisinde geleneksel küresel-atom modellerinin ötesine geçerek elektron kırınımı verilerinde daha önce saptanamayan bir hidrojen bağını açığa çıkarmıştır.

**Teknik Derinlik & Mimari:**
RhoVER çerçevesi, kuantum mekaniğindeki Hohenberg-Kohn teoreminden yararlanarak temel durum özelliklerinin tamamını kodlayan elektron yoğunluğunu (rho) eşdeğişkin (SO(3)/SE(3) equivariant) sinir ağı temsilleriyle doğrudan atomik koordinatlardan türetir. Geleneksel Yoğunluk Fonksiyoneli Teorisi (DFT) hesaplamalarında darboğaz oluşturan öz-uyumlu alan (SCF) döngülerini ve dalga fonksiyonu/orbital hesaplamalarını devreden çıkarır. Bunun yerine, viriyal teoreminden faydalanan yörüngesiz (orbital-free) bir türetimle birlikte seyreltilmiş yerel potansiyelleri entegre ederek hesaplama karmaşıklığını O(N^3) seviyesinden doğrusal ölçeğe (O(N)) indirir. Bu mimari yaklaşım, modele spesifik hedef özellikler (dipol momenti, bağlanma enerjisi vb.) için ayrı ayrı ince ayar (fine-tuning) yapma zorunluluğunu ortadan kaldırmakta; doğrudan fiziksel yoğunluk tensörü üzerinden tüm gözlemlenebilir parametrelerin türetilmesine olanak tanımaktadır.

**Sektörel Etki & Anlamı:**
Hesaplamalı biyoloji ve yapısal biyofizikte kuantum hassasiyeti bugüne kadar yüksek çıkarım maliyetleri nedeniyle yalnızca birkaç yüz atomluk küçük sistemlerle sınırlı kalmıştır. RhoVER, ab initio doğruluğunu milyarlarca atomdan oluşan makromoleküler protein komplekslerine ve viral kapsitlere taşıyarak yapısal iyileştirme (structure refinement) ve rasyonel ilaç tasarımında yeni bir paradigma başlatmaktadır. Standart kaba kuvvet alanlarının (force-fields) kaçırdığı zayıf hidrojen bağları ve kutuplanma etkileri artık milisaniyeler içinde simüle edilebilmekte, bu da deneysel kristalografi ve kriyojenik elektron mikroskobisi analizlerinin doğrudan kuantum tabanlı doğrulanmasını mümkün kılmaktadır.

📎 *Kaynak Bağlantısı:* [http://arxiv.org/abs/2612.17340v1](http://arxiv.org/abs/2612.17340v1)


---

## 🛠️ Araçlar, Modeller ve Açık Kaynak (Tooling, Frameworks & Releases)
### [Zyphra, Kendi Kendini Speküle Eden ZAYA1.5-8B-Diffusion Modelini Duyurdu: 1,3B Aktif Parametre ile 2,1 Kata Kadar Hızlı Çıkarım](https://www.marktechpost.com/2026/12/11/zyphra-zaya1-5-8b-diffusion-release/)
**Öne Çıkanlar:**
  - 8,8 milyar toplam ve 1,3 milyar aktif parametreli (16 uzman, top-1 yönlendirme) MoE mimarisi, tek bir ileri geçişte (forward pass) hem difüzyon tabanlı taslak üretimini hem de otoregresif doğrulamayı gerçekleştirir.
  - NVIDIA B200 üzerinde FP8 formatında tekil isteklerde saniyede 1.215 belirteç üreterek standart otoregresif kod çözmeye kıyasla 2,1 kat hızlanma sağlar.
  - SWE-bench Verified kıyaslamasında %61,1 başarım göstererek 33B Laguna XS 2.1'i geride bırakmış ve 16'lı değerlendirme setinde %49,5 ortalama ile 32B Nemotron 3.5 Lightning seviyesine ulaşmıştır.
  - Açık ağırlıklar Apache 2.0 lisansı altında Hugging Face üzerinde yayımlanmış olup vLLM altyapısında Blackwell, H200 ve AMD MI355X için sıfırıncı gün desteği sunulmuştur.

**Teknik Derinlik & Mimari:**
ZAYA1.5-8B-Diffusion, ZAYA1 temel kontrol noktasından türetilen 40 katmanlı ve katman başına 16 uzmanlı (top-1 seyreltilmiş yönlendirme) bir Uzmanlar Karışımı (MoE) mimarisidir. Modele eklenen 0,67B parametrelik difüzyon taslak kafaları ile toplam kontrol noktası boyutu 9,5B parametreye ulaşır. Geleneksel spekülatif kod çözme yaklaşımlarının aksine harici bir küçük taslak model gerektirmez; tek bir ağırlık kümesi üzerinden 'öz-spekülatif' (self-speculative) çıkarım yapar. Her ileri geçiş iki bölmeden oluşur: nedensel olarak doğrulanan bir çapa belirteç ve 7 taslak belirteç ile bir sonraki taslağı beslemek üzere tek adımlı maskeli difüzyonla doldurulan 16 maske belirtecinden oluşan bir tuval (canvas). DSpark tabanlı küçük bir Markov kafası taslak logitlerini düzeltir ve geçiş başına ortalama 2,2 taslak kabul edilerek tek bir geçişte yaklaşık 3,2 belirteç taahhüt edilir. Model eğitimi; maskeli blok çapraz entropi kaybı ile sürekli ön eğitim, depo düzeyinde kod ve ajan etkileşimlerini kapsayan ara eğitim ve muhakeme uzmanlarının birleştirilip damıtıldığı aşamalı pekiştirmeli öğrenme (RL) olmak üzere 3 aşamada tamamlanmıştır.

**Sektörel Etki & Anlamı:**
Ajan tabanlı yazılım mühendisliği iş akışlarında en büyük kısıt, ardışık token üretiminin getirdiği bellek bant genişliği darboğazı ve çıkarım gecikmesidir. ZAYA1.5, ikincil bir taslak model çalıştırmanın yarattığı bellek ayak izi ve senkronizasyon karmaşıklığını ortadan kaldırarak tek bir ağ mimarisinde difüzyon hızlandırması sağlar. Yalnızca 1,3 milyar aktif parametre gibi son derece düşük bir hesaplama maliyetiyle 30B üzeri modellerle (SWE-bench üzerinde Laguna XS 2.1 ve Nemotron 3.5 Lightning) yarışabilmesi, üretim ortamlarındaki otonom kodlama ajanlarının çıkarım maliyetini ve döngü gecikmesini ciddi oranda düşürme potansiyeli taşır.

📎 *Kaynak Bağlantısı:* [https://www.marktechpost.com/2026/12/11/zyphra-zaya1-5-8b-diffusion-release/](https://www.marktechpost.com/2026/12/11/zyphra-zaya1-5-8b-diffusion-release/)

---

### [Sakana AI AutoSim Turns Physical Data Into Executable Simulation Code](https://www.marktechpost.com/2026/12/10/sakana-ai-autosim-agents-write-simulators-from-data/)
**Öne Çıkanlar:**
  - Sakana AI AutoSim Turns Physical Data Into Executable Simulation Code: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Sakana AI released AutoSim, an open-source framework where coding agents write readable physics simulators from data. It posted the lowest final-step error on 9 of 20 datasets, ahead of ShinkaEvolve and DISCO. The post Sakana AI AutoSim Turns Physical Data Into Executable Simulation Code appeared first on MarkTechPost .

**Sektörel Etki & Anlamı:**
Research alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://www.marktechpost.com/2026/12/10/sakana-ai-autosim-agents-write-simulators-from-data/](https://www.marktechpost.com/2026/12/10/sakana-ai-autosim-agents-write-simulators-from-data/)


---

## 📚 Kaynak Rehberi ve Orijinal Bağlantılar
| # | Başlık | Kaynak | Doğrudan Link |
|---|---|---|---|
| 1 | Zyphra, Kendi Kendini Speküle Eden ZAYA1.5-8B-Diffusion Modelini Duyurdu: 1,3B Aktif Parametre ile 2,1 Kata Kadar Hızlı Çıkarım | `www.marktechpost.com` | [İncele](https://www.marktechpost.com/2026/12/11/zyphra-zaya1-5-8b-diffusion-release/) |
| 2 | Mini-Frontier-Lab: Yapay Zeka Ajanlarının Sıfırdan Dil Modeli Eğitimi ve Otonom Araştırma Yeteneklerinin Ölçümü | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.17333v1) |
| 3 | Politika İçi Öz Damıtma ve Akıl Yürütme Çöküşü: Düşünce Süreçlerinin Otomasyonu ve Güvenlik Açıkları | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.17319v1) |
| 4 | Sakana AI AutoSim Turns Physical Data Into Executable Simulation Code | `www.marktechpost.com` | [İncele](https://www.marktechpost.com/2026/12/10/sakana-ai-autosim-agents-write-simulators-from-data/) |
| 5 | MI-MMSearch: Çoklu Görüntü Tabanlı Ajan Araması İçin Görsel Odaklı Kıyaslama Testi | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.17347v1) |
| 6 | PhysHow: Prosedürel Metinleri Otonom Simülasyon Deneyimine Dönüştüren Fiziksel Doğrulama Mimarisi | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.17324v1) |
| 7 | SoPhy: Öz-Damıtma ile Fiziksel Olarak Tutarlı Video Üretimi | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.17344v1) |
| 8 | RhoVER: Biyolojik Sistemlerin Kuantum Tabanlı Modellenmesi için Eşdeğişkin Elektron Yoğunluğu Öğrenimi | `arxiv.org` | [İncele](http://arxiv.org/abs/2612.17340v1) |

---
*Bu rapor LangGraph ve AI Multi-Agent StateGraph mimarisi ile her sabah otomatik olarak üretilmektedir.*
