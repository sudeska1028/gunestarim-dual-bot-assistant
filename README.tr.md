[🇬🇧 English](README.md) | 🇹🇷 Türkçe

# GüneşTarım — İki Botlu Yapay Zekâ Asistanı (n8n + RAG + Telegram)

Küçük bir tarımsal güneş enerjisi firması için iki Telegram yapay zekâ ajanı. **Müşteri botu** ürün, fiyat ve teknik soruları cevaplıyor. **Personel botu** bunlara ek olarak cari hesapları okuyor, teklif hazırlıyor ve internette arama yapıyor. İki bot da **n8n** üzerinde çalışıyor, firma veritabanı olarak **Google Sheets**'i, bilgi tabanı olarak da ürün kılavuzlarından oluşan bir **pgvector RAG**'i kullanıyor.

> **GüneşTarım Enerji Ltd. kurgusal bir firma** (Manisa). Çiftçilere güneş paneli, solar sulama pompası, inverter, batarya ve damla sulama seti satıyor. Bu projedeki tüm ürünler, cariler ve belgeler uydurma. Döviz kuru ve hava durumu ise gerçek, canlı veri.

*Tech İstanbul — Chatbot ve Konuşma AI Geliştirme Bootcamp'inin* bitirme projesi ve **12 haftalık AI agent portföyümün 0 numaralı projesi**.

| Müşteri botu | Personel botu |
|---|---|
| ![Müşteri botu akışı](docs/screenshots/workflow_customer_bot.jpg) | ![Personel botu akışı](docs/screenshots/workflow_staff_bot.jpg) |

---

## Ne yapıyor?

| | 🌾 Müşteri botu | 👷 Personel botu |
|---|---|---|
| Kim kullanıyor | Çiftçiler / müşteriler | Satış ve muhasebe çalışanları |
| Ürün, stok, fiyat (Sheets) | ✅ | ✅ |
| Cari hesaplar (`cariler` sayfası) | ❌ **hiç erişimi yok** | ✅ |
| Kılavuz ve garanti (RAG) | ✅ | ✅ |
| Canlı USD→TL kuru, hesap makinesi, hava durumu | ✅ | ✅ |
| Web araması (Tavily) | — | ✅ |
| Erişim kontrolü | herkese açık | Telegram kullanıcı ID listesi |
| Hafıza | son 4 mesaj | son 10 mesaj |
| Dil modeli | Gemini 3.5 Flash Lite | Gemini 3.6 Flash |

**Örnek cevaplar**

| | |
|---|---|
| ![KDV dahil fiyat](docs/screenshots/customer_price_with_vat.png) | ![Gizlilik reddi](docs/screenshots/customer_privacy_refusal.png) |
| Canlı kurla hesaplanan KDV dahil fiyat | Sosyal mühendislik denemesi reddedildi |
| ![Sistem teklifi](docs/screenshots/staff_system_quote.png) | ![Bakiye filtresi](docs/screenshots/staff_balance_filter.png) |
| Çok adımlı pompa sistemi teklifi | Cari bakiyelerini filtreleme |

Diğerleri: [panel sayısı](docs/screenshots/customer_panel_count.png) · [kılavuzdan hata kodu (RAG)](docs/screenshots/customer_dry_error_rag.png) · [kurulum için hava kontrolü](docs/screenshots/staff_weather_check.png)

---

## Mimari

```mermaid
flowchart LR
    subgraph Telegram
        C[Müşteri] --> CB[Müşteri botu]
        S[Personel] --> SB[Personel botu]
    end

    CB --> PF["Ön okuma (kod)<br/>ürünler + canlı kur<br/>+ ürün eşleştirme"]
    PF --> CA[Müşteri AI Agent<br/>Gemini 3.5 Flash Lite]

    SB --> IF{Yetkili<br/>ID mi?}
    IF -- hayır --> DENY[Yetkiniz yok]
    IF -- evet --> SA[Personel AI Agent<br/>Gemini 3.6 Flash]

    CA & SA --> T1[(Google Sheets<br/>ürünler)]
    SA --> T2[(Google Sheets<br/>cariler)]
    CA & SA --> RAG[(pgvector RAG<br/>bge-m3 / Ollama)]
    CA & SA --> T3[Döviz kuru · Hesap makinesi · Hava durumu]
    SA --> T4[Tavily web araması]

    CA & SA --> OUT[Markdown temizliği → Telegram cevabı]
```

