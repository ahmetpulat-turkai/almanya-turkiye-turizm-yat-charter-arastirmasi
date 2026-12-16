# Almanya → Türkiye turizm pazarı: tur operatörleri, platformlar ve yat/charter firmaları (araştırma, Aralık 2026)

**Germany → Türkiye tourism market research:** German tour operators, online travel platforms, travel-agency networks and yacht/gulet charter companies that sell or broker Turkish holidays (Göcek, Fethiye, Marmaris, Bodrum, Datça, Antalya). 228 companies, 126 of them confirmed with an independent second source.

**Almanya'dan Türkiye'ye tatil için turist gönderen** tur operatörleri (Reiseveranstalter), çevrimiçi seyahat platformları, acente zincirleri ve özellikle Türkiye'de **yat / gulet / tekne kiralama** (Yachtcharter Türkei) yapan ya da pazarlayan firmaların kaynaklı listesi.

Arama sözcükleri: Almanya turizm acenteleri Türkiye, Yachtcharter Türkei, Gulet Charter Deutschland, Segeltörn Türkei, Türkei Reiseveranstalter, German travel agencies Turkey, yacht charter Turkey German market, Göcek yat kiralama Almanya pazarı.

## Dosyalar
| Dosya | İçerik |
|---|---|
| [RAPOR.md](RAPOR.md) | Okunabilir rapor: özet, uyarılar, 95 yat/charter firması ve 133 operatör/platform/acente tablosu |
| [data/firmalar-almanya.csv](data/firmalar-almanya.csv) | Tüm 228 firma, virgüllü (Excel/Python için) |
| [data/firmalar-almanya.tsv](data/firmalar-almanya.tsv) | Aynı veri, sekme ayraçlı |
| [ham-ajan-notlari/](ham-ajan-notlari/) | İlk tur (6 araştırma kümesi) özet notları: okunamayan siteler, atlanan diller |

## Sütunlar (CSV/TSV)
`ad`, `kategori` (yat/charter | operatör/platform/acente), `tur`, `web`, `merkez_ulke`, `ikinci_kaynak_dogrulama` (doğrulandı | kısmen | doğrulanamadı), `tuzel_kisi`, `merkez_adres`, `turkiye_ilgisi`, `yat_ilgisi`, `iletisim_kanali`, `iletisim_adresi`, `kaynak_url` (ilk tur kaynak sayfası), `ikinci_kaynak_url`, `ikinci_kaynak_turu`, `ilk_tur_dogrulama`, `eksik_nedeni_2tur`, `not_2tur`, `kumeler`.

## Yöntem
1. **Tur 1 (15.12.2026):** 6 çakışmasız araştırma kümesi, Almanca ağırlıklı çok motorlu arama; her firmanın kendi sitesi (Impressum/Kontakt, Türkiye sayfası) açılıp okundu. Sonuç: 362 ham satır → alan adına göre birleştirince 284 benzersiz firma, 228'i ölçüte uyan ana liste.
2. **Tur 2 (16.12.2026):** 228 firmanın hepsi için firmanın kendi sitesi dışında bağımsız bir kaynak (North Data, online-handelsregister, Wikipedia, sektör dizini) açılıp okundu. Sonuç: 126 doğrulandı, 28 kısmen, 74 doğrulanamadı.

## Sınırlar (dürüstlük notu)
- "Doğrulandı" sektör dizini kaydıyla da verilmiş olabilir; tüzel kişi kanıtı için `tuzel_kisi` sütununa bak.
- Merkez ülke yalnız "doğrulandı" satırlarında ikinci kaynakla teyitlidir; diğerlerinde ilk tur ajan beyanıdır.
- Cloudflare/CAPTCHA/403 korumalı siteler aşılmadı (ör. Nautal, Click&Boat, HappyCharter, Dream Yacht Charter): bu yüzden listede yoklar.
- İlk tur bir kümede yalnız Almanca arandı. TÜRSAB belge arama ve Creditreform kullanılamadı.
- Bazı firmalar için tasfiye/silinme kaydı bildirildi (RAPOR.md "Önemli uyarılar"); ajan raporuna dayanır.
- İletişim bilgileri firmaların kendi sitelerinde kamuya açık yayımladıkları kurumsal kanallardır. Almanya'da izinsiz ticari e-posta UWG §7 ile kısıtlıdır; bu depo hukuki tavsiye değildir.
- Otomatik araştırma ajanlarıyla üretildi; her kayıt elle tek tek gözden geçirilmedi (8 kayıtlık rastgele örnekte e-postalar kaynak sayfada bulundu).

## Sıradaki ülkeler
Hedef pazar listesinin devamı (İngiltere, Rusya, Polonya, Hollanda, ABD, Fransa ...) aynı yöntemle eklenecek.

## Güncelleme 16.12.2026
ChatGPT araştırması ve birleşik liste: [chatgpt-devir-16-12/](chatgpt-devir-16-12/README.md) (358 birleşik kayıt, filtreli hedef liste, Türkiye merkezlilerin ayrı listesi, dışlama gerekçeleri). `data/firmalar-almanya.csv` değiştirilmedi.
