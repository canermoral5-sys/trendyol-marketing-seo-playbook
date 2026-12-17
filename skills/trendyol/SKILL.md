---
name: trendyol
description: "Trendyol seller growth for client stores: first-day store audit (stock, ads, funnel, search visibility, listing quality, seller score, product quality closures, fee checks), listing SEO (title, description, attributes, variants, keyword research from Trendyol's own data), product image sets within Trendyol's catalog rules (clean cover, one variant only, feature panels, size chart, package), Trendyol ads (product ads, store ads, influencer, break-even ROAS from VAT-inclusive commission, service fee, cargo tiers and tax, weekly read), coupons and the promotion calendar, plus reading store data through Trendyol's official Claude plugin or the seller panel. Use whenever the user works on a Trendyol store or mentions 'Trendyol mağazası,' 'Trendyol SEO,' 'Trendyol başlık,' 'ürün başlığı,' 'ürün açıklaması,' 'özellik alanları,' 'Trendyol görseli,' 'ürün görseli,' 'Trendyol reklamı,' 'ürün reklamı,' 'mağaza reklamı,' 'reklam getirisi,' 'Trendyol kampanya,' 'kupon,' 'Yorum Yap Kazan,' 'Flaş Ürün,' 'Efsane Günler,' 'satıcı puanı,' 'ticari seviye,' 'komisyon,' 'buybox,' 'Trendyol eklentisi,' 'Ortak asistan,' 'Trendyol'da görünmüyoruz,' 'Trendyol satışları düştü,' or 'mağaza denetimi.' For Meta ads that send traffic to Trendyol use the Meta ads skills for the Meta side; for ad copy at scale use ad-creative."
metadata:
  version: 1.2.0
---

# Trendyol

Trendyol'da satış yapan mağazalar için ajans ve marka ekiplerinin çalışma düzeni. Beş iş yapar:

1. **Mağaza denetimi:** yeni müşterinin ilk günü. Paranın nereden kaçtığını bulur, "bu hafta 3 iş" çıkarır.
2. **İlan SEO'su:** başlık, açıklama, özellik alanları, varyant düzeni, kelime araştırması.
3. **Görsel seti:** Trendyol katalog kurallarına uyan 3-8 görsellik set ve sırası.
4. **Reklam:** ürün, mağaza ve influencer reklamı, başa baş getiri, haftalık okuma.
5. **Kampanya takvimi:** promosyon araçları, kuponlar ve yılın büyük günleri.

Bilgi `references/` içinde. Bu dosya sırayı ve kuralları tutar.

| Dosya | Ne zaman |
|---|---|
| `references/magaza-denetimi.md` | Yeni müşteri, "satışlar düştü", "neden görünmüyoruz"; veriye erişim yolu, satıcı puanı, kapatmalar, rozetler, kesinti kontrolü |
| `references/ilan-seo.md` | Başlık, açıklama, özellik, varyant, kelime, soru-cevap, yorum, buybox, panelden güncelleme |
| `references/gorsel.md` | Görsel kuralları ve ret sebepleri, set sırası, kategori setleri, video, üretim yolu |
| `references/reklam-kampanya.md` | Reklam türleri ve sınırları, bakiye, başa baş hesap, ücretler ve kargo baremi, haftalık okuma, promosyon ve kupon, takvim |
| `references/canli-orneklem.md` | Bir aramanın ilk sayfasını ölçme yöntemi, son ölçüm, üçüncü taraf araçların güvenilirliği |
| `references/vakalar.md` | Anonim mağaza vakaları, dış vakalar, piyasa nabzı |
| `references/trendyol-brief-sablonu.md` | Müşteri başına tek brief dosyası |
| `references/kaynaklar.md` | Her kuralın kaynağı, tarihi, son doğrulama günü, açık sorular; Akademi'yi okuma yöntemi |

## Değişmeyen kurallar