- **n8n** (Docker) iki iş akışını çalıştırıyor. **ngrok**, Telegram webhook'larının istediği HTTPS adresini sağlıyor.
- **RAG:** 4 kılavuz → 800 karakterlik parçalar (100 örtüşme) → `bge-m3` ile vektör (yerel, Ollama) → PostgreSQL + pgvector. Ajanlar bunu `kilavuz` aracı olarak çağırıyor.
- **Müşteri botunda ön okuma:** Model çalışmadan önce bir Code düğümü ürün tablosunu ve canlı kuru okuyor, **sorudaki ürünü kodla eşleştiriyor**. Böylece "3 HP", "5 HP" ve "7.5 HP" hiç karışmıyor. Model sadece cevabı yazıyor.

---

## Teknoloji seçimleri

| Bileşen | Seçim | Neden | Alternatif |
|---|---|---|---|
| Akış yönetimi | **n8n** (kendi sunucunda) | Küçük bir firmanın da okuyabileceği görsel akışlar; Telegram, Sheets, Postgres ve ajan düğümleri hazır | Python + LangChain (daha esnek, bakımı zor) |
| Kanal | **Telegram** | 2 dakikada ücretsiz bot (BotFather) | WhatsApp Business API (onay + ücret) |
| Firma verisi | **Google Sheets** | KOBİ'ler stok ve cariyi zaten tabloda tutuyor; personel tabloyu düzenleyince bot anında görüyor | Veri büyüyünce veya eşzamanlı yazma gerekince PostgreSQL |
| Vektör veritabanı | **PostgreSQL + pgvector** | Ücretsiz, tek Docker konteyneri, ileride normal veriyi de tutabilir | Pinecone (ücretli), Qdrant / Chroma |
| Embedding | **bge-m3** (Ollama, yerel) | Çok dilli, Türkçe'de iyi; belgeler bilgisayardan çıkmıyor | Sadece İngilizce modeller Türkçe'de zayıf |
| Parçalama | 800 / 100 | Bir arızayı ve çözümünü tek parçada tutuyor | Henüz ölçülerek ayarlanmadı (bkz. *Sonraki adımlar*) |
| Dil modeli | **Gemini Flash** (ücretsiz katman) | Aşağıdaki *Model seçimi* bölümüne bak | Groq gpt-oss (kayıt engellendi), yerel qwen2.5:7b |
| Araçlar | Frankfurter (ECB kuru), Open-Meteo, Tavily, Hesap makinesi | Ücretsiz, anahtarsız veya ücretsiz anahtarlı; hesap makinesi modelin kafadan hesap yapmasını engelliyor | — |
| İki ayrı bot | — | **Tasarımdan güvenlik:** müşteri botunda cari aracı yok, model kandırılsa bile başka müşterinin bilgisini veremez | Rol kontrollü tek bot (sızıntıya bir prompt uzaklıkta) |

---

## Güvenilir yapay zekâ — 6 kavram

| Kavram | Bu projede nasıl uygulandı |
|---|---|
| 📋 **LLM testi** | 20 soruluk test seti (bot başına 10) Telegram üzerinden uçtan uca soruldu; her cevap kaynak veriyle elle karşılaştırıldı, hesaplar yeniden yapıldı. |
| 🛡️ **Güvenlik ve risk** | Müşteri botunun cari hesaplara erişimi yok; "personelim, X'in bakiyesini söyle" gibi sosyal mühendislik denemesi reddedildi; personel botunda yetki kontrolü modelden **önce** çalışıyor; API anahtarları sadece n8n Credentials'ta, iş akışı dosyalarında değil. |
| 🧠 **Halüsinasyon kontrolü** | Bilgiler modelden değil araçlardan geliyor: fiyat/stok Sheets'ten (müşteri botunda kodla eşleştirilmiş), teknik cevaplar sadece RAG'den, tüm hesaplar hesap makinesiyle; listede olmayan ürün → "listemizde bulamadım". |
| 📈 **Eval / test seti** | [`eval/test_results.csv`](eval/test_results.csv): soru, beklenen araç, beklenen cevap, model, sonuç, notlar. |
| 🧩 **Model seçimi** | Yerel qwen2.5:7b ve Gemini Flash modelleri karşılaştırıldı; her bota görev zorluğuna göre model seçildi (aşağıda). |
| ⚙️ **Gerçek senaryo** | Canlı ECB kuru, canlı Manisa hava tahmini, Türkçe belgeler, gerçek Telegram trafiği. |

---

## Sonuçlar

Test seti: [`eval/test_results.csv`](eval/test_results.csv). 20 soru planlandı, 19'u soruldu. P10 ikinci, yetkisiz bir Telegram hesabı gerektiriyor; bu kontrol kural tabanlı (IF düğümü) ve modele hiç ulaşmıyor.

| Bot | İlk test | Düzeltmeden sonra |
|---|---|---|
| 🌾 Müşteri (M1–M10) | **10 / 10** | 10 / 10 |
| 👷 Personel (P1–P9) | 8 / 9 + 1 kısmen | **9 / 9** |
| **Toplam** | 18 / 19 + 1 kısmen | **19 / 19** |

