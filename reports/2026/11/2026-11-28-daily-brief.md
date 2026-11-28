# 🤖 Yapay Zeka Günlük İstihbarat Bülteni — 2026-11-28

> 📅 **Tarih:** 2026-11-28 | 🌐 **Dil:** Türkçe | ⚡ **Durum:** Otomatik Raporlandı

## ⚡ Yönetici Özeti (TL;DR)
İşte günün en kritik 3 teknik gelişmesi ve yönetici özeti:

* **Ant Group'tan Devasa Açık Ağırlıklı MoE Hamlesi:** Toplam 560 milyar parametreye ve token başına 25 milyar aktif parametreye sahip LingSante-3.1-flash modeli açık ağırlıklı (open-weight) olarak yayımlandı; bu durum, büyük ölçekli modellerde çıkarım (inference) maliyetlerini ve hesaplama (compute) verimliliğini düşürmek isteyen altyapı liderleri için güçlü bir alternatif sunuyor.
* **Yapay Zeka Tedarik Zincirinde Kritik Güvenlik Uyarısı:** Hugging Face üzerinde barındırılan ve kötü amaçlı yazılım (malware) içeren GGUF formatındaki modellerin 2400'den fazla kurbana ulaşması, açık kaynaklı yapay zeka modellerinin yerel sistemlere ve kurumsal altyapılara entegre edilmeden önce sıkı güvenlik denetimlerinden geçirilmesi gerektiğini gösteriyor.
* **Dağıtık Ajan Altyapısında Yeni Dönem (Fleetlayer):** Çoklu makineler üzerinde geniş çaplı yapay zeka ajanlarını çalıştırmayı hedefleyen Fleetlayer çatısı, otonom ajan ekosisteminde bilgi işlem yükünü dağıtmak ve altyapı orkestrasyonunu optimize etmek isteyen mühendislik ekipleri için ölçeklenebilir bir zemin hazırlıyor.

---

## 🔬 Araştırma ve Çığır Açan Gelişmeler (Research & Breakthroughs)
### [Ant Group Releases LingSante-3.1-flash: An Open-Weight MoE Model with 560B Total Parameters and 25B Activations per Token](https://www.marktechpost.com/2026/11/28/ant-group-lingsante-3-1-flash-open-source-medical-ai/)
**Öne Çıkanlar:**
  - Ant Group Releases LingSante-3.1-flash: An Open-Weight MoE Model with 560B Total Parameters and 25B Activations per Token: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Ant Group's Afu team open-sourced LingSante-3.1-flash, a 560B-parameter MoE medical AI model with 25B active parameters, a 1M-token context and an MIT license. It ranks first among open models on InclusionMed. The post Ant Group Releases LingSante-3.1-flash: An Open-Weight MoE Model with 560B Total Parameters and 25B Activations per Token appeared first on MarkTechPost .

**Sektörel Etki & Anlamı:**
LLM Release alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://www.marktechpost.com/2026/11/28/ant-group-lingsante-3-1-flash-open-source-medical-ai/](https://www.marktechpost.com/2026/11/28/ant-group-lingsante-3-1-flash-open-source-medical-ai/)


---

## 🛠️ Araçlar, Modeller ve Açık Kaynak (Tooling, Frameworks & Releases)
### [GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400 Victims](https://malspark.com/blog/malicious-gguf-models-hugging-face/)
**Öne Çıkanlar:**
  - GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400 Victims: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Article URL: https://malspark.com/blog/malicious-gguf-models-hugging-face/ Comments URL: https://news.ycombinator.com/item?id=50676752 Points: 10 # Comments: 1

**Sektörel Etki & Anlamı:**
Industry alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://malspark.com/blog/malicious-gguf-models-hugging-face/](https://malspark.com/blog/malicious-gguf-models-hugging-face/)

---

### [Show HN: Fleetlayer – Framework for running many AI agents on multiple machines](https://fleetlayer.ai/)
**Öne Çıkanlar:**
  - Show HN: Fleetlayer – Framework for running many AI agents on multiple machines: Gelişme detayları inceleniyor.
  - Detaylı teknik metin için kaynak bağlantısına başvurunuz.

**Teknik Derinlik & Mimari:**
Hi HN! I ran into many problems when I started running lots of Claude Code sessions in parallel. I quickly ran out of usage, so I signed up for more Claude subs (which Anthropic terms allow.) Running so many different accounts meant that I couldn't use claude.ai artifacts anymore, because the browser has to be signed in to the same account in order to access them. It's a pain to keep signing in and out of accounts. This also broke the Claude in Chrome extension because that can also only be signed into a single account. Then I needed to manage AI agents that run on my laptop, a VM on my laptop, and multiple VMs on my home server. Claude Code has a messaging feature which is very useful, but agents can't see each other when they run on different machines. The Claude in Chrome extension only works for agents running on the same machine, so my remote agents couldn't help me with anything in the browser. It's really handy when they can access services that I'm already signed into. I set out to solve all of these problems and I ended up building Fleetlayer. It's a control plane and a node binary that you run on all your machines and VMs to connect them all together. It connects to Herdr

**Sektörel Etki & Anlamı:**
Tooling alanında yapay zeka ekosistemi için dikkate değer bir gelişme.

📎 *Kaynak Bağlantısı:* [https://fleetlayer.ai/](https://fleetlayer.ai/)


---

## 📚 Kaynak Rehberi ve Orijinal Bağlantılar
| # | Başlık | Kaynak | Doğrudan Link |
|---|---|---|---|
| 1 | Ant Group Releases LingSante-3.1-flash: An Open-Weight MoE Model with 560B Total Parameters and 25B Activations per Token | `www.marktechpost.com` | [İncele](https://www.marktechpost.com/2026/11/28/ant-group-lingsante-3-1-flash-open-source-medical-ai/) |
| 2 | GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400 Victims | `malspark.com` | [İncele](https://malspark.com/blog/malicious-gguf-models-hugging-face/) |
| 3 | Show HN: Fleetlayer – Framework for running many AI agents on multiple machines | `fleetlayer.ai` | [İncele](https://fleetlayer.ai/) |

---
*Bu rapor LangGraph ve AI Multi-Agent StateGraph mimarisi ile her sabah otomatik olarak üretilmektedir.*
