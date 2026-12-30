# R-terrain-materials-001 · Dış mekân zeminleri
- 31 Aralık 2026 · Proje sahibinden doğrudan atama. [PR #33](https://github.com/bsezgin3547-coder/sacred-grace/pull/33), main merge 9a76303.
- **Tamam:** 12 özgün PBR zemin (kuru/ıslak toprak, çamur, köy yolu, orman zemini, yapraklar, çimen, yosun, kar, kirli kar, kayalık, mağara). `assets/materials/terrain01/` 2K Terrain3D paketi, `layers.json` ve vitrin; Asset Studio'da onay bekleyen 13 öğe (`assets/inbox/ground-*`).
- **Kararlar:** 2K = 8 m, doygunluk en çok %28. Geçiş shader'ı yalnız önizleme; oyunda bu iş Terrain3D'nin. Oyun dokuları normal Git'te (yaklaşık 160 MB, kayıplı sıkıştırma normalleri bozuyor). 4K kaynak proje dosyalarında, `tools/materials/terrain01/build.py` ile yeniden üretilir.
- **Kontrol:** 12/12 dikiş testi, BC7 içe aktarma, manifestler, iki GLB'nin görüntüleyicide açılması, gece/gündüz izometrik görseller.
- **Eksik:** Görsel onay, gerçek Windows ekran kartı ve FPS, Terrain3D eklentisi içinde deneme. Oyun haritasına bağlı değil.
- **Sınır:** Dik yamaçta üstten izdüşüm uzar. Çimen zemindir, ayakta 3B ot içermez.
