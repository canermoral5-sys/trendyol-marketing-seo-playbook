# Kaynaklar

**Son doğrulama: 17.12.2026** (önceki: 11.12.2026). Kural: bir satırın son doğrulaması 90 günden eskiyse o kural
müşteriye söylenmeden önce yeniden kontrol edilir ve tarih güncellenir.

Okuma durumu:

- **Tarayıcıda okundu:** sayfanın tam metni belirtilen tarihte açılıp okundu.
- **Dizin özeti:** içerik arama motoru dizininden ya da başkasının aktarımından okundu. Tarayıcıda yeniden kontrol et.
- **Doğrudan:** PDF, developers.trendyol.com ya da mevzuat metni doğrudan okundu.
- **3. taraf:** Trendyol dışı kaynak; tarih ve yazar yanında. Resmi kural gibi aktarılmaz.

**Akademi (Satıcı Bilgi Merkezi) nasıl okunur:** sayfalar JavaScript ile ve gecikmeyle yükleniyor; WebFetch boş
döner. Tarayıcıda açıp 5-7 saniye bekleyince çoğu sayfa oturumsuz okunuyor (11.12'de "oturum istiyor" sanılan
sayfaların çoğu yalnız geç yükleniyordu). Hızlı okuma: akademi.trendyol.com açıkken aynı kökenden gizli bir
iframe'e `/tr/satici-bilgi-merkezi/detay/<slug>` yükleyip `main` metnini almak. 17.12.2026'da oturumsuz
içerik vermeyenler: `trendyol-ici-urun-reklami`, `platform-hizmet-bedeli`, "Yapay Zeka Ortak" kategori sayfası.
Bölüm listeleri: `/tr/satici-bilgi-merkezi/<bölüm>` (ör. `reklam`, `raporlar-`, `urun-islemleri`,
`siparis-ve-kargo`, `finans`, `promosyon-ve-fiyat`, `gelisim`, `yapay-zeka-eklentisi`). Sayfa adresleri
numaradan ada yönleniyor (ör. detay/41 → detay/satici-puani).

## Trendyol resmi: Akademi, 17.12.2026'da tarayıcıda okundu

Adreslerin hepsi `https://akademi.trendyol.com/tr/satici-bilgi-merkezi/detay/` + aşağıdaki ad.

