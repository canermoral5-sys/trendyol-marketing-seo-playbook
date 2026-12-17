# Canlı örneklem: bir aramanın ilk sayfasını ölçmek

Bir kategoride "ilk sayfadakiler ne yapıyor" sorusunun cevabı tahminle verilmez, ölçülür. Bu dosya ölçümün
yöntemini ve son ölçümün sonuçlarını tutar. Sonuçlar eskir: üç aydan eski tablo "eski" diye anılır.

## Yöntem

- Bir arama için `https://www.trendyol.com/sr?q=<sorgu>`, sıralama "Önerilen Sıralama", oturum açmadan.
- İlk 24 kart sayılır: hangisi reklam (sponsorlu), hangisi organik. Liste arasındaki "Sponsorlu" mağaza reklamı
  şeritleri ayrıca sayılır.
- Her kartın ürün sayfasından: başlık uzunluğu (marka dahil), görsel sayısı, doldurulmuş özellik alanı sayısı,
  değerlendirme sayısı, satıcı puanı, kartta ve sayfada görünen promosyonlar.
- Müşterinin kendi ilanları aynı ölçülerle yan yana konur.
- Sonuç kişiselleştirilmiş: Trendyol Tech'e göre sıralama kullanıcının beden tercihini, satın alma geçmişini,
  cihazı ve saati kullanıyor. [R] Tarih, saat ve "oturumsuz" notu her tabloya yazılır; tek oturumun sırası
  genellenmez, karar birden çok sorgunun ortak eğilimiyle verilir.
- Az ve yavaş: bir oturumda en çok ~10 arama, sayfa sayfa, insan hızında. trendyol.com'un robots.txt'si arama
  sonuçlarını (`?q=`), diğer satıcılar ve fiyat geçmişi sayfalarını tarayıcı botlarına kapatıyor (17.12.2026'da
  okundu): tarama botu, zamanlanmış toplu çekim ve bot engelini aşan araç kurulmaz. Trendyol'un kullanım
  koşullarına uy.
- Sayfadan okuma kodu (kullanıyorsan) `olcum-kodu-ozel.md` dosyasındadır; yalnız açık sayfada, elle açılan
  aramada çalışır. O dosya yoksa ölçüm elle yapılır.
- İlan görselinin adresindeki tarih (ör. `.../20261210/...` biçimindeki klasör) çoğu zaman ilanın yüklendiği günü
  gösteriyor; rakibin ilanının ne kadar yeni olduğunu anlamak için ipucu, kesin bilgi değil. [G, Aralık 2026]

## Üçüncü taraf araçlar: ne zaman güvenilir

| Araç türü | Örnekler (Aralık 2026) | Veri kaynağı | Karar |
|---|---|---|---|
| Resmi eklenti ve API | Trendyol Claude/ChatGPT eklentisi, satıcı API'si, açık kaynak salt okunur MCP'ler | Satıcının kendi hesabı | Tercih edilen yol; yalnız okuma yetkisi |
| Barındırılan API hizmetleri | API anahtarını kendi sunucusunda tutan MCP ve paneller | Satıcı API'si, anahtar üçüncü tarafta | Önerilmez: sözleşme m.4.2.3'e göre sorumluluk satıcıda |
| Rakip satış ve ciro tahmini | Chrome eklentileri ve web panelleri | Kazıma + tahmin; yöntem açıklanmıyor | Rakam "tahmin" diye bile aktarılmaz; yalnız yön |
| "Trendyol kelime hacmi" | Kelime araçları | Kaynaksız ya da yapay zekâ tahmini | Hacim değil; resmi hacim için mağaza reklamı kelime ekranı |
| Otomatik fiyatlama / repricer | Açık kaynak ve ücretli | Rakip fiyatı kazıma, bot engelini aşma | Kurulmaz; resmi yol panelin Otomatik Fiyatlandırma > Buybox Kuralları |
| Kesinti kontrolü | Hakediş/kesinti denetim araçları | Satıcı API'si ya da Excel | Fikir yararlı (çift kargo, desi sapması, yanlış komisyon); kontrol panel dökümüyle de yapılır |

