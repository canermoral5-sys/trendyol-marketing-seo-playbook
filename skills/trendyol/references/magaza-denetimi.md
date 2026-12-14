# Mağaza denetimi

Yeni bir Trendyol müşterisinin ilk günü ya da "satışlar düştü", "neden görünmüyoruz" sorusu. Amaç paranın nereden
kaçtığını bulmak ve "bu hafta 3 iş" çıkarmak. Panel salt okunur.

Kaynak etiketleri: [R] Trendyol resmi (Akademi, developers, Trendyol PDF'i), [M] mevzuat, [3] üçüncü taraf,
[G] bizim gözlemimiz. Tarihler ve bağlantılar `kaynaklar.md`'de.

## Neyi nereden okursun

| Bilgi | Panelde yeri | Not |
|---|---|---|
| Ciro, sipariş, görüntülenme (tarih aralığı) | Raporlar > Temel Metriklerim | [R] |
| Anlık satış ve ziyaret | Raporlar > Canlı Performansım | [R] |
| Ürün bazında satış, iade, iptal | Raporlar > Satış ve Operasyon Raporları; mobilde Ürün / Barkod Bazlı Satış Raporu | [R] |
| Trendyol'un mağazaya özel önerileri | Raporlar > Büyüme Önerileri | [R] Öneriyi oku, otomatik uygulama |
| Değerlendirmeler, olumsuz geri bildirim | Raporlar > Değerlendirmelerim (Excel indirilebilir) | [R] |
| Satıcı puanı | Panel ana sayfası ya da Raporlar > Değerlendirmelerim > Satıcı Puanı | [R] Salı akşamı hesaplanır, çarşamba görünür |
| Ticari seviye | Raporlar | [R] |
| Reklam | Reklam Yönetimi + Reklam Raporları | [R] Bitişten sonraki 7 günün sonucuna bak |
| Stok | Ürün Listesi | [G] Satış raporundaki stok sütunu eski olabilir |
| Tek ürünün başlık, açıklama, özellik formu | Ürün Listesi > Barkod ile ara > Detaya Git | [G] Altta "Arşivle ve Sil" var; düzenleme kuralları `ilan-seo.md` "Panelden güncelleme" |
| İçerik güncellemesinin sonucu (onay, ret sebebi) | Ürün Giriş ve Güncelleme Geçmişi > Ürün Güncelleme | [G] |
| Promosyonlar, Yıldızlı Ürün Etiketleri | Promosyon & Fiyat | [R] |

Panel menü adları değişebilir; bulamazsan kullanıcıya ekran görüntüsü sor, tahmin etme.

## Denetim sırası

### 1. Stok (gördüğümüz vakada en büyük kayıp buradaydı)

- Son 30 günün ciroya göre ilk 20 ürünü; her birinin bütün varyantlarının stoğu (Ürün Listesi'nden).
- Stoksuz ya da 5'in altındaki çok satanlar: son 30 gün cirosundaki payı yazılır.
- Stoğu biten ürün satışa kapanır; yeniden açılması için stok güncellemesi gerekir. [R]
- "En çok satan" sıralama filtresi son 3 günün satış adedine bakar ve saatlik güncellenir. [R] Birkaç gün
  stoksuz kalan çok satan bu filtredeki yerini kaybeder. [G, çıkarım]
- Mağaza reklamındaki ürünlerden 2'den fazlasının stoğu biterse reklam yayından kalkar. [R]
- Panelde gösterilen stok depodakinden fazla olmamalı; tedarik edememe iptali ürünü derhal kilitler, tedarik
  edememe oranı satıcı puanını düşürür, oran hedefi aşılırsa hesap askıya alınabilir. [R]
- Bir ürün iki ayrı ilanda (biri stoklu, biri stoksuz) satılıyorsa: yorum ve satış tek ilanda toplanmalı.

### 2. Reklam

- Kaç kampanya açık, kaç tane kısa ömürlü açılıp kapatılmış, aynı ürün kaç kampanyada.
- Son 7 ve 30 gün: harcama, reklam cirosu, reklam getirisi, tıklama, satış (kampanya başına).
- Sıfır satışla belirgin tıklama alan açık kampanya; getirisi 1'in altındaki kampanya.
- Stoksuz ürüne giden reklam.
- Bölge hedefi (mikro ihracat, Körfez, Romanya vb.): yurt dışı harcaması ülke kırılımında satış getiriyor mu.
  Mikro ihracatta birim ekonomi farklı (hizmet bedeli yok, fatura KDV %0); başa baş ayrı hesaplanır.
- Panelden açılan Meta reklamları: ayrı rapor; harcama ve satış.
- Ürün maliyeti yoksa reklamın kârlı olduğu söylenmez; başa baş hesabı `reklam-kampanya.md`.

### 3. Görünürlük

- Mağazanın ana 5-6 arama sorgusu (kategori + müşterinin kendi kelimeleri). Her birinde mağazanın ilk 72
  üründeki yeri ve aynı sorguda reklam yoğunluğu (`canli-orneklem.md`).
- Trendyol'un resmi sıralama girdileri: arama terimiyle ürün bilgisinin alakası (isim, açıklama, marka,
  özellikler), kategori filtresi kullanımı, ürünün geçmiş görüntülenme / tıklama / satın alma verisi, satın alma
  olasılığı, fiyat, stok durumu, satıcı puanı ve operasyon durumu. Ağırlıklar yayımlanmıyor. [R]
- Global barkodlu ürünler pazarlama aktivitelerinde ve sıralamada öncelikli. [R]
- Yıldızlı Ürün etiketi (1-3 yıldız) fiyata bağlı; sıralamayı etkiler. Trendyol'un önerdiği fiyat aralığına
  girilirse gelir; 7 günden yeni ürüne verilmez. [R] Fiyat kararı müşterinindir.

### 4. İlan kartı

`ilan-seo.md` ve `gorsel.md` ile. Hızlı tarama için ilk 20 üründe:

- Başlık uzunluğu ve kalıbı (kategori ilk sayfasıyla yan yana).
- Satıcının yazdığı açıklama var mı.
- Boş ya da yanlış özellik alanı (cinsiyet, form, malzeme, aroma, adet).
- Görsel sayısı ve sırası; renk başına doğru görsel.
- Mükerrer ilan (aynı başlık birden çok ilanda), renk başına ayrı ilan.
- Değerlendirme sayısı ve puanı; ürün puanı ortalaması 2'nin altına düşen ürün kapatılabilir. [R]
- Ortak ürün sayfası olan ürünler (başkasının açıklaması): orada kaldıraç fiyat ve teslimat.

### 5. Operasyon ve satıcı puanı

- **Satıcı puanı** 10 üzerinden, kendi kategorisinin satıcılarına göre hesaplanır. Bantlar: 9,0-10 "Üstün
  Başarılı", 8,5-9,0, 8,0-8,5, 7,0-8,0 "Riskli", 7,0 altı "Çok Riskli". Yüksek puan ürün sıralamasını olumlu
  etkiler. İlk puan için en az 5 teslim edilmiş sipariş ve ilk siparişten bu yana 15 gün gerekir. [R]
- Puanın bileşenleri: satıcı ve ürün değerlendirmeleri, soru cevap süresi, iadeye dönüş süresi, kargoya zamanında
  teslim, tedarik edememe, eksik/kusurlu/yanlış ürün iadesi, ihtilaflı iade. Düz iade oranı puanı etkilemez;
  yalnız eksik, kusurlu, yanlış ürün sebepli iadeler etkiler. [R] Metrikler arası ağırlık yayımlanmıyor.
- **Operasyon durumu** 2 saatte bir Yeşil / Sarı / Turuncu / Kırmızı. Turuncuda sıralama düşer; Kırmızıda ürünler
  satın alınabilir ama arama, favoriler ve koleksiyonlarda görünmez. Gecikmiş siparişi olup 72 saat kargo
  çıkışı yapmayan satıcı Kırmızıya düşer. [R] "Birden görünmez olduk" sorusunda ilk bakılacak yer.
- **Gecikme ve tedarik edememe:** termin + 5 gün geçen sipariş otomatik iptal edilir, gecikme ve tedarik edememe
  bedeli birlikte kesilir, müşteriye hediye çeki tanımlanır ve bedeli satıcıya yansır, ürün kilitlenir. Satıcının kendi iptali de tedarik edememe sayılır. [R]
  Ceza tutarları sık değişiyor; güncel tablo için satıcı sözleşmesine ve panel duyurularına bak (2026 tablosu
  yalnız üçüncü taraf kaynaklı). [3]
- **İhlal puanı:** 12 puanda 2 gün, 24'te 5 gün, 36'da 7 gün askı; 48'de süresiz askı ve 15 gün sonra fesih.
  İtiraz 7 gün içinde; puanlar 6 ayda silinir. Uygun faturayı göndermemek 2 puan. [R] Hangi ihlalin kaç puan
  olduğu tam tablosu resmi kaynakta yayımlanmıyor.
- Soru cevap: Trendyol "ilk 30 dakika içinde cevap veren satıcıların satışlarında artış gözlemlendi" diyor
  (gözlem, rakamsız). [R]

### Satıcının hakları (ceza ve askıya itirazda)

- Aracılık sözleşmesine yeni cezai şart eklenmesi ya da komisyon artışı bildirimden 30 gün sonra uygulanabilir. [M]
- Mart 2025'ten beri, belgeyle tespit edilebilen haller dışında, satıcıdan açıklama istenmeden ceza
  kesilemez. [M]
- Askı ya da kapatmadan önce gerekçe yazılır ve en az 3 iş günü açıklama süresi verilir (acil haller hariç). [M]
- Sıralama parametreleri ve öncelik sırası aracılık sözleşmesinde yazılı olmalı; nesnel ölçüt olmadan
  sıralamada geriye düşürme haksız uygulama. [M]
- İhlal puanına itiraz 7 gün içinde. [R]

### 6. Vitrin, rozet, promosyon

- Satıcı Mağazası (logo, kapak, banner): sezona uygun mu, çok satanı öne çıkarıyor mu. Banner'lar yalnız
  Trendyol içine yönlendirebilir; dışarı yönlendirme mağazanın askıya alınması ve sözleşme cezası demek. [R]
- Rozetler: Hızlı Teslimat etiketi (günlük kargoya teslim oranı %90 üstü ve ortalama 24 saatin altı), Bugün
  Kargoda (kesim saati 11-14 arası seçilir, etiketli sipariş aynı gün 23:59'a kadar kargoda), Hızlı Satıcı
  (ayda en az 150 sipariş, %90'ı 24 saatte, ürünlerin %90'ında Hızlı Teslimat). [R] Başarılı Satıcı rozetinin
  koşulları kaynaklarda üç farklı sürümde geçiyor; panelden doğrula.
- Katılınan ve panelin önerdiği promosyonlar; satıcının karşıladığı kargo bedava eşiği. 350 TL satıcının kargo
  baremi eşiğidir [R]; alıcıya yönelik kargo bedava eşiği ayrı bir şey ve resmi kaynağı bulunamadı.
- Ticari seviye: son 180 günün net cirosu veya net sipariş adedi. Seviye 2: 120 bin TL veya 800 sipariş;
  Seviye 3: 1,2 milyon TL veya 8 bin; Seviye 4: 12 milyon TL veya 80 bin; Seviye 5: 120 milyon TL veya 800 bin.
  30 gün sipariş gelmezse hesap inaktif olur ve seviye kaybedilir. Seviyeler ürün listeleme limitini belirler
  (50 bin, 75 bin, 150 bin, 350 bin, sınırsız). [R] Komisyon tablosunda bazı kategorilerde Seviye 4-5 için daha
  düşük oran satırı var [3]; diğer seviye avantajları yayımlanmıyor. Listeleme limitini geliştirici dokümanı
  14.09.2026'dan itibaren 500.000 diye veriyor; panelden doğrula.

## Çıktı biçimi

Tek sayfa, müşteriye gidebilecek dilde:

1. **Kısaca:** 5-7 madde, her birinde rakam ve kaynağı (panelin hangi ekranı, hangi tarih).
2. **Bu hafta 3 iş:** stok, reklam, vitrin gibi hemen yapılabilecekler. Her biri "müşteri onayıyla".
3. **Ayrıntı:** yukarıdaki 6 başlık, tablolarla.
4. **Müşteriden istenenler:** ürün maliyetleri (ilk 20), kargo anlaşması, stok tarihleri, panel erişimi.
5. **Ölçüm planı:** neyin hangi tarihte yeniden okunacağı (reklam haftalık, ilan değişikliği 2-4 hafta).

Ayrıntılı örnek: `vakalar.md`, V1.
