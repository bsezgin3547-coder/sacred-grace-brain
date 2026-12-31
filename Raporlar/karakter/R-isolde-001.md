# R-isolde-001 · Isolde yüzü (sürüyor)
- Durum, 31 Aralık 2026: ciltli ve saçlı ilk hâl hazır, Baran'ın görsel onayı bekleniyor. Oyunda değişiklik yok, GLB yok.
- Yer: sacred-grace, dal `claude/project-thread-4h6wyo`, `tools/character/isolde/` (README sırayı anlatır). Görseller proje klasöründe `isolde/`.
- Baran'ın isteği: görseldeki kadar güzel olmasın, burun kemeri çıkık, hatlar sert, paralı asker havası, Ciri'ye benzemesin.
- Sıradaki adım: Baran'ın yorumuna göre yüz ve saç rötuşu (ense katmanı, dağınık teller), sonra zırh yakası, mimikler, LOD (saç 37 bin üçgen, azaltılmalı), GLB, Godot denemesi, Asset Mağazası kaydı.

## 2. görünüm turu (2026-12-31)
Burun tabanı ve dudak Miranda formundan aktarıldı, çene ve ağız daraldı, göz çevresi pembeliği giderildi, saç baştan kuruldu (hairj.py, 72k üçgen, LOD'da inecek). Baran'ın görsel onayı bekleniyor. Oyun modeli (zırh yakası, mimik, LOD, GLB, Godot) başlamadı.

## Yüz 3 (2026-12-31)
Baran 2. turdaki yüzü aşırı çirkin buldu. Yüz referanstan yeniden kuruldu: kemer hafif çıkık, makyaj az, cilt temiz, yara izleri ince. Onay bekliyor. Saç taslak halinde ve bitmedi; yüz onayından önce saça ve oyun modeline geçilmeyecek.

## Durum: beklemede (2026-12-31)
Baran: "isolde şimdilik böyle kalsın, ona sonra saç vs de eklerim". Geçerli yüz `isolde/07_yuz_3_referans_ile.jpg`, form `tools/character/isolde/isolde_form.npz`, dokular `isolde/kaynak/`. Saç açık iş. Baran'ın gönderdiği hazır saç (Sketchfab, zHairezt, CC-BY yazıyor) yalnız denendi; parça adları (IP_SCBE_F_HAIR_12) başka oyundan çıkarılmış olabileceğini düşündürüyor, kaynağı doğrulanmadı, oyuna ve herkese açık repoya konmaz. Kalan: saç, zırh yakası, mimik, LOD, GLB, Godot, Asset Mağazası. Oyuna bir şey eklenmedi.

## Oyun modeli hazır, onay bekliyor (2026-12-31)
- Baş ve gövde ortak iskelette (`sg_humanoid56_v1`), 52 mimik + 15 konuşma şekli, baş LOD0 44.922 ve LOD1 15.814 üçgen, boy 1,72 m. Godot 4.8'de açıldı; mimik, yürüyüş ve oyun kamerası görüldü. Oyuna bağlanmadı. Windows'ta denenmedi.
- Eski Isolde yalnız yer tutucu: `female_base_v1`, at kuyruğu, avcı ceketi, deri pantolon, tek omuzluk. Gerçek zırhı yok. Zırh, Baran başla demeden başlamaz.
- Tutarsızlık: GDD yakın dövüşçü paralı asker diyor, `data/arena.json` ve `tactics.gd` onu şifacı ve koruyucu olarak kullanıyor. Hancı da Isolde görünümünü kullanıyor.
- Gönderilen saç: sayfa CC-BY yazıyor, açıklama "ALL CREDITS TO ZEPETO"; lisansı Yasak sayılır. Baran geçici kullanıma karar verdi. Yalnız gizli oyun deposunda, `assets/gecici/yasak/isolde-hair/`, ayrı dosya. Yayından önce çıkarılacak.
- Marcus gövdesinde de ağız içinde oynamayan gövde yüzleri var (skin_1003 ve skin_1004); konuşurken görünebilir. Isolde'de `import_isolde.gd` içindeki `_below_face` temizliyor.

## İkinci saç denemesi (2026-12-31)
Baran'ın bulduğu "Beautiful Hair 1" (DaaGHrii, sayfada CC BY 4.0) başa oturtuldu, hacmi azaltıldı, rengi referansa yaklaştırıldı; ayrı parça, 9.708 üçgen, oyuna bağlı değil. Kökeni kanıtlanmadığı için Bilinmiyor listesinde. Baran önceki saçı seçti (isolde-hair, Yasak, yayından önce değişecek); bu saç kullanılmıyor. Bekleyen yüz kusurları: kalın kara kaş, burun kenarındaki mavi parlama, konuşurken dişler.

## Oyunda, geçici kıyafetle (2026-12-31)
- Baran'ın isteğiyle oyuna eklendi (sacred-grace PR 78). Yüz 3 ve seçtiği saç aynen kullanıldı.
- Gönderdiği dört parça (zırh, şort, etek, platform topuklu) bedene oturtuldu, yaklaşık 54.000 üçgene indirildi, zırh yıpranmış siyah yapıldı. Tek dosya: `assets/characters/outfits/isolde-gecici.res`. Hepsi geçici; Baran daha iyilerini bulacak.
- Kıyafet ve saç `data/wardrobe.json` içindeki `outfit` ve `hair_file` alanlarından bağlanır. Hancı eski görünümle ayrı profile (`innkeeper`) alındı.
- Bilinen sorunlar: diz yüksekken kısa etek önü yukarı kalkıyor. Kıyafetin LOD'u ayarlanmadı. Windows'ta denenmedi. Yüz kusurları Baran'ın kararını bekliyor.
