<p align="center">
  <img src="assets/banner.svg" alt="Trendyol Marketing ve SEO Playbook" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img alt="Lisans: MIT" src="https://img.shields.io/badge/lisans-MIT-2A2622"></a>
  <img alt="Dil: Türkçe" src="https://img.shields.io/badge/dil-T%C3%BCrk%C3%A7e-F4A259">
  <img alt="Son doğrulama: Aralık 2026" src="https://img.shields.io/badge/son%20do%C4%9Frulama-Aral%C4%B1k%202026-2A2622">
</p>

# Trendyol Marketing ve SEO Playbook

Trendyol'da satış yapan mağazalar için hazırlanmış bir [Claude](https://claude.com) skill'i. Ajansın ya da
marka ekibinin Trendyol'daki işini tek bir düzene sokar: yeni mağazanın ilk gün denetimi, ilan SEO'su, Trendyol
kurallarına uyan görsel seti, Trendyol reklamlarının kâr hesabı ve yılın kampanya takvimi.

Kurallar Trendyol'un resmi kaynaklarından, örnekler gerçek arama sonuçlarından ve gerçek mağaza
denetimlerinden geliyor. Her kuralın yanında kaynağı ve son doğrulama tarihi var.

## Aralık 2026'da ilk sayfada ne gördük

Yedi kategoride Trendyol aramasının ilk 24 ürününü tek tek ölçtük (oturum açmadan, 11 Aralık 2026):

| Bulgu | Rakam |
|---|---|
| İlk 24 üründen kaçı reklam | 8 ile 15 arası. Bazı aramalarda ilk 5 ürünün hepsi reklam. |
| Reklamla üste çıkan ilanların değerlendirme sayısı | Medyan 4-45. Organik ilanlarda 47-1.782. |
| Başlık uzunluğu (marka dahil) | Medyan 61-97 karakter |
| Görsel sayısı | Medyan 3-6. Üst sıralarda tek görselli ilan bile var. |
| Doldurulan özellik alanı | Kategoriye göre 4 (oyuncak) ile 25 (pijama) arası |

Bundan çıkan iki sonuç: yeni bir ilan ilk sayfaya çoğunlukla reklamla girer, organik yer için yorum birikimi
gerekir. Rakiplerin çoğu Trendyol'un izin verdiği görsel sayısını ve özellik alanlarını kullanmıyor; bu da en
ucuz fark. Tablonun tamamı ve yöntemi: [`canli-orneklem.md`](skills/trendyol/references/canli-orneklem.md).

## Neler yapar

| İş | Ne çıkar | Dosya |
|---|---|---|
| **Mağaza denetimi** | Paranın nereden kaçtığı (stok, reklam, görünürlük, ilan kartı, satıcı puanı) ve "bu hafta 3 iş" | [`magaza-denetimi.md`](skills/trendyol/references/magaza-denetimi.md) |
| **İlan SEO'su** | Kelime listesi, kategoriye göre başlık kalıbı, açıklama şablonu, özellik ve varyant düzeni; ürün başına önce/sonra tablosu | [`ilan-seo.md`](skills/trendyol/references/ilan-seo.md) |
| **Görsel seti** | Trendyol kurallarına uyan 6-8 görsellik sıra, kategoriye göre set, üretim kuralları | [`gorsel.md`](skills/trendyol/references/gorsel.md) |
| **Reklam** | Komisyon, hizmet bedeli, kargo ve vergiyle başa baş reklam getirisi; kampanya düzeni; haftalık okuma | [`reklam-kampanya.md`](skills/trendyol/references/reklam-kampanya.md) |
| **Kampanya takvimi** | Promosyon araçları ve yılın büyük günleri, hazırlık tarihleriyle | [`reklam-kampanya.md`](skills/trendyol/references/reklam-kampanya.md) |
| **Vakalar** | Anonim mağaza denetimleri ve kaynaklı dış vakalar | [`vakalar.md`](skills/trendyol/references/vakalar.md) |

Her müşteri için tek bir brief dosyası tutulur (ürün maliyetleri, komisyonlar, başa baş getiri, sezon takvimi):
[`trendyol-brief-sablonu.md`](skills/trendyol/references/trendyol-brief-sablonu.md).

## Kurulum

**Claude Code**

```bash
git clone https://github.com/canermoral5-sys/trendyol-marketing-seo-playbook.git
```

