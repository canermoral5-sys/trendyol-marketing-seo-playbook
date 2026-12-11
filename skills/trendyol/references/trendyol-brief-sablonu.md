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
- Kapsam (müşteriyle anlaşılan): <ilan SEO / görsel / reklam / kampanya / mağaza yönetimi>

## Birim ekonomi (maliyetler KDV hariç; satış fiyatı F KDV dahil, sepette indirim sonrası)
| Kalem | Değer | Kaynak |
|---|---|---|
| Komisyon oranı (kategori başına) | | panel > Komisyon / fatura |
| Sipariş başı hizmet bedeli | | panel / Trendyol duyurusu |
| Kargo (anlaşma, desi başı) | | panel |
| Satıcının karşıladığı kargo bedava eşiği | | promosyonlar |
| Stopaj / vergi kesintisi | | muhasebe |
| İade oranı (kategori başına) | | panel > satış raporu |

## Çok satanlar (ilk 20) ve başa baş
| Model kodu | Ürün | Satış fiyatı F (KDV dahil) | Ürün maliyeti | Kargo+ambalaj | Komisyon | Katkı | Başa baş reklam getirisi | Stok (tarih) |
|---|---|---|---|---|---|---|---|---|

Formüller `reklam-kampanya.md`'de. Maliyet gelmeden "reklam kâr ediyor" denmez.

## Reklam
- Aylık reklam bütçesi ve kim onaylar: 
- Kalıcı kampanyalar (ad, kapsam, hedef getiri): 
- Yurt dışı / bölge hedefi var mı: 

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
