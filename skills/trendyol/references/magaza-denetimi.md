# Mağaza denetimi

Yeni bir Trendyol müşterisinin ilk günü ya da "satışlar düştü", "neden görünmüyoruz" sorusu. Amaç paranın nereden
kaçtığını bulmak ve "bu hafta 3 iş" çıkarmak. Panel salt okunur.

Kaynak etiketleri: [R] Trendyol resmi (Akademi, developers, Trendyol PDF'i), [M] mevzuat, [3] üçüncü taraf,
[G] bizim gözlemimiz. Tarihler ve bağlantılar `kaynaklar.md`'de.

## Veriye erişim yolu

1. **Trendyol'un resmi Claude eklentisi (Trendyol Seller Center).** Akademi'nin "Claude Eklentisi Kurulumu"
   sayfası (17.12.2026'da okundu): eklenti "çok yakında" Claude'un resmi eklenti pazarında; yayın öncesi test
   sürümü (zip) Satıcı Paneli Canlı Destek ya da developers.trendyol.com destek talebiyle isteniyor. Claude
   masaüstü uygulamasına kurulur, Satıcı Paneli'nde yetki verilir. Yetkiler: Raporlara Erişim (satış, stok,
   performans; okuma), Sipariş Bilgilerine Erişim (okuma), Ürün Bilgilerine Erişim (fiyat, stok; okuma), **Ürün
   Bilgilerini Güncelleme (fiyat ve stok; yazma)**. Trendyol, sohbet içeriğine erişimi olmadığını yazıyor. [R]
   Bağlanırken yalnız okuma yetkileri seçilir; yazma yetkisi ancak kullanıcı açıkça isterse verilir ve verilse de
   "Panel salt okunur" kuralı geçerlidir (her fiyat/stok değişikliği tek tek onayla). Aynı sayfada ChatGPT
   eklentisi de var. Eklentide reklam, kampanya ve ilan içeriği yetkisi yok; onlar panelden okunur. [R]
   Aracılık sözleşmesinin "Entegrasyon Araçları" maddesi (m.4.2.3, Akademi "Kullanım Koşulları"): MCP, API ve
   yapay zekâ aracıyla yapılan her işlemden yalnız satıcı sorumlu; satıcı verisinin üçüncü taraf yapay zekâ
   hizmetine aktarılmasına onay vermiş sayılır, veri sorumlusu satıcıdır. [R] Bu yüzden müşterinin hesabını
   bağlamadan önce müşterinin yazılı onayı alınır; API anahtarı barındırılan üçüncü taraf hizmetlere verilmez.
2. **Satıcı paneli, kullanıcının açık oturumunda tarayıcıdan.** Eklenti yoksa ya da rapor eklentide yoksa
   (reklam paneli, içerik formu). Şifre girilmez.
3. **Herkese açık sayfalar:** mağaza sayfası, ürün sayfaları, arama sonuçları (`canli-orneklem.md`).

Panelde ayrıca Trendyol'un kendi yapay zekâ asistanı **"Ortak"** var (sohbet + otomasyonlar; aşağıda). Ortak'ın
kurduğu otomasyonlar mağazada değişiklik yapar; denetimde hangilerinin açık olduğuna bakılır (Ortak > üç çizgi >
Otomasyonlar > Devam edenler). [R]

## Neyi nereden okursun

| Bilgi | Panelde yeri | Not |
|---|---|---|
| Ciro, sipariş, görüntülenme (tarih aralığı) | Raporlar > Genel Performansım / Temel Metriklerim | [R] |
| Anlık satış ve ziyaret; bugünün ürün sıralaması | Raporlar > Canlı Performansım > Ürün Performansım | [R] Yalnız bugün, 30 saniyede bir güncellenir; net ciro, adet, sepete ekleme, görüntülenme sekmeleri; ülke filtresi |
| Ürün hunisi: görüntülenme → sepete ekleme → sipariş, favori | Raporlar > Favori & Görüntülenme | [R] "Satış Hunisi" + ürün bazında tablo, Excel; ilgi görüp satmayan ürünü bulmanın yeri |
| Ürün bazında satış, iade, iptal | Raporlar > Satış & Operasyon > Ürün Bazlı; mobilde Ürün / Barkod Bazlı Satış Raporu | [R] |
| Satışa kapanma riski taşıyan ürünler | Raporlar > Satış & Operasyon > Ürün Kalite Performansı | [R] Haftalık; aşağıda "Ürün kalite performansı" |
| Kategoride en çok satan / favorilenen / görüntülenen 50 ürün ve satıcı sıralaması | Raporlar > Trendyol'un En'leri | [R] Haftalık/aylık, kategori, cinsiyet, ülke; buybox kazanan fiyatı; "Güncel Satıcı Sıralamanız" son 7 gün net ciroya göre |
| Trendyol'un mağazaya özel önerileri | Raporlar > Büyüme Önerileri | [R] Öneriyi oku, otomatik uygulama |
| Değerlendirmeler, olumsuz geri bildirim | Raporlar > Değerlendirmeler (Excel indirilebilir) | [R] |
| Satıcı puanı | Rapor > Değerlendirmeler > Satıcı Puanı | [R] Salı akşamı hesaplanır, çarşamba görünür; "Detay İndir" puanı düşüren siparişleri verir |
| Ticari seviye, komisyon ve vade | Ticari Şartlar > Komisyon & Vade Tablosu | [R] Komisyon oranlarına KDV dahil |
| Rozetler | Gelişim Merkezi > Satıcı Rozetleri | [R] |
| Reklam | Reklam Yönetimi + Reklam Raporları | [R] Bitişten sonraki 7 günün sonucuna bak; `reklam-kampanya.md` |
| Stok | Ürün Listesi | [G] Satış raporundaki stok sütunu eski olabilir |
| Tek ürünün başlık, açıklama, özellik formu | Ürün Listesi > Barkod ile ara > Detaya Git | [G] Altta "Arşivle ve Sil" var; düzenleme kuralları `ilan-seo.md` "Panelden güncelleme" |
| İçerik güncellemesinin sonucu (onay, ret sebebi) | Ürün Giriş ve Güncelleme Geçmişi > Ürün Güncelleme | [G] Ret sebeplerinin anlamı Akademi "Ürün Ret Detayları" |
| Satışa kapatılan ürünler | Pasif Ürünler > Satışa kapatılanlar > Detay | [R] Açılış yalnız Trendyol Asistan üzerinden |
| Promosyonlar, Avantajlı Ürün Etiketleri, Flaş, kupon | Promosyon & Fiyat | [R] |
| Hediye paketi tanımı | Ürün Detay > Satış Bilgileri > Hediye Paketi | [R] Talepler Sipariş Soruları'nda |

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
- **Mağaza kapatma (Akademi, "Satıcı Mağazası Operasyonel Performans Değerlendirmeleri"):** tedarik edememe,
  kusurlu/yanlış/eksik iade ve kargoya zamanında teslim oranı aylık izleniyor; sürekli düşük performansta mağaza
  kademeli 3, 7 ya da 30 gün satışa kapatılabiliyor ve **bütün ürünlerin stok ve fiyatı sıfırlanıyor** (süre
  sonunda yeniden girilir). Trendyol'un önerisi: güvenli stok eşiği, kalite kontrolden sonra stok girişi,
  entegratör kullanılıyorsa stok aktarımının kontrolü. [R]
- Bir ürün iki ayrı ilanda (biri stoklu, biri stoksuz) satılıyorsa: yorum ve satış tek ilanda toplanmalı. Aynı
  ürünü farklı barkodlarla açmak "Çoklanan Ürün Satışı" sebebiyle satışa kapatılır. [R]

### 2. Reklam

- Kaç kampanya açık, kaç tane kısa ömürlü açılıp kapatılmış, aynı ürün kaç kampanyada.
- Son 7 ve 30 gün: harcama, reklam cirosu, reklam getirisi, tıklama, satış (kampanya başına).
- Sıfır satışla belirgin tıklama alan açık kampanya; getirisi 1'in altındaki kampanya.
- Stoksuz ürüne giden reklam.
- Bölge hedefi (mikro ihracat, Körfez, Romanya vb.): yurt dışı harcaması ülke kırılımında satış getiriyor mu.
  Mikro ihracatta birim ekonomi farklı (hizmet bedeli yok, fatura KDV %0); başa baş ayrı hesaplanır.
- Panelden açılan Meta reklamları: ayrı rapor; harcama ve satış.
- Bakiye: "Yetersiz Bakiye" durumunda duran kampanya var mı (bakiye yüklense de kendiliğinden açılmaz, elle
  "Devam Et" gerekir). Otomatik Reklam Bakiyesi (Ortak otomasyonu) açık mı, limiti ne. [R, G]
- Operasyon durumu turuncu ya da kırmızıysa reklam harcaması o ürünlerde durur (aşağıda 5). [R]
- Ürün maliyeti yoksa reklamın kârlı olduğu söylenmez; başa baş hesabı `reklam-kampanya.md`.

### 3. Görünürlük ve huni

- **Huni teşhisi** (Favori & Görüntülenme raporu, ilk 20 ürün, son 14 ve 30 gün): satış = görüntülenme × satışa
  dönüş. Görüntülenme düşükse sorun bulunabilirlik (arama, özellik, reklam, puan, operasyon durumu).
  Görüntülenme var, sepete ekleme ve favori yoksa kart ve sayfa (kapak, fiyat, görsel sayısı, yorum).
  Sepete ekleme var, sipariş yoksa fiyat, kargo bedava eşiği, teslim süresi, beden stoğu. Trendyol'un Akademi
  önerisi de aynı: ilgi görüp satmayan üründe fiyat, açıklama, görsel, yorum, stok ve kupona bak; sepette ve
  favoride bekleyenler için Hedef Kitle kuponu. [R] Bazı eğitmenler panelde dönüşümü kategori ortalamasıyla
  14 günlük dönemde karşılaştırmayı öneriyor [3, beyan]; panelde bu kıyas varsa kullan.
- Mağazanın ana 5-6 arama sorgusu (kategori + müşterinin kendi kelimeleri). Her birinde mağazanın ilk 72
  üründeki yeri ve aynı sorguda reklam yoğunluğu (`canli-orneklem.md`).
- Trendyol'un resmi sıralama girdileri: arama terimiyle ürün bilgisinin alakası (isim, açıklama, marka,
  özellikler), kategori filtresi kullanımı, ürünün geçmiş görüntülenme / tıklama / satın alma verisi, satın alma
  olasılığı, fiyat, stok durumu, satıcı puanı ve operasyon durumu. Ağırlıklar yayımlanmıyor. [R]
