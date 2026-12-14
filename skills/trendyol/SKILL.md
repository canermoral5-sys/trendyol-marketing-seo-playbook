---
name: trendyol
description: "Trendyol seller growth for client stores: first-day store audit (stock, ads, search visibility, listing quality, seller score), listing SEO (title, description, attributes, variants, keyword research from Trendyol's own search), product image sets within Trendyol's listing rules (cover, feature panels, size chart, colors, package), Trendyol ads (product ads, store ads, break-even ROAS from commission, service fee, shipping and tax, weekly read) and the promotion calendar. Use whenever the user works on a Trendyol store or mentions 'Trendyol mağazası,' 'Trendyol SEO,' 'Trendyol başlık,' 'ürün başlığı,' 'ürün açıklaması,' 'özellik alanları,' 'Trendyol görseli,' 'ürün görseli,' 'Trendyol reklamı,' 'ürün reklamı,' 'mağaza reklamı,' 'reklam getirisi,' 'Trendyol kampanya,' 'Flaş Ürün,' 'Efsane Günler,' 'satıcı puanı,' 'ticari seviye,' 'komisyon,' 'buybox,' 'Trendyol'da görünmüyoruz,' 'Trendyol satışları düştü,' or 'mağaza denetimi.' For Meta ads that send traffic to Trendyol use the Meta ads skills for the Meta side; for ad copy at scale use ad-creative."
metadata:
  version: 1.1.0
---

# Trendyol

Trendyol'da satış yapan mağazalar için ajans ve marka ekiplerinin çalışma düzeni. Beş iş yapar:

1. **Mağaza denetimi:** yeni müşterinin ilk günü. Paranın nereden kaçtığını bulur, "bu hafta 3 iş" çıkarır.
2. **İlan SEO'su:** başlık, açıklama, özellik alanları, varyant düzeni, kelime araştırması.
3. **Görsel seti:** Trendyol kurallarına uyan 6-8 görsellik set ve sırası.
4. **Reklam:** ürün ve mağaza reklamları, başa baş getiri, haftalık okuma.
5. **Kampanya takvimi:** promosyon araçları ve yılın büyük günleri.

Bilgi `references/` içinde. Bu dosya sırayı ve kuralları tutar.

| Dosya | Ne zaman |
|---|---|
| `references/magaza-denetimi.md` | Yeni müşteri, "satışlar düştü", "neden görünmüyoruz" |
| `references/ilan-seo.md` | Başlık, açıklama, özellik, varyant, kelime, soru-cevap, yorum, panelden güncelleme |
| `references/gorsel.md` | Görsel kuralları, set sırası, kategori setleri, üretim yolu |
| `references/reklam-kampanya.md` | Reklam türleri, başa baş hesap, haftalık okuma, promosyonlar, takvim, ücretler |
| `references/canli-orneklem.md` | Bir aramanın ilk sayfasını ölçme kodu ve son ölçüm |
| `references/vakalar.md` | Anonim mağaza vakaları, dış vakalar, canlı örneklemin özeti |
| `references/trendyol-brief-sablonu.md` | Müşteri başına tek brief dosyası |
| `references/kaynaklar.md` | Her kuralın kaynağı, tarihi ve son doğrulama günü |

## Değişmeyen kurallar

0. **Yerel kurallar önce.** `references/yerel-ozel.md` varsa ilk onu oku: ajansın klasör düzeni, onay veren
   kişi, müşteriye giden metnin kuralları, kendi vakaları orada. Bu dosyayla çelişirse yerel dosya kazanır.
1. **Panel salt okunur.** Fiyat, stok, kampanya, reklam, başlık, görsel değişikliği ancak kullanıcı tek tek
   onayladıktan sonra yapılır; müşteri onayı gerekiyorsa kullanıcı iletir. Satıcı paneline şifre girilmez:
   kullanıcının açık oturumu varsa okunur, yoksa erişim müşteriden istenir.
2. **Önce brief.** Müşteri klasöründe `trendyol-brief.md` varsa oradan başla; yoksa ilk denetimde kur
   (`trendyol-brief-sablonu.md`). Hedefler müşterinin maliyetinden çıkar, kategori ortalamasından değil.
3. **Yalnız ölçülen ve kaynaklı.** Trendyol kuralları, komisyonlar, hizmet bedeli ve reklam ayarları sık değişir.
   `kaynaklar.md`'de "son doğrulama" tarihi 90 günden eskiyse kuralı müşteriye söylemeden önce resmi kaynaktan
   (Trendyol Akademi, satıcı paneli duyuruları, developers.trendyol.com) yeniden doğrula ve dosyayı güncelle.
   Üçüncü taraf iddiası "Trendyol böyle diyor" diye aktarılmaz.