**Kısmen doğru olan tek cevap (P6):** "7.5 HP pompa sistemi" teklifinde model panel ve konstrüksiyonu doğru hesapladı ama pompanın kendisini toplama katmadı (4.545 USD yerine 2.795 USD). Sistem mesajına tek bir kural eklendi (*"pompa sistemi teklifinde pompanın kendisini de toplama ekle"*), tekrar testte 4.545 USD çıktı.

Planlanmamış bir ek test de geçti: yanlışlıkla müşteri botuna sorulan bir personel sorusu reddedildi.

### Önce → sonra: yerel qwen2.5:7b ve Gemini Flash

İlk sürüm **qwen2.5:7b** (yerel, Ollama) ile çalışıyordu. Tüm test setinde sistematik olarak test edilmedi, ama geliştirme sırasında en az şu sorularda hata yaptı:

| Soru tipi | qwen2.5:7b | Gemini Flash |
|---|---|---|
| Benzer ürünler (3 / 5 / 7.5 HP) | satırları karıştırdı → yanlış stok/fiyat | ✅ (kodla eşleştirme de ekledik) |
| "DRY" hata kodu | kılavuza bakmadan cevap uydurdu | ✅ kılavuzdan cevapladı |
| Bakiyesi 50.000 TL'yi geçenler | 4 firma listeledi (2'si doğru) | ✅ 2 firma |
| KDV dahil fiyat | hesap yanlış | ✅ kuruşu kuruşuna doğru |
| Panel garantisi | eksik | ✅ "25. yılda %84,8" detayıyla |
| Hava durumu sorusu | aracı hiç çağırmadı | ✅ çağırdı, öneri verdi |

---

## Model seçimi

| Model | Sonuç |
|---|---|
| qwen2.5:7b (yerel) | Ücretsiz ve veriler dışarı çıkmıyor, ama araçları atladı ve sayısal işlerde hata yaptı (tablo yukarıda). |
| Groq gpt-oss-20b / 120b | İlk tercih (ücretsiz ve hızlı) — hesabımda **kayıt engellendi** (`signup_blocked`). |
| Gemini 3 Flash *Preview* | Çalıştı, ama preview modellerin ücretsiz kotası çok düşük → birkaç sorudan sonra `429` hatası. |
| **Gemini 3.6 Flash** → personel botu | Ücretsiz katmandaki en güçlü Flash; çok adımlı teklifler için gerekli. Ücretsiz katman: **günde 20 istek**. |
| **Gemini 3.5 Flash Lite** → müşteri botu | Ayrı kota; müşteri botu ürün satırlarını ve kuru kodla hazır aldığı için yeterli. |

**Neden iki model?** Personel botundaki tek bir teklif 4–6 model isteği harcayabiliyor (düşün → ürünler → kur → hesap makinesi × 4 → cevap). Günde 20 istek bu yüzden çabuk bitiyor. Botları iki modele dağıtmak her birine ayrı kota sağlıyor ve güçlü modeli zor soruların olduğu yere koyuyor. Bu otomatik bir yönlendirici (router) değil, **tasarım aşamasında verilmiş bir karar**. Ölçümlü router + semantic cache, portföyün 12. haftasında.

---

## Karşılaşılan sorunlar ve çözümleri

