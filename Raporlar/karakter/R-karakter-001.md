# R-karakter-001 · Arenada geçici MakeHuman modeli
- Görev ve tarih — [[G-karakter-001]] · 29 Aralık 2026
- Sonuç — incelemeye hazır
- Değişen dosyalar ve commit ya da PR — [PR #7](https://github.com/bsezgin3547-coder/sacred-grace/pull/7), dal `sg/karakter-001`, commit `04b3fbf`. Merge edilmedi. `box_actor.gd`, `level_view.gd`, `combat_arena.gd` (yalnız F8 düğmesi ve görsel bağlantı), `export_presets.cfg`, örtü maskesi/shader, `tests/arena_scene.gd`, belgeler.

## Kabul ölçütü → test → sonuç
| Ölçüt | Test | Sonuç |
|---|---|---|
| Arena açılır, model görünür | `tests/arena_scene.gd` + yazılım renderlı ekran görüntüsü | Geçti |
| Kutuya dönüş, F5 sonrası seçim korunur | `tests/arena_scene.gd` | Geçti |
| Konum/yön oyuncuyu izler | Kod: saldırıda nişana, yürürken gidiş yönüne döner | Yön dönüşü gözle ve otomatik testle doğrulanmadı |
| Savaş ve hitbox değişmez | Simülasyon koduna dokunulmadı; `arena`, `arena_scene`, `gameplay`, `powers` | Geçti |
| Windows paketi | `--export-pack Windows`, paketten model kuruldu ve ana sahne açıldı | Geçti; gerçek `.exe` üretilmedi/çalıştırılmadı |
| Gereksiz büyük kaynak yok | Paket içeriği: `hires/` ve `studio.hdr` yok, kullanılmayan ciltler hariç | pck 3,8 → 8,4 MB (Web ve Windows) |

`tests/run_tests.gd`: bir çalıştırmada 2 hata verdi (ayrıntı alınamadı), sonraki 8 çalıştırmada 0 hata. Nedeni bulunamadı.

- Model — 1,65 m (A poz sınır kutusu 1,01 × 1,65 × 0,39 m), 36.924 üçgen, 56 kemik, 7 yüzey. Mesh yalnız ilk açılışta kurulur.
- Örtü — düz koyu üst bant ve külot; ayrı giysi mesh'i değil, cilt maskesi (`textures/cover.webp`). Karakter editöründe de görünür (web'de merge sonrası).
- Görüntü — kod deposunda `docs/character/arena_model.jpg`.

## Proje sahibi nasıl dener?
PR merge edilip Windows paketi çıktıktan sonra: Ana menü → F8 → Arena Testi → F8 → **Karakter modeli (geçici)**.

## Test edilmeyenler, bilinen sorunlar ve engeller
- Gerçek Windows cihazı, gerçek GPU FPS'i ve ilk açılıştaki takılma ölçülmedi.
- Animasyon yok: model A pozunda kayar. Rig `SkeletonProfileHumanoid` adlarıyla hazır.
- İzometrik uzaklıkta model küçük ve ince görünür; saç yok. Dash izi kutu olarak kalır.
- Oyun paketinde yalnız varsayılan cilt dokuları var; başka cilt/yaş kullanılacaksa export hariç tutma listesi güncellenmeli.
- GLB kullanılmadı; `CharacterModel` doğrudan bağlandı.

## GDD önerisi ve sonraki adım
GDD önerisi yok. Sonraki iş: yürüme/bekleme/saldırı animasyonları. `G-codex-003` aktör görsel adaptörü kurarken `BoxActor.use_model/face` bağlantısını korumalı; PR #7 önce birleştirilirse çakışma azalır.