| Konu | Sayfa | Kullanıldığı yer |
|---|---|---|
| Claude eklentisi (Trendyol Seller Center): kurulum, 4 yetki, test sürümü; ChatGPT eklentisi | `claude-eklentisi-kurulumu`, `chatgpt-eklentisi-kurulumu`, `kullanim-kosullari` (sözleşme m.4.2.3 Entegrasyon Araçları) | SKILL.md, magaza-denetimi |
| Ortak otomasyonları (Mikro İhracat, mağaza tasarımı, görselli yorum, Bugün Kargoda, işleme al, otomatik reklam bakiyesi) | `yapay-zeka-asistani` | magaza-denetimi, reklam-kampanya |
| Satıcı puanı: 11 metrik, dönem ve ağırlıklar, soru cevap 08-20 ve 9 saat, renk bantları | `satici-puani` | magaza-denetimi |
| Ürün kalite performansı: haftalık, 7/14/30 gün kapatma | `urun-kalite-performansi-raporu` | magaza-denetimi |
| Mağaza kapatma 3/7/30 gün, stok ve fiyat sıfırlama | `satici-magazasi-operasyonel-performans-degerlendirmeleri` | magaza-denetimi |
| Satışa kapatılma sebepleri (çoklanan ürün, fahiş fiyat, tasarım hakkı vb.) | `satisa-kapatilma-sebepleri-ve-aksiyonlari` | magaza-denetimi |
| Rozetler: Başarılı Satıcı, Hızlı Satıcı, Mavi Tik, Yetkili Satıcı | `rozetler` | magaza-denetimi |
| Avantajlı Ürün Etiketleri (3 seviye, haftalık) | `etiketler`, `avantajli-urun-etiketleri` | magaza-denetimi, reklam-kampanya |
| Raporlar: Favori & Görüntülenme, Ürün Performansım, Trendyol'un En'leri | `favori-goruntulenme-raporu`, `urun-performansim`, `trendyolun-enleri-raporu` | magaza-denetimi, ilan-seo |
| Katalog standartları: başlık 3-200, marka/barkod/stok yok, barkoda göre değişen özellik başlıkta yok; açıklama düz metin 4.000 / HTML 30.000, iki ayrı alan; en az 3 görsel | `urun-yukleme-sirasinda-zorunlu-alanlar` | ilan-seo, gorsel |
| Başlık: 9-13 kelime, kategori tablosu | `urun-isim-uzunlugunda-dikkat-edilmesi-gerekenler` | ilan-seo |
| Ürün ret sebepleri (tam liste: ad 3-200, 100 varyant, 8 görsel, görselde yasaklı kelime, sakıncalı görsel, yanıltıcı beyan, güncelleme yetki kısıtlaması) | `urun-ret-detaylari` | ilan-seo, gorsel |
| Görsel rehberi: yalnız satılan varyant, aşırı yazı ve yapay görünen görsel yok, pakette olmayan aksesuar, onay 72 saat | `urun-gorseli-secimi-ve-yukleme` | gorsel |
| Video Merkezi | `video-merkezi` | gorsel |
| Excel ile ürün bilgisi güncelleme | `urun-bilgisi-guncelle` | ilan-seo |
| Hediye paketi ve hediye notu | `hediye-paketi-ve-hediye-notu-olusturma` | reklam-kampanya, magaza-denetimi |
| Güvensiz ürünler (24 saatte kaldırma) | `guvensiz-urunlere-dair-yeni-kurallar-ve-yaptirimlar` | (bilgi) |
| Satış Artırma İpuçları (görünürlük göstergeleri, başlık, görselde ölçü, sepet büyütme, kategori önerileri) | `satis-artirma-ipuclari` | ilan-seo, gorsel, magaza-denetimi |
| Reklam: verilebilir ürün kuralları, sözlük (7/14 gün, doğrudan/dolaylı), ödeme hesaplama (bütçe kaydırma), indirimli ciro, SSS (bütçe, TBM, buybox'sız strateji, influencer modelleri, canlı yayın, Meta), ürün reklamı oluşturma (50 ürün, 15-5.000 TL, 50.000 TL), oluşturulan reklamlar, mağaza reklamı (10 kelime, GBM, 4 ürün) | `reklam-verilebilir-urun-kurallari`, `reklam-sozlugu`, `reklam-odemeleri-hesaplama`, `indirimli-urunlerde-reklam-cirosu-hesaplama`, `reklam-yonetimi-hakkinda-sikca-sorulan-sorular`, `urun-reklami-olusturma`, `urun-reklamlari`, `olusturulan-reklamlar`, `magaza-reklami` | reklam-kampanya |
| Komisyon: oranlara KDV dahil, yeni satıcı 15 gün / 2 ay, kadın girişimci; komisyon = oran × satış fiyatı; iadede mahsup | `trendyol-komisyonlari`, `komisyon-tutari-hesaplama`, `iadelerde-komisyon` | reklam-kampanya |
| Kargo baremi (10.08.2026 tablosu, firma bazında), 350 TL standart, desi /3000 | `kargo-baremi-uygulamasi` | reklam-kampanya |
| Kuponlar (4 tür, Yorum Yap Kazan, Hedef Kitle 7 kitle) | `kuponlar` | reklam-kampanya, ilan-seo |
| Flaş Ürünler, indirimlerin uygulanma sırası, buybox ölçütleri | `flas-urunler`, `indirimlerin-uygulanma-sirasi`, `buybox-nedir` | reklam-kampanya, ilan-seo |

## Trendyol resmi: diğer

| Konu | Kaynak | Durum |
|---|---|---|
| Ürün onay süreci, ret sebepleri, görsel teknik kuralları, yanıltıcı beyan | akademi detay/urun-onay-sureci (eski no: 349) | Tarayıcıda okundu, 11.12.2026 |
| Ürün oluşturma: `title` 100 karakter, açıklama HTML 30.000, 8 görsel, 1200x1800, barkod ve model kodu 40 karakter | https://developers.trendyol.com/v2.0/docs/product-create-createproducts (Türkiye), https://developers.trendyol.com/v3.0/docs/product-create-v2 (uluslararası) | Doğrudan, 17.12.2026 yeniden okundu (ikisi de 100) |
| Menşei için ayrı `origin` alanı 16.12.2026'dan itibaren zorunlu | https://developers.trendyol.com/v3.0/changelog/changelog (kayıt 30.11.2026) | Dizin özeti (ajan raporu) |
| Listeleme limiti kademeleri 50.000 / 75.000 / 150.000 / 500.000 / sınırsız (14.09.2026'dan) | https://developers.trendyol.com/v2.0/docs/1-service-limitations (13.12.2026) | Dizin özeti (ajan raporu); Akademi detay/277 "350 bin" diyordu |
| Onaylı ürün güncelleme (değişmeyen alanlar, özellik güncellemesi) | https://developers.trendyol.com/v3.0/docs/product-update-approved-product-v2.md (14.10.2026) | Doğrudan |
| Açıklama HTML kuralları, varyant alanları | https://developers.trendyol.com/v3.0/docs/copy-of-1-product-services-best-practices.md (08.06.2026) | Doğrudan |
| Kategori özellikleri | https://developers.trendyol.com/v3.0/docs/category-attribute-list-v2.md (05.05.2026) | Doğrudan |
| Soru-cevap (10-2.000 karakter, 3 iş günü) | https://developers.trendyol.com/v3.0/docs/answering-customer-questions.md (24.09.2026) | Doğrudan |
| Ürün videosu (API) | https://developers.trendyol.com/docs/seller-integration-video-api (03.07.2026) | Doğrudan |
| Buybox kontrol servisi | https://developers.trendyol.com/v3.0/docs/12-product-buybox-check-1.md (13.05.2026) | Doğrudan |
| Pazaryeri iş modelleri, mikro ihracat | https://developers.trendyol.com/docs/pazaryeri-i%CC%87%C5%9F-modelleri-1 (07.12.2026) | Doğrudan |
| Komisyon tablosu: oranlar, Seviye 4-5, kadın girişimci sütunu, "Komisyon % (KDV Dahil)", "Vade (İş Günü)" | https://tymp.mncdn.com/prod/documents/engagement/yasal_surecler/guncel_trendyol_komisyon_oranlari.pdf (Last-Modified 13.08.2026, 14 sayfa) | Doğrudan (ajan raporu, 17.12.2026) |
| Ürün listeleme kuralları (görsel ürünle aynı, izinsiz görsel, satışı durduran eşikler %3 / %2 / %60) | https://tymp.mncdn.com/prod/documents/policy/trendyol-urun-listeleme-kurallari.pdf | Doğrudan, tarihsiz |
| Satışa uygun olmayan ürünler | https://tymp.mncdn.com/prod/documents/engagement/yasal_surecler/satisa_uygun_olmayan_urunler.pdf | Doğrudan, tarihsiz |
| Satıcı Mağazası kullanım ilkeleri | https://tymp.mncdn.com/prod/documents/policy/trendyol-satici-magazasi-kullanim-ilkeleri.pdf | Doğrudan, tarihsiz |
| Reklam ürünleri: mağaza reklamında banner/video, CPM ve CPD günlük rezervasyon; Hedef Kitleli Banner; Tanıtım; influencer ağı; ajans başvurusu | https://ads.trendyol.com/ | Doğrudan (ajan raporu, 17.12.2026) |
| Trendyol Tech: sıralama sinyalleri (09.07.2026), alışveriş asistanı ve hibrit arama (03.12.2026), sözlük normalizasyonu (13.11.2026) | https://medium.com/trendyol-tech/shipping-search-ranking-models-faster-a-config-driven-approach-4e55f7e5706b ; https://medium.com/trendyol-tech/how-we-reshape-the-online-shopping-experience-with-ai-cfc730958363 ; https://medium.com/trendyol-tech/beyond-text-analysis-wildcards-plugins-and-dictionaries-0c3d98382916 | Doğrudan (ajan raporu) |
| Trendyol entegrasyon geliştirici aracı (Claude/Codex/Cursor eklentisi, MCP, kategori özelliği doğrulama) | https://github.com/Trendyol/trendyol-integration-developer-tool (oluşturma 07.05.2026, son push 11.06.2026) | Doğrudan, 17.12.2026 |
| Ticari seviye eşikleri, operasyon durumu, ihlal puanı, tedarik edememe, raporlar | akademi detay/277, 391, 242, 207, 311, 205, 153, 154, 209, 92, 99, 100, 232 | Dizin özeti (11.12.2026) |

## Mevzuat

| Konu | Kaynak |
|---|---|
| Ticari Reklam ve Haksız Ticari Uygulamalar Yönetmeliği değişikliği (yapay zekâ m.18/8, m.27/12; yorumlar m.28/B; influencer m.23/A), RG 01.07.2026 sayı 33297, yürürlük 01.08.2026 | https://www.resmigazete.gov.tr/eskiler/2026/07/20260701-9.htm ; konsolide: https://www.mevzuat.gov.tr/MevzuatMetin/yonetmelik/7.5.20435.pdf |
| Bakanlık duyurusu (01.07.2026) | https://ticaret.gov.tr/haberler/ticaret-bakanligi-tarafindan-ticari-reklam-ve-haksiz-ticari-uygulamalar-yonetmeliginde-yapilan-degisikliklerle-tuketicilerin-aldatici-reklam-ve-ticari-uygulamalara-karsi-korunmasi-guclendiriliyor |
| 2027 e-ticaret idari para cezaları (%27,83 artış), RG 16.12.2026 sayı 33462, yürürlük 01.01.2027 | https://www.resmigazete.gov.tr/eskiler/2026/12/20261216-7.htm (tablo görsel; tutarlar ekovitrin.com 16.12.2026 aktarımı) |
| 6563 sayılı Kanun değişikliği (kampanyaya zorlama yasağı, 5 iş günü ödeme, büyük platform kısıtları), RG 07.07.2022 | https://www.resmigazete.gov.tr/eskiler/2022/07/20220707-2.htm |
| Aracı Hizmet Sağlayıcı Yönetmeliği (sıralama parametreleri sözleşmede, askı öncesi gerekçe), RG 29.12.2022; değişiklik RG 08.03.2025 | https://www.resmigazete.gov.tr/eskiler/2022/12/20221229-5.htm |
| Bakanlık yönetmelik taslağı (veri taşınabilirliği, kargo sorumluluğu, marka-arama motoru reklamı), Ağustos 2026, yayımlanmadı | Haber aktarımı (mynet 18.08.2026, haberhurriyeti 23.08.2026) |
| E-ticaret stopajı %1 (GVGT Seri 330) | https://www.lexpera.com.tr/resmi-gazete/metin/gelir-vergisi-genel-tebligi-seri-no-330 |
| Mesafeli Sözleşmeler Yönetmeliği (cayma, istisnalar) | https://resmigazete.gov.tr/eskiler/2014/11/20141127-6.htm |
| Rekabet Kurulu Trendyol kararı (2023), otomatik fiyatlandırma taahhüdü (2024); 02.04.2026 tarihli 26-11/344-131 sayılı karar (taahhütler sürüyor, bağımsız denetçi şartı kalktı) | https://www.rekabet.gov.tr/Dosya/dsm-nihai-karar-duyuru.pdf ; 2026 kararı: patronlardunyasi.com 19.10.2026 aktarımı |
| Reklam Kurulu 375. toplantı (12.11.2026): yurt dışı kaynaklı yorumların kaynağını belirtmeyen pazaryerine ceza | https://www.alomaliye.com/?p=194405 (17.11.2026) |
| Ödeme süresinin başlangıcı (6563 ek m.1/2-a) | hukukcularevi.com (01.12.2026) [3] |

## Üçüncü taraf (kullanılanlar)

| Konu | Kaynak | Tarih |
|---|---|---|
| Hizmet bedeli ayrıntısı (iade, dijital, mikro ihracatta yok; değişim ve yeniden gönderimde var) | https://eticaretradari.com/satici-rehberi/trendyol-hizmet-bedeli/ | kontrol 29.11.2026 |
| Kargo desi tarifeleri | https://ezv.com.tr/kargo-ucretleri/trendyol ; https://www.parasut.com/blog/trendyol-kargo-ucretleri ; dopigo.com | 02.11 ; 04.11 ; 03.12.2026 |
| Ceza tutarları 2026 tablosu (sözleşme m.9.2, yürürlük 27.07.2026) | https://www.ecomtrex.com/trendyol-2026-guncel-cezai-sartlari/ | 28.06.2026, tek kaynak |
| İhlal puanı derlemesi; itiraz "3 iş günü" iddiası | https://www.veritasdijital.com/trendyol-ihlal-puani-nedir/ ; PazaryeriBot (YouTube, 10.11.2026) | tarihsiz ; 10.11.2026 |
| Yapay zekâ ibaresi önerisi | https://themegamerchant.com/blog/pazar-haberleri-2026-09-28 | 28.09.2026 |
| CEO açıklamaları (soruların ¼'ü yapay zekâyla, Ortak, Kasım hedefleri) | https://www.dunya.com/sirketler/trendyoldan-kasim-ayi-icin-rekor-hedef-15-milyar-ziyaret-120-milyon-urun-haberi-845404 | 27.10.2026 |
| Trendyol LLM, 10+ dilde çeviri | https://www.capital.com.tr/haberler/tum-haberler/yapay-zeka-e-ticarette-artik-bir-arac-degil-akilli-bir-is-ortagi | 11.09.2026 |
| Influencer ağı ve canlı yayın (CMO röportajı) | https://webrazzi.com/2025/11/03/trendyol-grubu-cmo-su-kutay-konakci-influencer-agimizla-turkiye-deki-markalari-yeni-pazarlara-tasiyoruz/ | 03.11.2025 |
| Ajans 30/60/90 planı; teşhis sırası | threepointdigital.com/trendyol-pazaryeri-yonetimi ; vayes.com.tr/pazaryeri-yonetimi | 20.11.2026 ; tarihsiz |
| Satıcı topluluğu: reklam şikâyetleri; son çeyrek YouTube başlıkları | sikayetvar.com/trendyol/partner/reklam ; YouTube | 2026 |
| Mağaza portföyü benchmark | https://tordijital.com/benchmark | Ağustos 2026 |
| Trendyol Almanya + Google vaka çalışması | https://business.google.com/tr/think/ai-excellence/trendyol-gemini-ve-vision-ai-ile-donusumleri-artirdi/ | Mayıs 2024 |
| Satıcı vakaları (Magu, Evle, Eriza Home, Limeo; Trendyol ilanı) | https://www.haberturk.com/usaktan-bukrese-sivastan-dubaiye-trendyol-ile-buyuyen-kobilerin-sinirlari-asan-basarisi-3895073 | 30.06.2026 |
| Desenİzmir (AA) | https://www.aa.com.tr/tr/isdunyasi/e-ticaret/trendyolun-e-ihracat-destegi-kadin-girisimcinin-hikayesini-kuresel-pazara-tasidi/702522 | 23.05.2026 |
| Pilloveland, Mirach Textile (sponsorlu) | https://webrazzi.com/2025/10/10/e-ihracatin-sampiyonu-trendyol-ile-made-in-turkiye-urunler-dunya-sahnesinde/ | 10.10.2025 |
| Romanya pazarı | https://www.revistabiz.ro/comerciantii-locali-genereaza-peste-jumatate-din-volumul-de-business-al-trendyol-in-romania-urmatoarea-etapa-fiind-cresterea-lor-la-nivel-regional/ | 01.04.2026 |
| Kasım 2026 kampanya tarihleri ve 1-11 Kasım sonucu | https://www.yeniakit.com.tr/haber/11-gunde-77-milyon-urun-trendyolda-kasim-rekoru-2034198.html | 17.11.2026 |
| Diyanet 2027 takvimi (Ramazan, bayramlar) | haber aktarımı, 24.08.2026 | 24.08.2026 |

## Bizim ölçümlerimiz

| Konu | Yer |
|---|---|
| 7 aramanın ilk 24 ürünü, reklam yoğunluğu, başlık/görsel/özellik ölçüleri | `canli-orneklem.md` (11.12.2026, oturumsuz) |
| Takviye ve güneş gözlüğünde ilk sıradaki ilanların bütün görselleri (yazılı panel kullanımı) | 11.12.2026, oturumsuz, ekran görüntüsüyle |
| Mağaza denetimleri | `vakalar.md` (Aralık 2026) |
| Satıcı panelinden içerik güncelleme: onaylı ilanda başlık reddi, "Onaya Gönder" davranışı, yansıma süresi | `ilan-seo.md` (14.12.2026, bir giyim mağazasında 13 ilan) |
| Reklam paneli: bakiyenin gece çekilmesi ve "Yetersiz Bakiye", tarih filtresi, tek ürün duraklatma, buybox'ı olmayan ürün | `reklam-kampanya.md` (14-15.12.2026, bir giyim mağazası) |

## Açık sorular (bir sonraki doğrulamada)

- Ürün reklamı sayfası (`trendyol-ici-urun-reklami`) ve platform hizmet bedeli sayfası oturumsuz içerik vermedi;
  oturumla okunmalı.
- Atıftaki "görüntüleme" tıklama mı gösterim mi; panel reklam harcaması KDV dahil mi; ürün ve mağaza reklamı
  cirosundan iade düşülüyor mu.
- Ürün reklamında başlatıldıktan sonra ürün ekleme-çıkarma: Akademi'nin iki sayfası çelişiyor ("yapılamaz" ve
  "Reklama Ürün Ekle"); ürün başına günlük alt sınır 10 mu 15 mi; reklam başına 50 ürün mü sınırsız mı.
- Mağaza reklamında videolu format ve CPD günlük rezervasyon her satıcıda açık mı.
- Başlık sınırı: Akademi 200, API 100. Panel formu 100'ü aşan başlığı kabul ediyor mu (bir ilanda dene).
- "Güncelleme Özel Karakterler İçeremez" hangi alanlar için geçerli.
- Yorumların renk kartları arasında paylaşılıp paylaşılmadığı.
- Onaylı ilanda başlığın ne kadarı değişince "Ürün İsmi Uyumsuzluğu" reddi geliyor (14.12.2026'da yalnız kökten
  yeniden yazma ve sona ekleme denendi).
- Panelden gönderilen açıklama değişikliğinin ürün sayfasına yansıma süresi (düz metin ve HTML iki ayrı alan;
  14.12 gönderimlerinde HTML mi düz metin mi güncellendiği kontrol edilmeli).
- İhlal puanına itiraz süresi: Akademi 7 gün, bir üçüncü taraf 3 iş günü.
- "0 gün terminli siparişlerde 1 Ocak 2027'den itibaren gecikme cezası" iddiası ([3] tek kaynak, Trendyol
  duyurusu bulunamadı).
- 2027 hizmet bedeli, kargo tarifesi ve Trendyol kampanya takvimi; 6502 sayılı Kanun'un 2027 ceza tebliği.
- Listeleme limiti: Akademi 350 bin, geliştirici dokümanı 500 bin.
- Trendyol'un yapay zekâ görseli eğitimleri (Akademi TrainingId=25378, 26179) bir ibare öneriyor mu.
