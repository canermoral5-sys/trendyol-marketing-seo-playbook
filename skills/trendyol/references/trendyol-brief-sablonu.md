# Trendyol brief'i: şablon

Her Trendyol müşterisi için tek dosya: müşteri klasöründe `trendyol-brief.md` (yeri `yerel-ozel.md`'de). Önce oku; yoksa
ilk denetimde kur. Fiyat, maliyet, komisyon, kargo anlaşması ya da kampanya değiştiğinde aynı gün güncelle.
Boş alan tahminle doldurulmaz: "bilinmiyor, <kimden istenecek>" yazılır.

```markdown
# <Marka> · Trendyol brief'i
Son güncelleme: <GG.AA.YYYY> · Güncelleyen: <ad>

## Mağaza
- Mağaza adı / satıcı kimliği (merchantId): 
- Trendyol'daki marka adları (mağaza adından farklı olabilir): 
- Ana kategoriler ve ciro payı (son 30 gün): 
- Satıcı puanı / ticari seviye / ihlal puanı (tarihiyle): 
- Panel erişimi: <kimin Chrome'unda, hangi kullanıcı, salt okunur mu>
- Trendyol Claude eklentisi: <bağlı değil / bağlı, verilen yetkiler, müşteri onayı tarihi>
- Açık Ortak otomasyonları: <Mikro İhracat / Bugün Kargoda / İşleme Al / Otomatik Reklam Bakiyesi / ...>
- Operasyon: termin (gün), Hızlı Teslimat / Bugün Kargoda etiketi, kargo firması, kendi kargo anlaşması var mı
- Kapsam (müşteriyle anlaşılan): <ilan SEO / görsel / reklam / kampanya / mağaza yönetimi>

## Birim ekonomi (maliyetler KDV hariç; satış fiyatı F KDV dahil, sepette indirim sonrası)
| Kalem | Değer | Kaynak |
|---|---|---|
| Komisyon oranı (kategori başına; tablodaki oran KDV dahil) | | Ticari Şartlar > Komisyon & Vade / fatura |
| Ürünün satış KDV oranı | | muhasebe |
| Sipariş başı hizmet bedeli | | panel / Trendyol duyurusu |
| Kargo (barem tablosu 1 mi 2 mi; 350 TL üstünde desi başı) | | panel > Kargo Fiyatları & Desi |
| Satıcının karşıladığı kargo bedava eşiği | | promosyonlar |
| Stopaj / vergi kesintisi | | muhasebe |
| İade oranı (kategori başına) | | panel > satış raporu |
| Panel reklam harcaması KDV dahil mi (ilk faturayla) | | reklam faturası |
| Vade (iş günü) | | Komisyon & Vade tablosu |

## Çok satanlar (ilk 20) ve başa baş
| Model kodu | Ürün | Satış fiyatı F (KDV dahil) | Ürün maliyeti | Kargo+ambalaj | Komisyon | Katkı | Başa baş reklam getirisi | Stok (tarih) |
|---|---|---|---|---|---|---|---|---|

Formüller `reklam-kampanya.md`'de. Maliyet gelmeden "reklam kâr ediyor" denmez.

## Reklam
- Aylık reklam bütçesi ve kim onaylar: 
- Bakiye yöntemi: <elle yükleme / Otomatik Reklam Bakiyesi, limit> · bakiye kimde biter, kim yükler
- Kalıcı kampanyalar (ad, kapsam, hedef getiri): 
- Influencer (komisyonlu / sabit bütçeli) var mı, oran ya da ücret: 
- Yurt dışı / bölge hedefi var mı: 
- Kuponlar (tür, tutar, alt limit, tarih): 

## İçerik kuralları
- Asla yazılmaz (reddedilen ifadeler, yasal sınırlar, müşterinin istemedikleri): 
- Müşterinin kendi kelimeleri (yorumlardan): 
- Beden/ölçü notu: 

## Takvim
| Dönem | Öne çıkacak ürünler | Hazırlık tarihi |
|---|---|---|

## Açık sorular (kimden)
- 
```
