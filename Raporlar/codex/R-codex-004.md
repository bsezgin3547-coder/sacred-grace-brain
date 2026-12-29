# R-codex-004 · Build 7 oynanış düzeltmeleri

[[G-codex-004]] · 29 Aralık 2026 · Codex · Şef incelemesine hazır  
[PR #9](https://github.com/bsezgin3547-coder/sacred-grace/pull/9) · sg/codex-004 · a4081bd → 8733e68 · Merge yapılmadı.

## Mermi teması

Kılıç aynı adımda hedefin arkasındaki duvara takılabiliyordu. Okçu hasarı doğrudan veriyor, büyü hazırlığı uçuş başlamadan hedefte isabet gösteriyordu. Ortak çizgi parçası kontrolü ilk geçerli gövdeyi ve duvarı sıralıyor. Ok düz gider, büyü hedef izler. Mevcut temel temas mesafeleri kılıçta 0,48 m, büyüde 0,55 m. Kutu ve MakeHuman için ortak gövde yarıçapı 0,40 m, kesit yüksekliği 0,85 m. F8 → Alanlar ile gövde, mermi hattı ve uç görülebilir. İki görünümde de aynı ok aynı noktada 6 hasar verdi. Gövde yaklaşık bir silindir, uzuv bazında isabet yok.

## Stamina

D rütbesi, F8 kapalı, sabit kukla, 60 adım/sn. 15 sn basılı tutup 3 sn bıraktım. Yalnız ücretli normal saldırıların geçici yenilenme gecikmesi data/balance.json içinde 0,20 → 0,28 sn oldu. Taban maliyeti 7, tokmak çarpanı 1,5 ve pasif 22/sn korundu. HUD gerçek oranı kullanıyordu.

| Stamina % | 5 sn | 10 sn | 15 sn | Bıraktıktan 3 sn sonra |
|---|---:|---:|---:|---:|
| Kılıç önce | 93 | 93 | 93 | 100 |
| Kılıç sonra | 81,1 | 69,2 | 57,3 | 100 |
| Balta ve tokmak önce | 88,1 | 83,1 | 74,7 | 100 |
| Balta ve tokmak sonra | 72,2 | 51,4 | 27,2 | 86,6 |

## Ekran ve teslim

Ayarlar → Pencere / Tam ekran veya F11. Linux X11 sanal ekranda ana menü, demo ve arenada F11, ayar dosyasından tekrar okuma ve 1280×720 → 1536×864 → 1280×720 geçişi doğrulandı. Web'de seçenek ve kısayol devre dışı. Windows yayın ZIP'ine VERSION.txt ile mevcut etiket ve commit eklenecek.

Godot 4.8 ile tests/build_004.gd, arena.gd ve powers.gd geçti. Hızlı tek temas, ıskalama, duvar, ok uçuşu, yansıma, sıfır stamina, yenilenme ve F8 sonsuz stamina kontrol edildi. Tek Windows export başarılı, x64 EXE ve gömülü paket sonu doğrulandı. Tam test, FPS, gerçek Windows cihazı, tarayıcı ve GitHub yayını denenmedi. Şef merge ve yayın sonrasında Windows'ta ekran geçişini ve paket sürümünü doğrulayabilir.
