# R-miranda-yuz-001 · Miranda yüzü
- Tarih: 31 Aralık 2026. Durum: **sürüyor, gri form V2 Baran'ın onayında.** V1 formu reddedildi.
- Kod: sacred-grace, dal `claude/project-thread-8lp1fw`, `tools/character/miranda_face/` (README sırayı anlatır). Görseller: proje klasöründe `miranda-yuz/`.
- Kararlar: yüz Baran'ın yapay zekâ görseline benzer, hatlar bir tık keskin, 39 yaş. Üçlü görsel esas, yan görsel yardımcı. Yakalık kıyafet referansı değil.
- Sıradaki adım: form onayı, sonra cilt (çil, ince yara), 3 saç seçeneği (kulak görünür), mimik, 56 kemik, LOD, rahibe setiyle uyum, Asset Mağazası.

**Durum 2026-12-31 (Baran durdurdu, kota):** Burun, cilt, göz, kaş ve açık saçın ilk sürümü hazır, görsel onay bekliyor. Sıradaki adım: "devam" gelince Baran'ın notlarına göre düzelt, ardından toplu saç ve savaş örgüsü (kaynak: `/mnt/project-files/miranda-yuz/kaynak/`, kod: sacred-grace `claude/project-thread-8lp1fw`).

**Durum 2026-12-31 (akşam):** Yüz + görseldeki açık saç Baran'ın görsel onayını bekliyor (`05_yuz_acik_sac.jpg`). Onay gelmeden oyuna, mağazaya veya main'e hiçbir şey girmez. Topuz ve savaş örgüsü Baran'ın isteğiyle bırakıldı, silinmedi. Oyun modeli (iskelet, ifade, LOD) hazırlandı, Godot'ta denenmedi.

**Yüz V3 (2026-12-31):** Baran V2'yi reddetti (gözler pörtlek, burun kötü, cilt zayıf). Perspektif, burun tabanı, kapak kıvrımı ve iris yeniden çözüldü; kaş ve göz çevresi doğrudan görselden alındı. Saç bırakıldı. `07_yuz_sacsiz.jpg` onay bekliyor. Oyun GLB'leri V2 formundan, onaydan sonra yeniden üretilmeli.

**Yüz V4 (2026-12-31):** Baran V3 için "yön doğru, canlı değil" dedi; burun şekli kabul. Göz tek parça ve kirpik gerçek kapak kenarından, üst dudak hacimli, nazal çizgi yumuşak, 54 bin tek tek gözenek. Burun 0,03 mm içinde sabit. `09` ve `10` numaralı kareler onay bekliyor. Godot'ta denenmedi.

**Yüz V5 (2026-12-31):** Baran V4'ü beğendi ("Marcus dahil en iyisi"), dudak ve bakış düzeltmesi istedi; gözenek sonraya kaldı. Dudak rengi ve göz/kaş biçimi görselden ölçülerek düzeltildi, burun sabit. `11` ve `12` numaralı kareler onay bekliyor.

**Yüz V6 (2026-12-31):** Kapak kıvrımı indi, göz çukuru gölgelendi, dudak koyu güle çekildi, gözenek derinleşti; burun sabit. `poz.py` beş yüz pozu üretir (ifadeler `g_rig.py` ile V6 formunda çalıştı). `13` ve `14` numaralı kareler onay bekliyor. Godot'ta denenmedi.

**Motor denemesi durduruldu (2026-12-31):** V6 başı `g2.py` ile GLB'ye çevrildi (35,5 bin üçgen, 67 ifade, `miranda-yuz/deneme/`). Godot'ta açılmadı, malzeme ayarı yapılmadı. Oyuna eklenmedi. Baran V6 yüzünü ve motor denemesini henüz onaylamadı.

## Oyuna bağlandı, kaba hali (31 Aralık 2026)

- Baran'ın isteğiyle Miranda oyunda: V6 yüz, aynı kimlikten gövde, uzun saç, `miranda-gothic-nun` kıyafeti. Ayakkabısız 1,65 m. sacred-grace PR #85.
- Son görünüm onayı ayrı; Baran ana karakterleri sonra güncelleyecek.
- Görünümü değiştirmek: `miranda_face/g2.py` → `govde.py` → `isolde/gbody.py` → `import_miranda.gd`. Yalnız `miranda-oyun.res` değişir.
- Normal duruşa hafif kısık bakış ve yan gülümseme işlendi (`g2.py` DURUS).
- Geçen testler: wardrobe, outfit, character_rig, demo_route, face.
- Açık kusur: hareket ederken çorabın altından ten yer yer görünüyor; saç çizgisi oyunun çiziminde kırık.
- Exe bu işte çıkarılmadı.