- Global barkodlu ürünler pazarlama aktivitelerinde ve sıralamada öncelikli. [R]
- Trendyol Tech (Temmuz ve Aralık 2026): sıralama kişiselleştirilmiş; sinyaller arasında kullanıcının beden
  tercihi ve satın alma geçmişi, sorgu niyeti, cihaz, saat, ürünün kısa dönem tıklama oranları ve kullanıcının
  bedenine göre stok var; arama klasik + vektör (hibrit). [R] Sonuç: tek oturumda görülen sıra genellenmez;
  görünürlük ölçümü birden çok sorguda ve oturumsuz yapılır, tarih yazılır.
- Avantajlı Ürün Etiketleri (Avantajlı, Çok Avantajlı, Süper Avantajlı) fiyata bağlı, haftalık güncellenir;
  Trendyol "görüntülenmeyi ve satışa dönüşü artırabilir" diyor. Önerilen fiyat aralığına girilirse gelir. [R]
  Eski kaynaklarda "Yıldızlı Ürün" adıyla geçiyor. Fiyat kararı müşterinindir; etiket için indirim, başa baş
  hesabıyla birlikte önerilir.

### 4. İlan kartı

`ilan-seo.md` ve `gorsel.md` ile. Hızlı tarama için ilk 20 üründe:

