# R-environment-decals-001 · Decal ve yüzey detay kütüphanesi
- 31 Aralık 2026 · Proje sahibinin paralel üretim dalgası 2, görev 8. [PR #47](https://github.com/bsezgin3547-coder/sacred-grace/pull/47) main ile birleştirildi (`cf95213`). Oyuna bağlı değil.
- **Tamamlanan:** 64 iz tek atlasta (40 yeni + iç zemin 16 + arazi 8), yüzeye oturan örgü iz sistemi, oyun sırasında bırakılan iz havuzu, 12 mağaza kaydı, deneme sahnesi. Kullanım `assets/inbox/surface-decals/README.md`.
- **Teknik karar:** sabit izlerde `Decal` düğümü yerine kesilmiş örgü. İki çizicide de çalışır, mesh başına 8 sınırı yoktur; 27 izli oda 4 ek çizim çağrısı. Harita standardı bölüm 6'daki "duvar ve iç zeminde Decal düğümü" satırına alternatiftir.
- **Bilinen sorun:** Forward+ yarı saydam izleri biraz daha açık gösterir. Compatibility 4.8'de `PREMUL_ALPHA_FACTOR` derlenmiyor.
- **Bekleyen:** görsel onay, savaş kanı atlası önerisinin onayı (`combat_blood_atlas.webp`), ekran kartında ölçüm, gerçek Terrain3D arazisinde deneme.
