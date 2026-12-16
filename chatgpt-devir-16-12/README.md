# ChatGPT araştırması devri ve birleşik liste (16.12.2026)

Kaynak talimat: `ahmetpulat-turkai/football-ai` Issue #18, yorum 7765290112 (16 Aralık 2026). ChatGPT bu depoya yazarken 403 aldığı için ham liste buraya aynen kaydedildi.

| Dosya | İçerik |
|---|---|
| `ham-talimat-18-yorum-7765290112.md` | Talimat metni, olduğu gibi (ham, değiştirilmedi) |
| `chatgpt-adaylar-ham.csv` | ChatGPT listesi, kategorilere ayrılmış: 170 ad |
| `chatgpt-claude-eslesme.csv` | Her ChatGPT adayı için Claude listesiyle eşleşme (sıkı ad eşleştirmesi) |
| `birlesik-tum-adaylar.csv` | Birleşik 358 satır, her satırda `hedef_durumu` ve `dislama_gerekcesi` |
| `filtreli-hedef-liste.csv` | Hedef liste: 168 (Almanya'dan yabancı müşteri hedefi, Türkiye merkezli olmayan) |
| `ayri-turkiye-merkezli.csv` | Türkiye merkezli ayrılanlar: 60 (16 merkezi doğrulanmış, 44 beyan/kanıt yetersiz) |
| `ayri-ticari-olmayan-kanallar.csv` | Topluluk, fuar, pazar aracı: 30 (ChatGPT listesinden, ayrı tutuldu) |
| `adaylar-dogrulanmadi-yalniz-chatgpt.csv` | Yalnız ChatGPT'de olan ve henüz doğrulanmamış 100 aday |
| `dislama-gerekceleri.csv` | Dışlanan her kaydın gerekçesi (90 satır, aynı kayıt bir kez) |

## Yeniden sayım (önceki sayılar kesin değildi)
- ChatGPT: **170** ad (kategoriler: yat 41, operatör 30, OTA 20, ağ 6, bağımsız acente 5, uluslararası yat 17, aktivite 7, okul 13, topluluk 14, fuar 5, pazar aracı 12).
- Claude: **228** (ikinci kaynak: 126 doğrulandı, 28 kısmen, 74 doğrulanamadı).
- Ortak: **40** (37 tam ad + 3 elle takma ad: SAILPOINT, Borrow A Boat/Zizoo, Charterberater). Önceki "41" yaklaşık çıktı.
- Brüt birleşik: **358** (228 + 130 yalnız-ChatGPT). Önceki "357" bir eksik çıktı; "318" yalnız geçici hedefti, doğrulanmış sayı DEĞİL.
- Birleşik içindeki aynı ad yinelenmesi: 0.

## Kaptan listelerinin durumu
- **17 çıkarma adayı:** Türkiye merkezi kanıtlı (6): Ekmar, Viravira, Yildiz, Most Sailing, Gulet Sailor, GuletYacht.de. Merkez kanıtı yok/yetersiz (11): Tengri, YachttoGO, V-GO (Blue Cruises Turkey), Guletbookers.de, Boatmaris, Aren (UK'de aynı adlı dormant şirket var, bağı kanıtlanmadı), MedGulets, Ilyas Gulet, Blue Tour Turkey, Gulet.net, Gulet Yat Kiralama. Hepsi `ayri-turkiye-merkezli.csv`'de; yalnız ilk 6 "doğrulandı" etiketli.
- **Tut:** Bulut Yachting (merkez doğrulanmadı), Koclar (Almanya, doğrulandı), SAILNSTAY (merkez İngiltere, Companies House 15782190; Türkiye değil).
- **Belirsiz:** Maviboncuk, Turkeyachts, Blue Cruise/Xanthos, Blaue Reise Türkei (BlaueReise.info ve blauereise.com iki ayrı kayıt): hedef listede, merkez doğrulanmadı.
- **"Önceki 22 bölgesel aday":** bu listeyi bulamadım; hiçbir dosyada yok. Liste verilirse kontrol edilir.

## Yapılmayanlar
- Yalnız-ChatGPT 130 adayın merkez/iletişim/ikinci kaynak doğrulaması yapılmadı (liste: `adaylar-dogrulanmadi-yalniz-chatgpt.csv` 100 + `ayri-ticari-olmayan-kanallar.csv` 30).
- Ek kaynaklar (DSV kulüp rehberi, VDC üyeleri, COOP TRR, Boating24 acenteleri) taranmadı.
- Erişim engelini aşan hiçbir işlem yapılmadı. Yeni ülkeye geçilmedi.
