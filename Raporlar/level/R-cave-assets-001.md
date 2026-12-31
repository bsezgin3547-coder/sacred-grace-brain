# R-cave-assets-001 · Mağara ve kayalık paketi
- 31 Aralık 2026 · Proje sahibinden doğrudan atama. [PR #41](https://github.com/bsezgin3547-coder/sacred-grace/pull/41), main merge 34a59d4.
- **Tamam:** 58 özgün modüler parça (kaya, kayalık, uçurum, boşluk kenarı, mağara duvarı/ağzı, tünel, kemer, sarkıt, dikit, sütun, kristal, cevher). Hepsi kuru, ıslak ve yosunlu. `cave-lab/` bağımsız vitrin (dört sahne); Asset Studio'da onay bekleyen 58 öğe (`assets/inbox/cave-*`).
- **Kararlar:** Hacimsel kaya modeli ve üst ayrıntıdan bake. Üç yüzey hâli tek doku seti ve shader parametresi. 8 m modüller ortak dikişle birleşir; üçgen üst sınırı 15.000. Dosyalar normal Git'te (161 MB). Bağlantı işaretleri `bag_kaya_4` ve `bag_kaya_8`.
- **Kontrol:** 58 parça içe aktarma ve görüntü, 58 manifest, üç öğenin görüntüleyicide açılması, Windows paketinin üretilmesi. Vitrinlerde 34–68 çizim, 224–422 bin üçgen.
- **Eksik:** Görsel onay, gerçek Windows ekran kartı ve FPS. Oyun haritasına bağlı değil.
- **Sınır:** `stone_scatter` collision'ı yüzeyden en çok 0,33 m taşar. Vitrinlerde doku belleği 129–254 MB; gerçek bölgede az sayıda parça türü seçilmeli.