Kaynak: piyasa taraması, 17.12.2026 ([3]). Belirli bir ürünü önermek için değil, türü tanımak için.

## Son ölçüm: 11.12.2026, oturumsuz

### Reklam yoğunluğu (ilk 24 kart)

| Sorgu | İlk 24'te reklam | İlk 12'de reklam | Dizilim (A reklam, o organik) | Organik değerlendirme medyanı | Reklam değerlendirme medyanı |
|---|---|---|---|---|---|
| kadın pijama takımı | 8 | 4 | ooAooAoAoAooAooAooAooAoo | 792 | 17 |
| büyük beden pijama takımı | 15 | 8 | AAAAAoAoAoAoAAoAoAoAoAoA | 47 | 4 |
| güneş gözlüğü kadın | 8 | 4 | ooAooAooAooAooAooAooAooA | 166 | 9 |
| çocuk balık yağı | 14 | 8 | AAAAAoAoAoAoAoAoAoAoAoAo | 1.782 | 351 |
| porselen yemek takımı | 8 | 4 | ooAoAooAooAooAooAoAooAoo | 150 | 45 |
| metal duvar rafı | 14 | 8 | AAAAAoAoAoAoAoAoAoAoAoAo | 18 | 144 |
| eğitici kutu oyunu | 14 | 8 | AAAAAoAoAoAoAoAoAoAoAoAo | ölçülmedi | ölçülmedi |

Mağaza reklamı şeritleri ("Mağazaya Git | Sponsorlu"): güneş gözlüğü kadın 40 ürün (tek marka, 3 şerit), büyük
beden pijama 39, porselen 5, duvar rafı 4, balık yağı 3.

### İlan özellikleri (ilk 24, reklam ve organik birlikte)

| Sorgu | Başlık medyanı | Aralık | Görsel medyanı | Aralık | Özellik medyanı | <10 değerlendirme | Satıcı puanı medyanı |
|---|---|---|---|---|---|---|---|
| kadın pijama takımı | ~72 | 33-101 | 4 | 2-8 | ~25 | 8/24 | 8,6 |
| büyük beden pijama takımı | 73 | 37-103 | 3 | 1-8 | 25 | 12/24 | 9,1 |
| güneş gözlüğü kadın | 69 | 36-108 | 6 | 1-9 | 12 | 6/24 | 9,2 |
| çocuk balık yağı | 78 | 28-110 | 6 | 1-9 | 6 | 1/24 | 9,5 |
| porselen yemek takımı | 61 | 52-97 | 4 | 1-9 | 9 | 4/24 | 8,5 |
| metal duvar rafı | 97 | 27-197 | 6 | 1-9 | 7 | 6/24 | 9,2 |
| eğitici kutu oyunu | 80 | 26-109 | 5 | 1-8 | 4 | 3/24 | 9,3 |

Başlık örnekleri (üst sıralardan, kalıbı göstermek için):

- "Pamuklu Soft Touch Raporlu İnterlok Yeşil Nakış Detaylı Kadın Pijama Takımı"
- "Kadın UV400 Kare Bal Nude Degrade Cam Güneş Gözlüğü 23043"
- "Kids Balık Yağı 150 mL - Çocuklar için 1300mg Balık Yağı, Omega-3, EPA, DHA - Portakal Aromalı"
- "Açelya 24 Parça 6 Kişilik Yemek Seti" (marka adı güçlü olduğunda kısa başlık da üstte)
- "Harf Eşleştirme Alfabe Ilk Okuma Heceleme Kreş Ana 1.sınıf Eğitici Kutu Zeka Oyunu"

Kartta görülen rozet ve etiketler: Kargo Bedava, Bugün Kargoda, Kupon, Flaş, Süper Kampanya, Çok Al Az Öde,
"En Çok Satan / Ziyaret Edilen / Favorilenen / Değerlendirilen N. Ürün", Yeni, Resmi satıcı rozeti. Sosyal kanıt
satırı: "3 günde 405 kişi ekledi!", "Son 3 günde 500+ ürün satıldı!".
