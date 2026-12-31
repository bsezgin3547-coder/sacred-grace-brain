# R-demether-001 · Demether karakteri (sürüyor)
- Tarih: 31 Aralık 2026. Durum: yüz ve gövde formu hazır, Baran'ın görsel onayı bekleniyor. Ana oyun değişmedi.
- Kod: sacred-grace `claude/project-thread-qt0tds` dalı, `tools/character/demether/` (README sırayı anlatır). Ara veriler: proje klasörü `demether/kaynak/`.
- Yüz üç portreye aynı anda oturtuldu, gövde T-poz siluetinden ölçüldü. Boy 1,89 m, tek ölçek katsayısıyla değişir.
- Taslak hâlde: cilt, makyaj, dalgalı saç (`hair.py`), bordo elbise (`dress.py`).
- Form v2: burun ve alt yüz inceltildi, elmacık belirginleşti. Kalça pürüzünün sebebi Vitruvian'ın Mixamo ağırlıklarında elin kalçaya sızmasıydı, `bd.py noleak()` düzeltir; aynı tabanı kullanan diğer karakterlerin iskeletinde de bakılmalı.
- Bilinen: saç v1 yüzüne göre taslak, dudak köşesinde yandan küçük açık renk nokta var.
- DURDURULDU (Baran, 31 Aralık): kalça, saç v2, elbise, 56 kemik, 67 mimik, LOD0 98 bin ve LOD1 34 bin üçgen hazır; Godot 4.4.1'de duruş ve yürüyüş çalıştı. Modeller ve ara veriler proje klasöründe `demether/model/` ve `demether/kaynak/`. PR açılmadı.
- Sıradaki adım: çene açılınca boyunda çıkan koyu noktayı bul (`godot/t2.gd` ölçümü henüz geçersiz) ve dilin ağzı doldurmasını azalt; sonra `assets/inbox/demether/` girişi, önizleme, PR.