4. **Ürünle birebir.** Başlık, özellik ve görselde ürünün olmayan bir özelliği yazılmaz, gösterilmez (malzeme,
   form, aroma, adet, beden). Yanlış özellik iade ve ilan reddi sebebidir.
5. **Yorum satın alınmaz.** Yorum karşılığı hediye, indirim, iade vaadi yok; satıcı kendi ürününe yorum
   yazmaz. Paket kartında yalnız teşekkür ve yorum hatırlatması; kupon, indirim, site ya da sosyal medya
   adresi yok (Trendyol müşteriye tanıtım broşürü göndermeyi sözleşmeye aykırılık sayabiliyor).
6. **Önce stok, sonra reklam.** Stoğu bitmiş ya da bitmek üzere olan ürüne reklam açılmaz, açıksa kapatılması
   önerilir. Satış raporundaki stok sütununa güvenme, Ürün Listesi'nden oku.
7. **Ortak ürün sayfası.** Başka satıcıların da sattığı ürünlerde (dünya markaları, aynı barkod) başlık ve
   açıklama çoğunlukla değiştirilemez; orada kaldıraç fiyat, teslimat hızı ve satıcı puanıdır.
8. **Gizlilik.** Müşteri adları, mağaza kimlikleri ve ciroları bu skill'in paylaşılan dosyalarına yazılmaz;
   yalnız adı `-ozel.md` ile biten dosyalara ve müşteri klasörüne.

## 1. Mağaza denetimi

Yeni müşteride ilk iş. Ayrıntılı kontrol listesi `magaza-denetimi.md`. Sıra para kaybının büyüklüğüne göre:

1. **Stok:** ilk 20 ürün (ciro sırası) ve stokları. Stoksuz çok satan = en büyük kayıp.
2. **Reklam:** kampanya sayısı, son 7/30 gün harcama, reklam cirosu, getiri; sıfır satışlı açık kampanya;
   stoksuz ürüne giden reklam; yurt dışı bölge hedefi.
3. **Görünürlük:** ana 5-6 arama sorgusunda mağazanın ilk 72 üründe yeri; aynı sorguda reklam yoğunluğu
   (`canli-orneklem.md`).
4. **İlan kartı:** başlık uzunluğu ve kalıbı, açıklama, boş özellik, görsel sayısı, mükerrer ilan, değerlendirme
   sayısı. Rakip ilk 10 ile yan yana.
5. **Operasyon ve puan:** satıcı puanı, kargolama süresi, soru cevap süresi, iptal ve iade oranı (kategori bazında).
6. **Vitrin ve kampanyalar:** vitrin sezona uygun mu, katılınan ve önerilen promosyonlar, kargo bedava eşiği.

Çıktı: tek sayfa. Üstte "Kısaca" (5-7 madde, her birinde rakam), sonra "Bu hafta 3 iş", sonra ayrıntı. Her
öneri "müşteri onayıyla" diye biter. Ürün maliyeti yoksa reklamın kâr ettiği ya da zarar ettiği söylenmez;
maliyet istenir.

## 2. İlan SEO'su

Ayrıntı ve formüller `ilan-seo.md`. Sıra:

1. **Kelimeler:** panelin raporları (erişim varsa) + müşteri yorumları ve soruları + Trendyol arama önerileri +
   ilk sayfadaki rakip başlıkları. Öneri listesindeki sıra arama hacmi değildir.
2. **Önce özellik alanları:** kategorinin bütün alanları, doğru değerle (cinsiyet, renk, form, malzeme, adet).
   Boş alan, o filtreyi kullanan alıcıya ilanı göstermeyebilir (mantık çıkarımı; Trendyol filtre etkisini
   ayrıca açıklamıyor).
3. **Başlık özellik alanlarından türetilir:** kim için + ürün tipi + ayırt edici özellik (malzeme, form, kesim,
   içerik) + kullanım ya da sezon + renk ya da ölçü/adet; model kodu sona. Marka ayrı alandır, başlığa yazılmaz
   (Trendyol kartta önüne ekler). En fazla 100 karakter. Fiyat, kampanya, kargo, iade, iletişim bilgisi yok.
   Belgelenmemiş özellik (UV400, %100 pamuk) yazılmaz. Bu kalıp yeni ilan içindir: onaylı ilanda kökten yeni
   başlık panelde "Ürün İsmi Uyumsuzluğu" ile reddedildi; eski başlık aynen başta kalır, kelimeler sona eklenir.
4. **Varyant:** aynı modelin renk ve bedenleri aynı model koduyla gruplanır. Renk Trendyol'da yine ayrı kart açar,
   beden aynı kartta kalır. Model kodu onaydan sonra değişmez; yanlış gruplanmış ürünü yeniden açmak yorum kaybı
   riski taşır, yorumların kartlar arasında paylaşıldığı ürün sayfasında doğrulanmadan önerilmez.