0. **Yerel kurallar önce.** `references/yerel-ozel.md` varsa ilk onu oku: ajansın klasör düzeni, onay veren
   kişi, müşteriye giden metnin kuralları, kendi vakaları orada. Bu dosyayla çelişirse yerel dosya kazanır.
1. **Panel salt okunur.** Fiyat, stok, kampanya, reklam, başlık, görsel değişikliği ancak kullanıcı tek tek
   onayladıktan sonra yapılır; müşteri onayı gerekiyorsa kullanıcı iletir. Satıcı paneline şifre girilmez:
   kullanıcının açık oturumu varsa okunur, yoksa erişim müşteriden istenir. Trendyol'un resmi Claude eklentisi
   bağlanırsa yalnız okuma yetkileri seçilir; fiyat/stok yazma yetkisi verilmiş olsa da bu kural geçerlidir.
   Ortak asistanının otomasyonları da değişiklik sayılır: açmak ya da kapatmak onayla.
2. **Önce brief.** Müşteri klasöründe `trendyol-brief.md` varsa oradan başla; yoksa ilk denetimde kur
   (`trendyol-brief-sablonu.md`). Hedefler müşterinin maliyetinden çıkar, kategori ortalamasından değil.
3. **Yalnız ölçülen ve kaynaklı.** Trendyol kuralları, komisyonlar, hizmet bedeli ve reklam ayarları sık değişir.
   `kaynaklar.md`'de "son doğrulama" tarihi 90 günden eskiyse kuralı müşteriye söylemeden önce resmi kaynaktan
   (Trendyol Akademi, satıcı paneli duyuruları, developers.trendyol.com) yeniden doğrula ve dosyayı güncelle.
   Akademi'nin iki sayfası çelişiyorsa ikisini de yaz, güvenli olanı uygula. Üçüncü taraf iddiası "Trendyol böyle
   diyor" diye aktarılmaz; araçların satış ve kelime hacmi tahminleri veri diye aktarılmaz.
4. **Ürünle birebir.** Başlık, özellik ve görselde ürünün olmayan bir özelliği yazılmaz, gösterilmez (malzeme,
   form, aroma, adet, beden, pakette olmayan aksesuar). Yanlış özellik iade, ilan reddi ve ürün kalite
   kapatması sebebidir.
5. **Yorum satın alınmaz.** Satıcı kendi ürününe yorum yazmaz; olumlu yorum karşılığı hediye, indirim, iade vaadi
   yok. Yorum teşvikinin tek yolu panelin **Yorum Yap Kazan** kuponu (olumlu şartı yok, onaylanan yoruma kupon).
   Paket kartında yalnız teşekkür ve yorum hatırlatması; kupon, indirim, site ya da sosyal medya adresi yok
   (Trendyol müşteriye tanıtım broşürü göndermeyi sözleşmeye aykırılık sayabiliyor).
6. **Önce stok, sonra reklam.** Stoğu bitmiş ya da bitmek üzere olan ürüne reklam açılmaz, açıksa kapatılması
   önerilir. Satış raporundaki stok sütununa güvenme, Ürün Listesi'nden oku. Stoksuz ürüne reklamla gelen sipariş
   tedarik edememe cezası, puan kaybı ve ürün kapatma demektir.
7. **Ortak ürün sayfası.** Başka satıcıların da sattığı ürünlerde (dünya markaları, aynı barkod) başlık ve
   açıklama çoğunlukla değiştirilemez; içerik güncelleme yetkisi satıcı performansına bağlı. Orada kaldıraç fiyat,
   teslimat hızı, kampanya derinliği ve satıcı puanıdır (buybox ölçütleri).
8. **Gizlilik.** Müşteri adları, mağaza kimlikleri ve ciroları bu skill'in paylaşılan dosyalarına yazılmaz;
   yalnız adı `-ozel.md` ile biten dosyalara ve müşteri klasörüne. Müşterinin hesabı bir yapay zekâ aracına
   bağlanacaksa müşterinin yazılı onayı alınır (sözleşme m.4.2.3: sorumluluk satıcıda).

