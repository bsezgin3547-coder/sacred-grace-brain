# R-demo-moblari-001 · Astek demo mobları
1 Ocak 2027 · sacred-grace PR 96 · [[26-Astek-Demo]]

**Biten:** Üç model küçültüldü, iskelet ve kliplerle oyuna bağlandı. Arena rolleri: "Zombi", "Boynuzlu iblis", "Malgorath".

| Mob | Kimlik | Üçgen | Hareket kaynağı |
|---|---|---|---|
| Zombi | `hortlak_savasci` | 9.000 | Yürüyüş kendi USDZ dosyasından, koşu Mixamo Zombie Run |
| Boynuzlu iblis | `iblis_tank_elit` | 16.000 | Koşu Mixamo Mutant Run, gerisi kendi kliplerimiz |
| Malgorath | `iblis_tank_boss` | 25.902 | Kendi kliplerimiz |

**Malgorath'ın saldırıları:** pençe, yere vuruş, ilerleyen yarık, ateş yağmuru, halka patlaması (ikinci faz).

**Teknik:** Ağırlıkları `tools/mobs/skin.py`, hazır hareket aktarımını `tools/mobs/motion.py` yapar. Boss saldırıları `data/tactics.json` `bosses` tablosunda. Efekt: `scripts/view/combat/fel_fx.gd`.

**Eksik:** Sayılar geçici. Windows'ta ve gerçek ekran kartında denenmedi. Ses yok. Sketchfab sayfa açıklamaları okunmadı; lisans kaydı dosyaların içinden (CC BY 4.0).
