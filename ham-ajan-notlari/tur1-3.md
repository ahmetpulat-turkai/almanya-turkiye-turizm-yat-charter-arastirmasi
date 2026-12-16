# Küme 3: Almanca Yachtcharter Türkei sağlayıcıları

## Özet
- 74 satır (3.tsv): 63 ana_liste=EVET, 11 HAYIR (Türkiye/yat ilgisi okunamadı ya da zayıf). Hedef 40 aşıldı.
- Ana liste ölçütü "Almanya'da kayıtlı VEYA Almanca hizmet veren". Almanya'da kayıtlı (imprint'te DE adres) olanlar: GMM, Bulut Yachting, Blu Charter, 1a Yachtcharter, Argos, Sailpoint, TOERN.de, sailwithus, Kaya Lodge, Traveljunkies, BlaueReise.info, blauereise.com, Achterspring, Moby Dick, HELMSail, Maestros, Master Yachting, Zizoo/Borrow A Boat, Boataround (Berlin adresi), ADAC Skipper, Yachtcharterfinder (yaklaşık 20). Geri kalan EVET satırları (TR, FR, NL, SE, CH, AT, UK ve kayıt yeri okunamayanlar) yalnız Almanca hizmet veren; `ulke` ve `eksik_veya_celisen` sütununda belirtildi.
- Okuma yöntemi: ara.py (Almanca) ile aday, sonra curl ile sayfa + imprint/iletişim sayfası metni; oku.py/dogrula.py kullanılmadı. Bu yüzden dogrulama = "kısmen" (TEK-KAYNAK); hiçbiri "doğrulandı" yazılmadı. İletişim yalnız sitelerde yayımlı kurumsal e-posta/form/telefon.
- Tüzel kişi adı ayıklanamayan satırlarda "okunamadı" yazıldı (uydurma yok). Charterwerk: imprint'te Österreich geçiyor, kayıt ülkesi belirsiz.

## diller
de (ana), en (bazı sorgular de ile birlikte karışık sonuç); sonuçta Almanca sayfalar okundu.
## atlanan diller ve nedeni
tr (Türkçe sorgu): Küme Almanca sağlayıcı odaklı olduğu için yapılmadı; Türk firmaların Almanca sayfaları de ile bulundu. Ayrı Türkçe sorgu, en: yapılmadı (zaman).
## okunamayan/alternatifle okunan
- İçerik JS/Cloudflare nedeniyle curl ile okunamadı (satıra EKLENMEDİ): Nautal, Click&Boat, HappyCharter, Dream Yacht Charter (Cloudflare), Pitter Yachting, Boatcrowd, yacht-rent.de, Orva Yachting, Yachtcharter Dagen, karenyachting.de, yachtcharter-türkei.de, guletcharter.com, toernfinder.de, Cosmos Yachting (DE sayfası boş döndü), Frankonia Yachtcharter, ahoi-charter, join-the-crew, scansail, zacherl-charter, charteryacht24, gulet-tuerkei.com, sonne-segeln-pur.de, VigoTours, Sailpoint-Yachtcharter.de (e-posta yok), Charterindex (imprint/e-posta yok), JustBoat (e-posta yok).
- Eksik/çelişkili: imprint 404 veren siteler (Medsail, Sebastus, Tengri, Navio, Danielis, MedGulets) için tüzel kişi okunamadı; e-posta yine de ana/iletişim sayfasında görüldü.
- guletyacht.de, guletcruises.de, bluecruise.org, Yachtico, Maviboncuk, Oneway-Segeln: e-posta okunamadı; form/telefon yazıldı (telefonlar imprint'ten).
