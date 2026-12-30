# R-codex-008 · Görünüm, yoldaş diyaloğu ve bağlantılı demo

[[G-codex-008]] · 30 Aralık 2026 · Şef incelemesine hazır · [PR #20](https://github.com/bsezgin3547-coder/sacred-grace/pull/20) · `sg/codex-008` · main `002fd5c` → `439c5b4` → `d6d9cf0`. Oyun dalı birleştirilmedi.

## Uygulama

- A · `data/wardrobe.json`, `scripts/appearance/`, Wardrobe, Progress, envanter, diyalog, önizleme ve F8. Marcus, Miranda, Isolde ve Demether için bağımsız kozmetik kayıtlar. Saç, Marcus’ta sakal, üst, alt, ayakkabı ve aksesuarlar. Kıyafetler gövde maskesiyle aynı iskelete bağlanır. Ekonomi ve ekipman istatistikleri korunur.
- B · `data/demo.json`, DemoWorld, RouteMap, Minimap, DemoLandmarks ve Windows paket filtresi. Geliş yönüne göre giriş, yoldaşların yeniden toplanması, keşif, saat, han, kamp noktası, günlük ışık döngüsü, Grim’in yolculuğu. Önceki zemin, Forest ve Vesper parçaları, pusu, mühür ve boss akışı kullanıldı. Ana menü arenası bağımsız.
- [Değişen dosyalar](https://github.com/bsezgin3547-coder/sacred-grace/pull/20/files) · [Kılavuz ve sekiz görüntü](https://github.com/bsezgin3547-coder/sacred-grace/blob/d6d9cf075b632971fa18d2fa5193843249cc3600/docs/codex-008/README.md) · [Miranda](https://github.com/bsezgin3547-coder/sacred-grace/blob/d6d9cf075b632971fa18d2fa5193843249cc3600/docs/codex-008/miranda.webp) · [Harita](https://github.com/bsezgin3547-coder/sacred-grace/blob/d6d9cf075b632971fa18d2fa5193843249cc3600/docs/codex-008/atlas.webp) · [Grim](https://github.com/bsezgin3547-coder/sacred-grace/blob/d6d9cf075b632971fa18d2fa5193843249cc3600/docs/codex-008/coach.webp) · [Orman](https://github.com/bsezgin3547-coder/sacred-grace/blob/d6d9cf075b632971fa18d2fa5193843249cc3600/docs/codex-008/forest.webp)

## Kabul kontrolleri

| Godot 4.8 kontrolü | Sonuç |
|---|---|
| `tests/wardrobe.gd` | Dört kişide slot değişimi, iptal, uygulama, yürüyüş/saldırı pozu, ortak Skin ve iskelet, eski kayıt, yükleme, alan değişimi, Isolde’yi çıkarıp ekleme, diyalog kamerası, savaş kilidi ve dört bölgede F8 geçti. Uyumlu test sahnesi kabul edildi, yanlış bağ pozu reddedildi. |
| `tests/connected_world.gd` | Hareket, araçtan inme, kampta mesafe, saat, pusuda otomatik iniş, zindana yaya giriş, geri dönüş, antrenman, güvenli grup doğuşu ve keşif kaydı geçti. |
| `tests/demo_route.gd` ve `tests/arena_scene.gd` | Pusu, mühür, boss, dönüş ve bağımsız arena kontrolleri geçti. |
| Windows x64 | Release EXE üretildi. Gömülü oyun verisi Linux Godot ile çalıştırıldı. Görünüm testi ve yazılımsal çizimde köyden ormana ekipli yolculuk geçti. ZIP bütünlüğü doğrulandı. |

## Proje sahibi nasıl dener?

1. Windows paketini çıkar, `sacred-grace.exe` aç, **Demo Rotası** seç. Marcus için **I → Görünüm**. Savaş dışında bir yoldaşa sol tıkla, **Görünümünü değiştirelim** seç. Saçı ve giysiyi değiştir, döndür, iptal et. Tekrar açıp uygula. **F6** ile kontrol noktasını yükle.
2. **M → Orman → Yola çık** seç. Yolda **M → Dur ve in** ile inip devam et. Ormandaki yeşil halkaya yaklaş ve M ile dinlen. Pusuyu temizle, zindana yürü. Miranda’yı koru, bossu yen ve altın kapıdan köye dön. Köyde F6 karşılaşmaları yeniden açar. Mavi kapıdan antrenmana gidilebilir.
3. **F8 → Görünüm** test kopyasında çalışır. F5 ile çık. Kalıcılığı normal oyunda dene.

## Yeni kıyafet

Godot’a aktarılan GLB için `data/wardrobe.json` içindeki `items` bölümüne örnek girdi ekle.

```json
"marcus_coat": {"slot":"top","label":"Marcus ceketi","asset":"res://assets/wardrobe/marcus_coat.glb","rig":"sg_humanoid56_v1","bases":["male_base_v1"],"mask":"top","bind":"skin"}
```

Örnek dosya gelecekteki teslimi gösterir. Tek skinned ArrayMesh, birim dönüşüm, dört ağırlık kanalı, hedef profilin A pozu ve 56 kemikli iskeletiyle uyumlu ters bağ matrisleri gerekir. [Uyum sözleşmesi](https://github.com/bsezgin3547-coder/sacred-grace/blob/d6d9cf075b632971fa18d2fa5193843249cc3600/docs/codex-008/README.md#katalog-ve-uyum-sözleşmesi).

## Sınırlar ve devir

Giyim ve araba geçici. Yolcular sürüşte gizlenir. Kamp ormanda tek noktada, kamp ve han 4 ve 8 saat ilerletir. Bunlar prototip değerleridir. Dış kıyafet sınaması üretilmiş sahne kullandı. Nihai CharMorph dosyası, yerel Windows çalıştırması ve fiziksel GPU/FPS doğrulanmadı. llvmpipe kullanıldı. Kapanışta iki ObjectDB örneği uyarısı devam ediyor.

CharMorph, düşman/boss modelleri, VFX ve önceki paketler değiştirilmedi. Eşzamanlı çalışmalarda World, PlayScene, LevelView ve Windows export filtresi için çakışma kontrolü önerilir. GDD değişikliği önerilmedi. Şef incelemesi ve Windows cihaz denemesi bekleniyor.
