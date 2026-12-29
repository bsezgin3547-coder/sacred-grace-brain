# R-karakter-002-r2 · MakeHuman erkek model ve saç
- Görev ve tarih — [[G-karakter-002]] · 30 Aralık 2026
- Sonuç — kısmi: kod gönderildi; PR açılamadı, birleşik dalın arena testleri yerelde çalışmadı.
- Değişen dosyalar ve commit ya da PR — `sg/karakter-002`, uç `38ff983` (güncel main birleştirilmiş, çakışma yok). PR yok: token'da Pull requests izni yok. Açmak için https://github.com/bsezgin3547-coder/sacred-grace/pull/new/sg/karakter-002

## Ne yapıldı
- `male_base_v1`: aynı tarif, aynı kemik ve köşe sırası. Editörde Genel > Model. Üç erkek preseti.
- Saç: kel + 7 model (CC0 MakeHuman), saç rengi. Cilt dokusundaki boyalı saç `scalp.webp` ile silindi.
- `base` alanı olmayan eski kayıt kadın; `hair_model` olmayan kayıt kel açılır.
- A ve B aşamaları ayrı commit edilmedi.

## Kabul ölçütü → test → sonuç
| Ölçüt | Test | Sonuç |
|---|---|---|
| İki model çalışır, kadın korunur | Kadın presetleri ve varsayılanın gövde, yüz, ağırlık, eklem verisi main ile karşılaştırıldı | Aynı |
| Eski preset ve yeni erkek/saç kaydı | `tests/run_tests.gd` | Geçti (main birleşimi sonrası da) |
| 56 kemik, soketler, saçın baş morfu ve boyu izlemesi | `tests/run_tests.gd` | Geçti |
| Tüm testler | Birleştirme öncesi: run_tests, arena, arena_scene, gameplay, powers, presentation, tactics, demo_route | Geçti |
| Tüm testler, birleşik dal | run_tests, powers, demo_route, arena geçti; gameplay, tactics, presentation, arena_scene hata verdi | `courtyard.glb` yalnız LFS işaretçisi; bu ortam LFS sunucusuna erişemiyor |
| Görüntü | Editörden yazılım renderı: `docs/character/male_hair_face.jpg`, `male_body.jpg` | Gözle kontrol edildi |
| Üçgen | 56 kemik; kel 36.924, saçlı 37.974–42.276 | Kaydedildi |
| Mesh kurma süresi (bu sunucuda) | Başsız ölçüm | Saç ve cinsiyetten bağımsız yaklaşık 40–44 ms |

## Proje sahibi nasıl dener?
`sg/karakter-002` dalını al, `git lfs pull` çalıştır, `scenes/tools/character_creator.tscn` sahnesini aç. Genel > Model'den Erkek seç; Saç sekmesinden model ve renk seç; Kayıtlar'dan kaydedip yeniden aç.

## Test edilmeyenler, bilinen sorunlar ve engeller
- Gerçek GPU'da FPS, Windows exe ve tarayıcı denenmedi. CI sonucu görülemedi.
- Saçta fizik yok; uzun saç kol ve omuz hareketinde gövdeye girebilir. Tüm saç, poz ve morf birleşimleri gözle denenmedi.
- Paket boyutu (main birleşiminden önce ölçüldü): Web.pck 8,5 → 20,3 MB, CharacterCreator.pck 13,5 → 29,7 MB.
- Web ve Windows oyun export filtreleri yaşlı, asyalı ve afrikalı ciltleri dışarıda bırakıyor; bu erkekler için de geçerli. `skin_young_caucasian_male2` dışarıda değil. Filtreler değiştirilmedi.

## GDD önerisi ve sonraki adım
- Karar gerekiyor: eski kayıtlar kel açılıyor. Önceki görünümde boyalı kısa saç vardı; istenirse varsayılan “Çok kısa” yapılabilir.
- Sonraki adım: PR açılması, CI ve gerçek cihazda deneme.