## 0. Veriye erişim

Sıra (ayrıntı `magaza-denetimi.md` "Veriye erişim yolu"):

1. **Trendyol'un resmi Claude eklentisi** ("Trendyol Seller Center"). Aralık 2026'da test sürümü (zip, Satıcı
   Paneli Canlı Destek'ten istenir), "çok yakında" Claude'un resmi eklenti pazarında. Satış, stok ve performans
   raporlarını, siparişleri, ürün fiyat ve stoğunu okur; reklam, kampanya ve ilan içeriği yok.
2. **Satıcı paneli**, kullanıcının açık oturumunda tarayıcıdan: reklam, içerik formu, raporların geri kalanı.
3. **Herkese açık sayfalar:** mağaza, ürün, arama (elle, az; `canli-orneklem.md`).

Trendyol Akademi sayfaları tarayıcıda 5-7 saniye bekleyince oturumsuz okunur (`kaynaklar.md`).

## 1. Mağaza denetimi

Yeni müşteride ilk iş. Ayrıntılı kontrol listesi `magaza-denetimi.md`. Sıra para kaybının büyüklüğüne göre:

1. **Stok:** ilk 20 ürün (ciro sırası) ve stokları, beden kırılımıyla. Stoksuz çok satan = en büyük kayıp.
2. **Reklam:** kampanya sayısı, son 7/30 gün harcama, reklam cirosu, getiri; sıfır satışlı açık kampanya;
   stoksuz ürüne giden reklam; "Yetersiz Bakiye" ile duran kampanya; yurt dışı bölge hedefi.
3. **Görünürlük ve huni:** Favori & Görüntülenme raporunda görüntülenme → sepet/favori → sipariş; ana 5-6
   arama sorgusunda mağazanın ilk 72 üründe yeri ve reklam yoğunluğu (`canli-orneklem.md`).
4. **İlan kartı ve kalite:** başlık, açıklama, boş özellik, görsel sayısı ve kuralları, mükerrer ilan,
   değerlendirme; Ürün Kalite Performansı raporunda kapanma riski olan ürünler. Rakip ilk 10 ile yan yana.
5. **Operasyon ve puan:** satıcı puanının 11 metriği, operasyon durumu (turuncu buybox'ı, kırmızı görünürlüğü ve
   reklamı keser), ihlal puanı, soru cevap süresi; hakediş ve kesinti örneklemi.
6. **Vitrin, rozet, kampanyalar:** vitrin sezona uygun mu, rozet koşulları, katılınan ve önerilen promosyonlar,
   kupon türleri, kargo bedava eşiği, açık Ortak otomasyonları.

Çıktı: tek sayfa. Üstte "Kısaca" (5-7 madde, her birinde rakam), sonra "Bu hafta 3 iş", sonra ayrıntı. Her
öneri "müşteri onayıyla" diye biter. Ürün maliyeti yoksa reklamın kâr ettiği ya da zarar ettiği söylenmez;
maliyet istenir.

## 2. İlan SEO'su

Ayrıntı ve formüller `ilan-seo.md`. Sıra:

1. **Kelimeler:** müşteri yorumları ve soruları + Trendyol arama önerileri + ilk sayfadaki rakip başlıkları +
   **mağaza reklamı kelime ekranındaki aranma hacmi ve rekabet seviyesi** (Trendyol'un tek resmi hacim verisi;
   reklam açmadan okunur). Öneri listesindeki sıra arama hacmi değildir.
2. **Önce özellik alanları:** kategorinin bütün alanları, doğru değerle (cinsiyet, renk, form, malzeme, adet).
   Akademi "ürün içeriklerinin doluluğunu" görünürlük göstergeleri arasında sayıyor; alışveriş asistanı da ürün
   meta verisiyle arıyor.
3. **Başlık özellik alanlarından türetilir:** kim için + ürün tipi + ayırt edici özellik + kullanım ya da sezon +
   renk ya da ölçü/adet. Marka, model kodu, stok kodu, barkod ve beden başlığa yazılmaz (Akademi katalog
   standardı). Akademi 9-13 kelime öneriyor (kategoriye göre 3-9); sınır Akademi'de 200, API'de 100 karakter:
   varsayılan 100'ü geçme. Fiyat, kampanya, kargo, iade, iletişim bilgisi yok. Belgelenmemiş özellik yazılmaz.
   Bu kalıp yeni ilan içindir: onaylı ilanda kökten yeni başlık panelde "Ürün İsmi Uyumsuzluğu" ile reddedildi;
   eski başlık aynen başta kalır, kelimeler sona eklenir.
4. **Varyant:** aynı modelin renk ve bedenleri aynı model koduyla gruplanır. Renk ayrı kart açar, beden aynı
   kartta kalır; ürün başına en çok 100 varyant. Model kodu onaydan sonra değişmez.
5. **Açıklama:** ilk satırda alıcının en çok sorduğu şey (beden, ölçü, kullanım), sonra malzeme, bakım, kutu
   içeriği; madde işaretli, müşteri kelimeleriyle. Düz metin (4.000) ve HTML (30.000) iki ayrı alan.
6. **Soru-cevap ve yorum:** sorular 9 saatin altında (puan 08:00-20:00 arasını sayar), tercihen ilk 30 dakikada
   yanıtlanır; tekrar eden soru açıklamaya taşınır. Az yorumlu üründe Yorum Yap Kazan kuponu.

Çıktı tablosu: `Model kodu | Bugün | Önerilen | Eklenen kelimeler | Özellik düzeltmeleri | Not`. Toplu güncelleme
için aynı tablo CSV olarak da verilir. İlk tur ilk 20 ürün; 2 ve 4 hafta sonra ölçülür (görüntülenme, sepete
ekleme, satış, değerlendirme). Panelden elle güncellemede her ilan tek gönderimde onaya gider ve o ürünün formu
ertesi güne kadar yeniden gönderilmez (ikinci gönderim değişikliği geri alıyor); onay 72 saate kadar sürebilir,
açıklama ertesi gün kontrol edilir (`ilan-seo.md` "Panelden güncelleme").

## 3. Görsel seti

Ayrıntı `gorsel.md`. Varsayılan sıra (kategoriye göre uyarlanır): kapak → ikinci açı → yakın çekim → kullanımda
→ ölçü/beden → özellik paneli → ikinci detay → paket. En az 3, en çok 8 görsel. Kapak yazısız, düz açı, açık zemin.
**Yalnız satılan varyant gösterilir: başka renk, "renk seçenekleri" kolajı, pakette olmayan aksesuar yok.**
Hiçbir görselde fiyat, indirim, stok, teslimat, garanti, iade, iletişim, slogan ya da yönlendirme yok; görseller
yazıya da taranıyor. Ek görselde ölçü ve özellik paneli serbest ama kısa: "aşırı yazı" ret sebebi. İlk sayfadaki
rakiplerin çoğu 3-6 görsel kullanıyor; tam ve doğru bir set ucuz bir fark olabilir, etkisi ölçülür.

Üretim: gerçek ürün fotoğrafı esastır. Arka plan, sahne ve panel kodla ya da üretimle yapılabilir; ürünün kendisi
(desen, renk, kesim, adet) değiştirilmez ve sonuç yapay görünmez ("aşırı düzenlenmiş ya da yapay görünen görsel"
ret sebebi). Üretilmiş manken Trendyol ilanına önerilmez.

## 4. Reklam

Ayrıntı `reklam-kampanya.md`. Önce brief'teki başa baş getiri:

```
F        = müşterinin ödediği fiyat (KDV dahil, sepette indirim sonrası; panel cirosuyla aynı taban)
k        = komisyon oranı; Trendyol'a göre oranlara KDV dahil, tutar = k × F
Katkı KK = F/(1+KDV) − k × F/1,2 − hizmet bedeli − kargo − ürün ve ambalaj − iade payı   (hepsi KDV hariç)
Başa baş reklam getirisi = F / KK
Hedef reklam getirisi    = F / (KK − sipariş başı istenen kâr)
```

Panel harcaması KDV dahil gösteriliyorsa paydalar 1,2 ile çarpılır (ilk ay bir faturayla kontrol edilir). Panel
getirisi reklamı **görüntüleyenlerin** 7 gün (mağaza reklamında 14 gün) içindeki bütün alımlarını, mağazanın diğer
ürünleri dahil sayar; pay bırak. 350 TL altındaki üründe kargo baremi (1 günlük termin ya da hızlı teslimat
etiketiyle yaklaşık yarı fiyat) ve hizmet bedeli kârı reklamdan önce belirler.

Düzen: az sayıda kalıcı kampanya (çok satanlar, yeni ürünler, mağaza reklamı), haftada bir okuma. Ürün reklamına
yalnız buybox kazanan, stoğu yeterli, ilanı düzeltilmiş ürünler; buybox'ta olmayan ürün için mağaza reklamı ya da
influencer. Karar atıf penceresi kapanmış dönemle verilir: ürün reklamında en az 7 gün, mağaza reklamında 14 gün
önce biten hafta. O dönemde başa başın altında kalan ürün kampanyada duraklatılır. Sıfır satışla belirgin tıklama
alan üründe önce ilan kartına ve fiyata bakılır. Günlük aç-kapa yok. Bakiye gece çekilir; yetmeyen kampanya
"Yetersiz Bakiye" ile durur ve elle "Devam Et" ister (Otomatik Reklam Bakiyesi müşterinin kararı).

Meta'dan Trendyol'a trafik: Meta tarafı Meta reklam skill'leriyle; satış Trendyol panelinden okunur, Meta'da
ölçülemez. Panelin kendi Meta reklamı yeniden hedefleme yapar ve istenen dönemden 7 gün önce açılır.

## 5. Kampanya takvimi

`reklam-kampanya.md`'deki takvim ve promosyon listesi. Her müşterinin brief'ine kendi sezonları yazılır (iç giyim
14 Şubat, pijama kış, mayo yaz, takviye okul dönemi, porselen bayramlar). Trendyol kampanya başvuruları 2-3 hafta
önce kapandığı için büyük günlerden 4-5 hafta önce stok, ilan ve görsel hazır olur. 2027: Ramazan 8 Şubat'ta
başlar, 8 Mart hem Kadınlar Günü hem bayram arifesi, Ramazan Bayramı 9-11 Mart, Kurban Bayramı 16-19 Mayıs.
Promosyonda kuponlar (Üründen Kazan, Takipçi Kazan, Hedef Kitle, Yorum Yap Kazan), Avantajlı Ürün Etiketleri,
Flaş, koşullu indirim ve hediye paketi; her indirim için başa baş yeniden hesaplanır. İndirim öncesi fiyat son 10
günün en düşük fiyatıdır (yönetmelik m.14); indirimden önce fiyat yükseltilmez.

## Diğer skill'ler

- Meta reklamı (Trendyol'a trafik dahil): Meta reklam skill'leri (ör. meta-ads-weekly, meta-ads-diagnostics).
- Reklam metni ve kreatif varyasyonu: ad-creative. Metin cilası: humanizer.
- Instagram içeriği Trendyol'a müşteri getirmek için: ig-* skill'leri (kuruluysa).
- Görsel üretimi: kurulu görsel üretim araçları; ürünün kendisi değiştirilmez (`gorsel.md`).
