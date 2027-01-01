# R-demether-001 · Demether karakteri (sürüyor)
- Tarih: 31 Aralık 2026. Durum: yüz ve gövde formu hazır, Baran'ın görsel onayı bekleniyor. Ana oyun değişmedi.
- Kod: sacred-grace `claude/project-thread-qt0tds` dalı, `tools/character/demether/` (README sırayı anlatır). Ara veriler: proje klasörü `demether/kaynak/`.
- Yüz üç portreye aynı anda oturtuldu, gövde T-poz siluetinden ölçüldü. Boy 1,89 m, tek ölçek katsayısıyla değişir.
- Taslak hâlde: cilt, makyaj, dalgalı saç (`hair.py`), bordo elbise (`dress.py`).
- Form v2: burun ve alt yüz inceltildi, elmacık belirginleşti. Kalça pürüzünün sebebi Vitruvian'ın Mixamo ağırlıklarında elin kalçaya sızmasıydı, `bd.py noleak()` düzeltir; aynı tabanı kullanan diğer karakterlerin iskeletinde de bakılmalı.
- Bilinen: saç v1 yüzüne göre taslak, dudak köşesinde yandan küçük açık renk nokta var.
- Tamam: kalça, telli mat saç, kıvrımlı bordo kadife elbise, 56 kemik, 67 yüz şekli, LOD0 105.609 ve LOD1 35.231 üçgen. Godot 4.4.1'de küçük projede denendi, oyunun içinde denenmedi. `assets/inbox/demether/` PR'ı açık.
- Yüz v3 (31 Aralık): `refit.py` ciltli renderdaki işaret noktalarını portreyle karşılaştırıp geri besler, `photo.py` portre ayrıntısını ışığından ayırıp dokuya taşır. Göz kararı inceltme (`slim`) yüzü portreden uzaklaştırmıştı, bırakıldı. Baran kıyafet istemedi; elbise ve oyun modeli kenarda, PR 68 taslakta.
- Baran v3 için "dandik çizgi film karakteri gibi" dedi. Yüz v4: `real.py` (kıl kaş/kirpik, ıslak göz, nötr ifade, stüdyo ışığı), `groom.py` (telden geçici saç), `photo.py`/`texd.py` (portredeki boya deseni ve kaş dokudan silindi, gözenek ve bölgesel pürüz eklendi). Görseller: demether/09_yuz_v4_*.jpg.
- Sıradaki adım: Baran'ın yüz v4 onayı. Bilinen: eyeliner zayıf, burun ucu yandan kızarık, saç geçici. Çizim Cycles ile; Godot'ta denenmedi. Oyun modeli eski yüzle, onaydan sonra yeniden üretilmeli.
- Kıyafet (Baran seçti, 31 Aralık akşam): Goth Wedding Dress (CMBC, CC BY 4.0). Etek/manşet/omuz kaynaktan kesilip oturtuldu, kırmızı etek önden açık; korse, dantel, siyah şort, dizüstü file çorap ve bot bizde üretildi. Betikler: tools/character/demether/goth, exportg.py. Modeller: demether/model/gotik (149 bin / 57 bin üçgen, 56 kemik). Godot'ta ayrı projede duruş/yürüme/koşu denendi; koşuda arka bacak eteği deliyor. Oyuna BAĞLANMADI; Baran'ın yüz ve kıyafet onayı bekleniyor. PR 68'deki eski elbiseli model güncellenmedi.

## Güncelleme: 2026-12-31 akşam (baran geri bildirimi, 20:28Z)
- Durum: baran onayı bekliyor, oyuna bağlı değil. PR 68 hâlâ eski modeli taşıyor.
- Kıyafet: orijinal renkler (siyah 36,34,38; mürdüm 54,29,47), tül ve omuz yok, etek yeniden kuruldu (`goth/skirt2.py`), kısa dantelli şort, gotik desenli çorap, ayakkabısız 1,89 m.
- Yüz: yeni gülümsemeyen portreye oturtuldu (`camfit.py`, `refit.py`), saç akış alanıyla yeniden yazıldı (`flow.py`, `groom3.py`, oyun kartları `gamehair.py`).
- Model: 161.562 / 56.023 üçgen, proje dosyalarında `demether/model/gotik_v2/`; ara veriler `demether/kaynak/v5/`.
- Godot 4.4.1 ayrı test projesinde duruş, yürüme, koşma karesi denendi. Oyunun içinde denenmedi, depo testleri çalıştırılmadı.
- Eksik: koşuda etek arkasında bacak açıklığı (kumaş kemiği gerek), topuklu 1,96 m hali.

## Güncelleme: 2027-01-01
- Saç çizgisi, şakak, cilt dokusu, göz makyajı, koyu siyah ve etek arkası düzeltildi. Durum: baran onayı bekliyor, oyuna bağlı değil.
- Model: `demether/model/gotik_v3/` (161.561 / 56.023 üçgen). Ara veriler `demether/kaynak/v6/`.
- Siyah, orijinal ölçümün yaklaşık 0,6 katı parlaklıkta; mürdüm orijinal ölçümde.
- Koşunun dört anı Godot test projesinde denendi: uyluk kapalı, diz tam bükülünce baldır etekten çıkıyor. Ağırlık ayarı yetmedi, kumaş fiziği ya da etek kemiği gerek.
- Kapsam dışı: topuklu 1,96 m hali.

## Oyuna bağlandı: 2027-01-01 (baran onayı, 14:10Z)
- PR 68 main'e birleştirildi. Baş ve beden `studio/demether.res`, kıyafet `outfits/demether-gotik.res`, saç `outfits/demether-hair.res`; üretici `tools/character/import_demether.gd`.
- Yüzü baran beğenmedi, sonra sıfırdan yapılacak: `import_demether.gd -- model.glb yeni_bas.glb`. Boyun dikişi aynı kalmalı.
- Denenen: Godot 4.8'de `wardrobe`, `party`, `outfit` testleri; yürüme, koşma, üç vuruşluk kombo ve dua görüntüsü; rota sahnesi. Tam test takımı çalıştırılmadı, Windows derlemesi yapılmadı.
- Bekleyen: yeni yüz; koşu ve derin hamlede baldırın etekten çıkması; topuklu 1,96 m hali.
