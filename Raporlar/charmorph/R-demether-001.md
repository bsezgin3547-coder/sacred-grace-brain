# R-demether-001 · Demether karakteri (sürüyor)
- Tarih: 31 Aralık 2026. Durum: yüz ve gövde formu hazır, Baran'ın görsel onayı bekleniyor. Ana oyun değişmedi.
- Kod: sacred-grace `claude/project-thread-qt0tds` dalı, `tools/character/demether/` (README sırayı anlatır). Ara veriler: proje klasörü `demether/kaynak/`.
- Yüz üç portreye aynı anda oturtuldu, gövde T-poz siluetinden ölçüldü. Boy 1,89 m, tek ölçek katsayısıyla değişir.
- Taslak hâlde: cilt, makyaj, dalgalı saç (`hair.py`), bordo elbise (`dress.py`).
- Form v2: burun ve alt yüz inceltildi, elmacık belirginleşti. Kalça pürüzünün sebebi Vitruvian'ın Mixamo ağırlıklarında elin kalçaya sızmasıydı, `bd.py noleak()` düzeltir; aynı tabanı kullanan diğer karakterlerin iskeletinde de bakılmalı.
- Bilinen: saç v1 yüzüne göre taslak, dudak köşesinde yandan küçük açık renk nokta var.
- Tamam: kalça, telli mat saç, kıvrımlı bordo kadife elbise, 56 kemik, 67 yüz şekli, LOD0 105.609 ve LOD1 35.231 üçgen. Godot 4.4.1'de küçük projede denendi, oyunun içinde denenmedi. `assets/inbox/demether/` PR'ı açık.
- Yüz v3 (31 Aralık): `refit.py` ciltli renderdaki işaret noktalarını portreyle karşılaştırıp geri besler, `photo.py` portre ayrıntısını ışığından ayırıp dokuya taşır. Göz kararı inceltme (`slim`) yüzü portreden uzaklaştırmıştı, bırakıldı. Baran kıyafet istemedi; elbise ve oyun modeli kenarda, PR 68 taslakta.
- Sıradaki adım: Baran'ın yüz onayı. Bilinen: profilde burun ucu az kalkık, şakakta makyaj izi, saç taslak. Oyun modeli eski yüzle, onaydan sonra yeniden üretilmeli.