```bash
cp -R trendyol-marketing-seo-playbook/skills/trendyol ~/.claude/skills/trendyol
```

Güncellemeleri `git pull` ile almak istersen kopyalamak yerine bağlantı kur:

```bash
ln -s "$PWD/trendyol-marketing-seo-playbook/skills/trendyol" ~/.claude/skills/trendyol
```

**Claude uygulaması (claude.ai, masaüstü)**

`skills/trendyol` klasörünü zip'le ve uygulamanın skill yükleme bölümünden ekle. Skill, Trendyol'dan söz ettiğin
konuşmalarda kendiliğinden devreye girer.

## Nasıl kullanılır

Skill'i çağırmak için özel bir komut gerekmez; Trendyol işini anlatman yeterli. Örnekler:

```text
Yeni bir Trendyol müşterimiz var, pijama satıyor. Satıcı panelinden son 30 günün satış raporunu ve ürün
listesini ekledim. İlk gün denetimini yap.
```

```text
Şu 20 ürünün başlığını ve açıklamasını Trendyol SEO'suna göre yeniden yaz. Önce "kadın kışlık pijama" ve
"büyük beden pijama" aramalarının ilk sayfasına bak.
```

```text
Ürün maliyetlerimiz bu tabloda. Trendyol ürün reklamında her ürün için başa baş reklam getirisini hesapla ve
geçen haftanın reklam raporunu oku.
```

```text
Güneş gözlüğü için Trendyol görsel seti planla: hangi görsel hangi sırada, hangisinde ne yazacak.
```

## İlkeler

1. **Satıcı paneli salt okunur.** Fiyat, stok, reklam, kampanya ya da ilan değişikliği kullanıcı tek tek
   onaylamadan yapılmaz.
2. **Kaynaksız kural yok.** Trendyol'un kuralları ve ücretleri sık değişir. Son doğrulaması 90 günden eski kural
   önce resmi kaynaktan yeniden kontrol edilir.
3. **Ürünle birebir.** Başlıkta, özellikte ve görselde ürünün olmayan bir özelliği yazılmaz, gösterilmez.
4. **Yorum satın alınmaz.** Yorum karşılığı hediye ya da indirim önerilmez.
5. **Önce stok, sonra reklam.** Stoğu biten ürüne reklam harcanmaz.
6. **Hedef, markanın kendi maliyetinden çıkar.** Kategori ortalaması hedef olarak kullanılmaz.

## Klasör yapısı

```text
skills/trendyol/
├── SKILL.md                         # sıra, kurallar, hangi dosyaya ne zaman bakılır
└── references/
    ├── magaza-denetimi.md           # ilk gün kontrol listesi
    ├── ilan-seo.md                  # başlık, açıklama, özellik, varyant, kelime araştırması
    ├── gorsel.md                    # görsel kuralları ve kategoriye göre setler
    ├── reklam-kampanya.md           # reklam, başa baş hesap, promosyonlar, takvim, ücretler
    ├── canli-orneklem.md            # ilk sayfa ölçüm yöntemi ve son ölçüm
    ├── vakalar.md                   # anonim vakalar ve dış vakalar
    ├── trendyol-brief-sablonu.md    # müşteri başına brief
    └── kaynaklar.md                 # her kuralın kaynağı ve son doğrulama tarihi
```

Adı `-ozel.md` ile biten dosyalar (ajansa özel kurallar, müşteri ayrıntıları) bu repoya konmaz. Kendi
ekibinin kurallarını `references/yerel-ozel.md` adıyla eklersen skill önce onu okur.

## Katkı

Bir kural değiştiyse ya da yanlışsa issue aç veya pull request gönder. Değişikliğin yanına kaynağını (Trendyol
Akademi sayfası, panel duyurusu, resmi doküman) ve tarihini ekle. Kaynaksız rakam eklenmez.

## Sorumluluk reddi

Bu repo Trendyol'un resmi bir ürünü değildir ve Trendyol ile bağlantılı değildir. Trendyol adı ve markası
sahibine aittir. İçerik bilgi amaçlıdır; komisyon, ücret ve kurallar için her zaman satıcı panelindeki güncel
bilgiye bak.

## Hazırlayan

[Growvia](https://growvia.consulting) · Trendyol, Meta ve Google'da büyüme için ajans.

Lisans: [MIT](LICENSE)
