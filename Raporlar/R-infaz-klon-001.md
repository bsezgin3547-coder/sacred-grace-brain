# R-infaz-klon-001 · Son Hüküm ve kutsal klonlar
1 Ocak 2027 · [PR 94](https://github.com/bsezgin3547-coder/sacred-grace/pull/94) · [[Yetenek]] · [[Durum]]

- **Tamam:** infaz töreni (4,4 sn'de hüküm, 6,1 sn'de biter) ve 4 klon; kural, görüntü, ikon, yetenek ağacı, F8 "Can %10".
- **Ayarlar:** `data/powers.json` `requiem` (`threshold`, `kill_boss`, `kill_story_boss`, `power`, `beats`) ve `clones` (`seconds`, `scatter`, `lure`).
- **Müzik:** `assets/audio/requiem_symphony.ogg` konunca kendiliğinden çalar.
- **Silüetler:** `tools/vfx/requiem_sculpt.py` + `requiem_build.gd`. Marcus'un gövdesi ya da kıyafeti değişirse klon silüeti `dump` ve `shade` adımlarıyla yenilenir. Codex PR 87'nin silüetleri kullanılmadı.
- **Denenmedi:** Windows ve gerçek ekran kartında FPS. Büyük hedefte tabut görünen boya göre büyür.