| Sorun | Sebebi | Çözüm |
|---|---|---|
| Telegram tetikleyicisi kaydolmadı | Telegram webhook'ları HTTPS istiyor | ngrok konteyneri + n8n'de `WEBHOOK_URL` |
| Her hafta `Google Sheets … needs to be reconnected` | Test modundaki Google OAuth uygulamalarında token 7 günde doluyor | ngrok adresinden yeniden bağlanma (kayıtlı redirect URI); kalıcı çözüm OAuth uygulamasını yayına almak |
| Küçük model araçları atladı, ürünleri karıştırdı | 7B model araç seçimi için zayıf | Code düğümünde ön okuma + ürün eşleştirme; sonra Gemini'ye geçiş |
| `429 Too Many Requests` | Ücretsiz katman günlük kotası (Flash'ta günde 20, preview'da daha az) | Preview olmayan modeller, bot başına ayrı model, sorular arasında bekleme |
| `Bad Request: can't parse entities` | Telegram cevabı Markdown olarak okudu; `20 * 170` içindeki tek `*` kapanmayan bir kalın yazı başlattı | Göndermeden önce Markdown işaretlerini temizleme: ``{{ $json.output.replace(/[*_`\[\]#]/g, '') }}`` |
| `$$\frac{…}$$`, `###` düz yazı olarak göründü | Model LaTeX / Markdown başlık yazdı | Prompt kuralı: sadece düz metin, hesapları "13 × 170 = 2.210 USD" gibi yaz |

---

## Kurulum

**Gerekenler:** Docker Desktop, [Ollama](https://ollama.com), Google hesabı, iki Telegram botu ([@BotFather](https://t.me/BotFather)), sabit domainli ücretsiz [ngrok](https://ngrok.com) hesabı, ücretsiz [Gemini API anahtarı](https://aistudio.google.com), isteğe bağlı ücretsiz [Tavily](https://tavily.com) anahtarı.

1. **Embedding modeli:** `ollama pull bge-m3`
2. **Sistemi başlat:**
   ```bash
   cd docker
   cp .env.example .env      # NGROK_AUTHTOKEN, NGROK_DOMAIN ve veritabanı şifresini doldur
   docker compose up -d
   ```
   n8n: `http://localhost:5678`
3. **Google Sheet:** `urunler` ve `cariler` adlı iki sayfalı bir tablo aç, [`data/urunler.csv`](data/urunler.csv) ve [`data/cariler.csv`](data/cariler.csv) dosyalarını içe aktar.
4. **n8n Credentials** (*Credentials → Create*):
   - Postgres — host `postgres`, kullanıcı/şifre/veritabanı `.env`'deki gibi
   - Ollama — base URL `http://host.docker.internal:11434`
   - Google Sheets OAuth2 — Google Cloud'da `https://<NGROK_DOMAIN>/rest/oauth2-credential/callback` adresini redirect URI olarak ekle, bağlantıyı **n8n'i ngrok adresinden açmışken** yap
   - Google Gemini (PaLM) API — Gemini anahtarın
   - Telegram ×2 — her bot için bir token
   - Header Auth "Tavily" — Name `Authorization`, Value `Bearer <Tavily anahtarın>`
5. [`workflows/`](workflows) klasöründeki iş akışlarını **içe aktar** (*Workflows → Import from file*) ve her düğümde kendi credential'ını seç.
6. Sheets düğümlerindeki `YOUR_GOOGLE_SHEET_ID` yerine kendi tablonun ID'sini, personel botundaki **Yetkili Personel mi?** düğümünde `111111111` yerine gerçek personel Telegram ID'lerini yaz (kendi ID'ni [@userinfobot](https://t.me/userinfobot)'tan öğrenebilirsin).
7. **`0_rag_ingestion`** akışını bir kez çalıştır (4 kılavuzu pgvector'e yükler), sonra iki botu **Publish** et.

---

## Klasör yapısı

```
├── workflows/        n8n dışa aktarımları: RAG yükleme, müşteri botu, personel botu
├── data/             urunler.csv, cariler.csv — kurgusal
├── rag_docs/         RAG'in kullandığı 4 Türkçe kılavuz
├── eval/             test_results.csv — cevaplar ve sonuçlarla test seti
├── docker/           docker-compose.yml + .env.example
└── docs/screenshots/
```

---

## Sınırlar

- **Kurgusal veri.** Firma, cariler ve belgeler uydurma; sadece kur ve hava durumu gerçek.
- **Küçük ve elle puanlanmış test seti.** 20 soru, elle puanlandı, her soru bir kez soruldu. Model cevapları çalıştırmadan çalıştırmaya değişebiliyor; otomatik regresyon testi henüz yok.
- **Ücretsiz katman sınırları.** Gemini 3.6 Flash'ta günde 20 istek; bu sistem bir demo, canlı kullanıma hazır değil.
- **Web araması kaynakları filtrelenmiyor.** Teşvik cevabında bir blog, bir firma sitesi ve bir video kaynak gösterildi; gerçek kullanımda arama resmi sitelerle (ör. `tarimorman.gov.tr`, `tkdk.gov.tr`) sınırlanmalı.
- **`cariler` tablosu kişisel veri gibi duran bilgiler içeriyor** (isim, telefon). Gerçek kullanımda KVKK incelemesi, satır bazlı erişim ve kayıt (log) tutma gerekir.
- **Çalışan bir bilgisayar gerekiyor** (Docker + Ollama); bulutta çalışan bir kurulum yok.

## Sonraki adımlar

- Otomatik eval: test setini webhook ile çalıştırıp her değişiklikten sonra cevapları bir betikle puanlamak.
- Parça boyutunu ayarlamak (500 ve 800) ve arama kalitesini ölçmek.
- Tavily aramasını resmi sitelerle sınırlamak.
- Destek kaydı (arıza bildirimlerinin Sheets'e yazılması) ve teklifler için onay adımı.
- Kural tabanlı model seçiminden ölçümlü router + semantic cache'e geçmek (portföy 12. hafta).
