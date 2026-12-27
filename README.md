# Cumhuriyetin Kuruluşu Asistanı

Türkçe belgelere dayanarak soru cevaplayan bir RAG (Retrieval-Augmented Generation) asistanı. Cevabı belgelerden bulur, hangi bölüme dayandığını yazar, belgelerde olmayan bir şey sorulduğunda ise uydurmak yerine "Bu bilgi belgelerde yer almıyor." der.

Projede 5 arama yöntemi aynı 11 soruyla ölçülüp karşılaştırıldı.

> **Soru:** Türkiye Cumhuriyeti'nin ilk başbakanı kimdir?
> **Cevap:** Türkiye Cumhuriyeti'nin ilk başbakanı İsmet İnönü'dür [İsmet İnönü - Giriş].

## Sonuçlar

| Yöntem | Doğru bölüm ilk 3'te (Hit@3) | Doğru cevap | Soru başına LLM isteği |
|---|---|---|---|
| Temel (vektör arama) | 7 / 9 | 8 / 11 | 1 |
| Hybrid (BM25 + vektör) | 9 / 9 | 10 / 11 | 1 |
| Query rewriting | 8 / 9 | 11 / 11 * | 2 |
| **Reranking (seçilen)** | **9 / 9** | **11 / 11** | **1** |
| Tam hat (rewriting + reranking) | 9 / 9 | 11 / 11 | 2 |

Hit@3 yalnızca cevabı belgelerde olan 9 soruda ölçülür. Kalan 2 sorunun cevabı belgelerde yoktur ve asistanın bunu söylemesi beklenir.

\* Query rewriting, "Atatürk hangi kongrelere katıldı?" sorusunda yalnızca Erzurum'u söyledi, Sivas'ı atladı. Otomatik değerlendirme bunu doğru saydı.

**Neden reranking?** Bütün soruları soru başına tek LLM isteğiyle doğru cevapladı. Rewriting kullanan yöntemler iki istek harcıyor. Bedeli, ek bir modelin (`bge-reranker-v2-m3`) çalıştırılması.

## Nasıl çalışıyor?

1. **Belgeler:** 3 Vikipedi maddesi (yaklaşık 73 sayfa) başlıklarına göre bölünür, sonra 1000 karakterlik, 200 karakter örtüşmeli 309 parçaya ayrılır.
2. **Aday bulma:** BM25 (kelime) ve vektör araması (anlam) sekizer aday getirir.
3. **Reranking:** Cross-encoder adayları soruyla birlikte okuyup en uygun 3 parçayı seçer.
4. **Cevap:** Gemini yalnızca bu 3 parçaya dayanarak, kaynak göstererek cevap yazar.
5. **Arayüz:** Gradio sohbet ekranı.

**Araçlar:** LangChain, Chroma, `multilingual-e5-large`, `bge-reranker-v2-m3`, Gemini (`gemini-3.5-flash-lite`), Gradio

## Çalıştırma

1. `cumhuriyet_rag_asistani.ipynb` dosyasını Google Colab'da açın ve çalışma zamanı olarak GPU (T4) seçin.
2. [Google AI Studio](https://aistudio.google.com/apikey)'dan kendi Gemini API anahtarınızı alın.
3. Colab'da 🔑 Secrets bölümüne `GOOGLE_API_KEY` adıyla ekleyip notebook erişimini açın.
4. Hücreleri sırayla çalıştırın. Son hücre arayüzü açar.

Birebir aynı metinlerle çalışmak için `belgeler/` klasörünü önce Colab'a yükleyin. Klasör yoksa notebook maddelerin güncel halini Vikipedi'den indirir ve sonuçlar değişebilir.

Bu repoda API anahtarı yoktur, herkes kendi anahtarını kullanır.

## Sınırlar

- 11 soru küçük bir test kümesidir. 11/11, sistemin hiç yanılmadığı anlamına gelmez.
- Doğruluk, cevapta beklenen ifadenin geçip geçmediğine bakılarak ölçülür. Yarım cevap doğru sayılabilir (yukarıdaki kongre örneği).
- Asistan yalnızca bu 3 belgeyi bilir ve önceki mesajları hatırlamaz.

## Kaynak ve lisans

`belgeler/` klasöründeki metinler Türkçe Vikipedi'den alınmıştır ve [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.tr) ile lisanslıdır: [Türk Kurtuluş Savaşı](https://tr.wikipedia.org/wiki/Türk_Kurtuluş_Savaşı), [Mustafa Kemal Atatürk](https://tr.wikipedia.org/wiki/Mustafa_Kemal_Atatürk), [İsmet İnönü](https://tr.wikipedia.org/wiki/İsmet_İnönü). Metinler düz metne çevrilmiştir. Yazarlar, maddelerin geçmiş sayfalarında listelenir.

---

Aysima Berçin · Anadolu Üniversitesi, Büyük Veri Analistliği · Büyük Dil Modelleri dersi dönem projesi, 2026
