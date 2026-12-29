# R-codex-006 · Windows ve Web ortak test hatası

G-codex-006 · [PR #14](https://github.com/bsezgin3547-coder/sacred-grace/pull/14) · sg/codex-006 · dc8eb9e → 262e016 · Şef incelemesi bekleniyor.

**Neden** — 40 sabit tohumla tekrarlanan _test_world senaryosunda 23 ve 28 ile oyuncu kritik vuruş yapıp düşmanı 1,29 saniyede öldürdü. Düşman ilk vuruşunu yapamadı. Oyuncu iksiri aldı ancak 100/100 candayken drink_potion() kullanımı reddetti. İki hata da aynı zamanlama varsayımından doğdu.

**Düzeltme** — Yalnız tests/run_tests.gd değişti. Oyuncunun saldırısından önce 1,5 saniye daha simülasyon çalışıyor. Test hem yakındaki düşmanın isabetini hem oyuncunun can kaybını doğruluyor. İksir kontrolü değişmedi. Hiçbir test kapatılmadı. Oyun mantığı ve VFX korundu.

**Sonuç** — Godot 4.8 ile aynı 40 tohum, 221 ortak kontrol ve 20/40 birimlik holy_vfx testi geçti. Windows x64 ve Web oyun exportları Linux'ta 0 koduyla tamamlandı. EXE, gömülü paket, WASM ve PCK imzaları kontrol edildi. Windows cihazı, tarayıcı ve GitHub Actions yayın akışı denenmedi. Merge yapılmadı.