5. **Açıklama:** ilk satırda alıcının en çok sorduğu şey (beden, ölçü, kullanım), sonra malzeme, bakım, kutu
   içeriği. Müşteri yorumlarındaki kelimeler kullanılır.
6. **Soru-cevap ve yorum:** sorular aynı gün yanıtlanır; tekrar eden soru açıklamaya taşınır.

Çıktı tablosu: `Model kodu | Bugün | Önerilen | Eklenen kelimeler | Özellik düzeltmeleri | Not`. Toplu güncelleme
için aynı tablo CSV olarak da verilir. İlk tur ilk 20 ürün; 2 ve 4 hafta sonra ölçülür (görüntülenme, ziyaret,
satış, değerlendirme). Panelden elle güncellemede her ilan tek gönderimde onaya gider ve o ürünün formu ertesi
güne kadar yeniden gönderilmez (ikinci gönderim değişikliği geri alıyor); açıklama ertesi gün kontrol edilir
(`ilan-seo.md` "Panelden güncelleme").

## 3. Görsel seti

Ayrıntı `gorsel.md`. Varsayılan sıra (kategoriye göre uyarlanır): kapak → ikinci açı → yakın çekim → kullanımda
→ ölçü/beden → özellik paneli → renk seçenekleri → paket. API barkod başına 8 görsel kabul ediyor. Kapak sade;
hiçbir görselde fiyat, indirim, stok, teslimat, garanti, iade, iletişim ya da yönlendirme yok. Ek görsellerde
bilgi paneli serbest. İlk sayfadaki rakiplerin çoğu 3-6 görsel kullanıyor; tam ve doğru bir set ucuz bir fark
olabilir, etkisi ölçülür.

Üretim: gerçek ürün fotoğrafı esastır. Arka plan, sahne ve panel kodla ya da üretimle yapılabilir; ürünün kendisi
(desen, renk, kesim, adet) değiştirilmez. Üretilmiş manken Trendyol ilanına önerilmez (birebir uyum, iade riski).

## 4. Reklam

Ayrıntı `reklam-kampanya.md`. Önce brief'teki başa baş getiri:

```
F        = müşterinin ödediği fiyat (KDV dahil, sepette indirim sonrası; panel cirosuyla aynı taban)
Katkı KK = F/(1+KDV) − komisyon − hizmet bedeli − kargo − ürün ve ambalaj − iade payı   (hepsi KDV hariç)
Başa baş reklam getirisi = F / KK
Hedef reklam getirisi    = F / (KK − sipariş başı istenen kâr)
```

Panel harcaması KDV dahil gösteriliyorsa paydalar 1,2 ile çarpılır (ilk ay bir faturayla kontrol edilir). Panel
getirisi mağazanın diğer ürünlerinin satışını da sayar; pay bırak.

Düzen: az sayıda kalıcı kampanya (çok satanlar, yeni ürünler, mağaza reklamı), haftada bir okuma. Karar atıf
penceresi kapanmış dönemle verilir: ürün reklamında en az 7 gün, mağaza reklamında 14 gün önce biten hafta.
O dönemde başa başın altında kalan ürün reklamdan çıkarılır (panel çıkarmaya izin vermiyorsa kampanya kapatılıp
yeniden açılır). Sıfır satışla belirgin tıklama alan üründe önce ilan kartına ve fiyata bakılır. Günlük aç-kapa
yok.

Meta'dan Trendyol'a trafik: Meta tarafı Meta reklam skill'leriyle; satış Trendyol panelinden okunur, Meta'da
ölçülemez.

## 5. Kampanya takvimi

`reklam-kampanya.md`'deki takvim ve promosyon listesi. Her müşterinin brief'ine kendi sezonları yazılır (iç giyim
14 Şubat, pijama kış, mayo yaz, takviye okul dönemi, porselen bayramlar). Trendyol kampanya başvuruları 2-3 hafta
önce kapandığı için büyük günlerden 4-5 hafta önce stok, ilan ve görsel hazır olur. İndirim öncesi fiyat son 10
günün en düşük fiyatıdır (yönetmelik m.14); indirimden önce fiyat yükseltilmez.

## Diğer skill'ler

- Meta reklamı (Trendyol'a trafik dahil): Meta reklam skill'leri (ör. meta-ads-weekly, meta-ads-diagnostics).
- Reklam metni ve kreatif varyasyonu: ad-creative. Metin cilası: humanizer.
- Instagram içeriği Trendyol'a müşteri getirmek için: ig-* skill'leri (kuruluysa).
- Görsel üretimi: kurulu görsel üretim araçları; ürünün kendisi değiştirilmez (`gorsel.md`).
