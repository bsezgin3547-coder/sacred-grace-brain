# R-level-002 · Özgün zemin materyal kütüphanesi 01
- **Görev ve tarih** — [[G-level-002]] · 30 Aralık 2026 · Bölge tasarımı
- **Sonuç** — İncelemeye hazır.
- **Değişen dosyalar ve PR** — [PR #16](https://github.com/bsezgin3547-coder/sacred-grace/pull/16) · sg/level-002 · b3ea9e5. `assets/materials/ground/`, `docs/ZEMIN_MATERYALLERI.md`, `docs/materials/`, `tools/materials/build_ground.py`. Merge edilmedi.

## Liste ve ölçek
| Aile | A / B | Döşeme boyu |
|---|---|---|
| city_cobble | yuvarlak parke / sıralı kaldırım taşı | 2,5 / 3 m |
| indoor_stone | kare karo / iki tonlu çapraz karo | 2 m |
| indoor_wood | uzun tahta / balıksırtı | 2 m |
| village_mud | çamurda taş / toprak, saman | 3 m |
| forest_floor | yaprak, dal / yosun, kök, çimen | 2 m |
| dirt_road | tekerlek izi / çakıl | 4 / 3 m |

Her biri 1K BaseColor, normal, ORM (AO + roughness), height ve `.tres`. Ölçek dünya triplanar ile metre bazlı.

## Örnek görsel
- [Godot önizlemesi](https://github.com/bsezgin3547-coder/sacred-grace/blob/sg/level-002/docs/materials/onizleme_godot.webp)
- [Temas sayfası, 2×2 tekrarlarla](https://github.com/bsezgin3547-coder/sacred-grace/blob/sg/level-002/docs/materials/temas_sayfasi.webp)

## Kabul ölçütü → test → sonuç
- Altı aile, ikişer farklı desen → temas sayfası → tamam.
- Dikişsizlik → periyodik üretim, betikte kenar/iç komşu farkı ölçümü (0,34–1,02; 1 civarı ve altı dikiş yok) ve 2×2 görsel kontrol → geçti.
- Godot'da kullanılabilirlik → 4.8 headless içe aktarma, önizleme sahnesi (Linux, yazılımsal OpenGL) → yüklendi ve çizildi.
- Mevcut oyun → `tests/run_tests.gd` → 0 başarısız. Diğer testler çalıştırılmadı; mevcut oyun dosyası değişmedi.
- Lisans → tamamı betikle sıfırdan üretildi, dış asset yok.
- Hafif önizleme → Cycles veya harita renderı yok.

## Proje sahibi nasıl dener?
Hızlı bakış için yukarıdaki iki görsel. Projede `assets/materials/ground/preview.tscn` sahnesi.

## Eksikler, bilinen sorunlar
- Windows export, gerçek ekran kartı ve FPS denenmedi.
- Sanat yönü uyumu yalnız GDD metnine ve gözle kontrole dayanır; köy/kilise görselleriyle yan yana karşılaştırılmadı.
- Kodla üretildiği için fotogerçekçi tarama kalitesinde değil (GDD'deki Witcher 3 hedefinin altında). En zayıfı village_mud_a: taş kenarları pürüzlü, lekeli okunuyor.
- Uzaktan orman ve çakıl dokularında ayrıntı tek tona yaklaşıyor. 2–4 m'de tekrar, geniş alanda fark edilebilir; A/B karışımı veya decal gerekebilir.
- dirt_road_a yönlüdür (dünya Z ekseni).
- **Paket boyutu:** export `all_resources`; içe aktarılmış dokular yaklaşık 42 MB (8,4 MB kullanılmayan height). Merge web yayınını da büyütür. `export_presets.cfg` görev kapsamı dışında olduğu için değiştirilmedi.
- Dokular WebP olduğu için Git LFS'e girmiyor, düz git'te (yaklaşık 15 MB).

## GDD önerisi ve sonraki adım
Şef: merge öncesi, haritaya bağlanana kadar bu dizini export dışı bırakma kararını versin. Sonraki paket: duvar materyalleri veya zemin decal'leri (birikinti, yaprak, moloz).