- Başlık uzunluğu ve kalıbı (kategori ilk sayfasıyla yan yana).
- Satıcının yazdığı açıklama var mı.
- Boş ya da yanlış özellik alanı (cinsiyet, form, malzeme, aroma, adet).
- Görsel sayısı ve sırası; renk başına doğru görsel.
- Mükerrer ilan (aynı başlık birden çok ilanda), renk başına ayrı ilan.
- Değerlendirme sayısı ve puanı; ürün puanı ortalaması 2'nin altına düşen ürün kapatılabilir. [R]
- Ortak ürün sayfası olan ürünler (başkasının açıklaması): orada kaldıraç fiyat ve teslimat. Ortak üründe içerik
  güncelleme yetkisi satıcı performansına göre veriliyor ("Güncelleme Yetki Kısıtlaması"). [R]

**Ürün kalite performansı** (Raporlar > Satış & Operasyon > Ürün Kalite Performansı): ürünler haftalık
değerlendiriliyor; tedarik edememe, kusurlu/yanlış/eksik iade, teslim alınmış ürün şikâyeti, yorumlarda
kusurlu/eksik/yanlış gönderim tespiti ve düşük ürün puanı ürünü geçici olarak satışa kapatıyor: ilk sefer 7 gün,
ikinci 14 gün, üçüncü ve sonrası her seferinde 30 gün. [R] Denetimde bu rapordaki ürünler çok satanlarla
karşılaştırılır: kapanmak üzere olan bir çok satan, ilan düzeltmesinden önce gelir.

### 5. Operasyon ve satıcı puanı

- **Satıcı puanı** 10 üzerinden, kendi kategorisinin satıcılarına göre hesaplanır. Bantlar: 9,0-10 Koyu Yeşil
  "Üstün Başarılı", 8,5-9,0 Yeşil "Başarılı", 8,0-8,5 Açık Yeşil "Daha İyi Olabilir", 7,0-8,0 Turuncu "Riskli",
  7,0 altı Kırmızı "Çok Riskli". Yüksek puan ürün sıralamasını ve buybox sıralamasını olumlu etkiler. İlk puan için
  en az 5 teslim edilmiş sipariş ve ilk siparişten bu yana 15 gün gerekir (siparişlerin dahil olduğu aralık 7-97
  gün). [R]
- **Puanın 11 metriği** (Akademi, 17.12.2026'da okundu; her hesapta son 7 günün siparişleri dışarıda) [R]:

  | Metrik | Dönem ve ağırlık |
  |---|---|
  | Tedarik edememe oranı | son 1 ay %70 + son 3 ay %30 |
  | Eksik / kusurlu / yanlış ürün iade oranı | son 1 ay %70 + son 3 ay %30 |
  | Kargoya zamanında teslim oranı | son 1 ay %70 + son 3 ay %30 |
  | Kargoya teslim süresi (gün) | son 1 ay %70 + son 3 ay %30 |
  | İhtilaflı iade oranı (müşterinin haklı bulunduğu ihtilaflı iade / bütün ihtilaflı iade) | son 1 ay %70 + son 3 ay %30 |
  | İadeye dönüş süresi (saat) | son 1 ay %70 + son 3 ay %30 |
  | İhlal puanı | hesap günündeki güncel puan |
  | Satıcı değerlendirmeleri | son 3 ay |
  | Ürün değerlendirmeleri | son 3 ay |
  | Soru cevaplama süresi | son 3 ay |
  | Müşteri şikâyet oranı | son 3 ay |

  Düz iade puanı etkilemez; yalnız eksik, kusurlu, yanlış sebepli iade etkiler. İhtilaflı iadede haklı çıkılan
  iade yoksa oran %100 sayılır; cezasız onaylanan sipariş bu metriğe girmez. Termin geçtikten sonra iptal edilen
  sipariş kargoya zamanında teslim oranını düşürür. Metrikler arası ağırlık yayımlanmıyor. [R]
- **Soru cevaplama süresi:** 08:00-20:00 arası gelen sorular sayılır (mesai dışı soruda sayaç 08:00'de başlar,
  resmi tatiller hariç); 9 saate kadar her erken cevap daha iyi puan, 9 saati aşan cevap en düşük skor. [R]
- **Operasyon durumu** 2 saatte bir Yeşil / Sarı / Turuncu / Kırmızı. Turuncuda sıralama düşer ve **buybox'lı
  ürünler buybox'tan düşer**; Kırmızıda ürünler satın alınabilir ama arama, favoriler ve koleksiyonlarda görünmez,
  buybox sıralamasına girmez. Bu ürünlerde reklam harcaması yapılmaz; kırmızıda mağaza reklamı durdurulur.
  Gecikmiş siparişi olup 72 saat kargo çıkışı yapmayan satıcı Kırmızıya düşer. [R] "Birden görünmez olduk"
  sorusunda ilk bakılacak yer.
- **Gecikme ve tedarik edememe:** termin + 5 gün geçen sipariş otomatik iptal edilir, gecikme ve tedarik edememe
  bedeli birlikte kesilir, müşteriye hediye çeki tanımlanır ve bedeli satıcıya yansır, ürün kilitlenir. Satıcının kendi iptali de tedarik edememe sayılır. [R]
  Ceza tutarları sık değişiyor; güncel tablo için satıcı sözleşmesine ve panel duyurularına bak (2026 tablosu
  yalnız üçüncü taraf kaynaklı). [3]
- **İhlal puanı:** 12 puanda 2 gün, 24'te 5 gün, 36'da 7 gün askı; 48'de süresiz askı ve 15 gün sonra fesih.
  İtiraz 7 gün içinde (bir üçüncü taraf 3 iş günü diyor; itirazı ilk 3 iş gününde yap); puanlar 6 ayda silinir.
  Uygun faturayı göndermemek 2 puan. [R] Hangi ihlalin kaç puan olduğu tam tablosu resmi kaynakta yayımlanmıyor.
- Ceza tutarları: `reklam-kampanya.md` bölüm 3 ([3], tek kaynak).
- Soru cevap: Trendyol "ilk 30 dakika içinde cevap veren satıcıların satışlarında artış gözlemlendi" diyor
  (gözlem, rakamsız). [R] Trendyol'un CEO'su (Ekim 2026) platformdaki soruların yaklaşık dörtte birinin yapay
  zekâyla yanıtlandığını söylüyor [3, beyan]; açıklama ve özellik alanındaki hata yanlış otomatik cevaba dönüşür.

### Hakediş ve kesinti kontrolü

Ajans ve araç satıcılarının en çok bulduğu kayıplar ([3], araç blogları ve tek markalı vaka, rakamlar
genellenmez): aynı siparişe iki kez kargo kesintisi, iade edilmemiş siparişe iade kargosu, gerçek desinin
belirgin üstünde desi faturası, sipariş anındaki orandan yüksek komisyon. Denetimde son ayın hakediş ve
kesinti dökümü (Finans > Fatura Listeleme, hesap ekstresi) ilk 20 ürünün siparişleriyle örneklenir; fark varsa
itiraz Satıcı Destek talebiyle, belgeyle. Satıcı şikâyetlerinde izinsiz kategori ya da model kodu değişikliği ve
buna bağlı komisyon artışı da geçiyor [3, beyan]: denetimde ana ürünlerin kategorisi ve komisyon oranı
Ticari Şartlar'la karşılaştırılır.

### Satıcının hakları (ceza ve askıya itirazda)

- Aracılık sözleşmesine yeni cezai şart eklenmesi ya da komisyon artışı bildirimden 30 gün sonra uygulanabilir. [M]
- Mart 2025'ten beri, belgeyle tespit edilebilen haller dışında, satıcıdan açıklama istenmeden ceza
  kesilemez. [M]
- Askı ya da kapatmadan önce gerekçe yazılır ve en az 3 iş günü açıklama süresi verilir (acil haller hariç). [M]
- Sıralama parametreleri ve öncelik sırası aracılık sözleşmesinde yazılı olmalı; nesnel ölçüt olmadan
  sıralamada geriye düşürme haksız uygulama. [M]
- 2027 idari para cezaları (RG 16.12.2026, sayı 33462, yürürlük 01.01.2027, %27,83 artış): satıcının faaliyetini
  zorlaştıran uygulama 36.584-365.857 TL; nesnel ölçüt olmadan sıralamada geriletme ya da askı 1.097.573 TL;
  kampanyaya zorlamada yıllık üst sınır 1,83 milyar TL. [M, tutarlar haber aktarımı] Bu tutarlar pazaryerine
  kesilir; satıcı şikâyetini Ticaret Bakanlığı'na yapar.
- İhlal puanına itiraz 7 gün içinde. [R]
- Taslak (Ağustos 2026, yayımlanmadı): orta ve büyük pazaryerlerinin, satıcı isterse ürün bilgisi, görsel, yorum ve
  puanını başka pazaryerine ücretsiz aktarması. [3] Yürürlüğe girmeden müşteriye hak gibi söylenmez.

### 6. Vitrin, rozet, promosyon

- Satıcı Mağazası (logo, kapak, banner): sezona uygun mu, çok satanı öne çıkarıyor mu. Banner'lar yalnız
  Trendyol içine yönlendirebilir; dışarı yönlendirme mağazanın askıya alınması ve sözleşme cezası demek. [R]
- Rozetler (Akademi "Rozetler", 17.12.2026; her ayın ilk haftası güncellenir) [R]:
  - **Hızlı Teslimat etiketi** (günlük kargoya teslim oranı %90 üstü ve ortalama 24 saatin altı) ve **Bugün
    Kargoda** (kesim saati 11-14 arası seçilir, etiketli sipariş aynı gün 23:59'a kadar kargoda). Ortak'ın "Bugün
    Kargoda" otomasyonu uygun ürünlere etiketi kendisi ekler.
  - **Hızlı Satıcı:** son 1 ayda en az 150 net sipariş, siparişlerin en az %90'ı 24 saatte kargoda, barkodların en
    az %90'ında Hızlı Teslimat etiketi, Termin Gösterim ve Tahmini Teslimat Gösterim izni verilmiş.
  - **Başarılı Satıcı** (her ay hepsi): ilk ürün en az 6 aydır canlıda; satıcı mağazası tasarlanmış; son 6 ay
    ihlal puanı 12'den az; son 6 ay ürün ve satıcı değerlendirme ortalaması 4,5 ve üzeri; son 1 ay satıcı puanı
    ortalaması 8,75 ve üzeri; son 6 ayda en az 1.000 net sipariş; son 1 ayda en az 1 net sipariş; Gelişim Merkezi
    seviyesi gümüş ve üzeri; kusurlu/eksik/görselden farklı şikâyeti ve sahtecilik şüphesi yok.
  - **Mavi Tik:** yüksek bilinirliğe sahip markanın resmi satıcısı ya da STK; marka adıyla açılmış mağaza, son 1 ay
    satıcı puanı hiç 7,50'nin altına düşmemiş, ihlal puanı 12'nin altında; başvuru Asistan'dan.
  - **Yetkili Satıcı:** Ürün > Belge ve Tescil İşlemleri'nden marka sahibinden alınmış belgeyle; onaylanınca o
    marka ve kategoride orijinallik kontrolünden muaf.
- Katılınan ve panelin önerdiği promosyonlar; satıcının karşıladığı kargo bedava eşiği. 350 TL satıcının kargo
  baremi eşiğidir ve Akademi "kargo baremi standart olup 350 TL" diyor [R]; alıcıya yönelik kargo bedava eşiği
  ayrı bir şey ve resmi kaynağı bulunamadı.
- Ortak otomasyonları (Akademi "Yapay Zeka Asistanı"): Mikro İhracat (uygun ürünleri her gün yurt dışına açar),
  Tek Tıkla Mağaza Tasarımı, Görselli Yorum (görselli yorumları seçip öne çıkarır), Bugün Kargoda, İşleme Al
  (yeni siparişleri otomatik işleme alır), Otomatik Reklam Bakiyesi Al. [R] Açık olanlar brief'e yazılır;
  Mikro İhracat otomasyonu açıksa yurt dışı satışı ve başa başı ayrıca okunur.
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
4. **Müşteriden istenenler:** ürün maliyetleri (ilk 20), kargo anlaşması, stok tarihleri, panel erişimi (eklenti
   kullanılacaksa yalnız okuma yetkileriyle).
5. **Ölçüm planı:** neyin hangi tarihte yeniden okunacağı (reklam haftalık, ilan değişikliği 2-4 hafta).

Ayrıntılı örnek: `vakalar.md`, V1.
