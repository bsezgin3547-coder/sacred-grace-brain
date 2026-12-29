# R-codex-001 · Arena çekirdeği ve geliştirici altyapısı

- Görev ve tarih — [[G-codex-001]] · 29 Aralık 2026
- Sonuç — Şef incelemesine hazır. Ana dala birleştirilmedi.
- Kod — [PR #4](https://github.com/bsezgin3547-coder/sacred-grace/pull/4) · [ff5b96e](https://github.com/bsezgin3547-coder/sacred-grace/commit/ff5b96ef50a0300818d998614d93d4340744fbe6) · `sg/codex-001`. Taban `feccc2c` görevdeki sürümle aynı.
- Dosyalar — `scenes/combat_arena.tscn`, `scripts/logic/arena_world.gd`, `scripts/ui/combat_arena.gd`, `scripts/view/arena_overlay.gd`, `data/arena.json`. Ortak World, Unit, LevelView, HUD, giriş, menü, metin ve denge bağlantıları. [Kullanım ve uzman bağlantıları](https://github.com/bsezgin3547-coder/sacred-grace/blob/ff5b96ef50a0300818d998614d93d4340744fbe6/docs/ARENA.md).

## Kabul ölçütü → test → sonuç

| Ölçüt | Kanıt | Sonuç |
| --- | --- | --- |
| Menü, kayıt ayrımı, dönüş ve reset | tests/arena_scene.gd | Menüden açılış, F5, Esc, önceki ilerleme ve kayıt karşılaştırması geçti. Arena kendi World örneğini oluşturur. |
| Mermi, zincir, hedef, alan | tests/arena.gd | Uçuşta hasar yok, ilk temas tek, üç tekli balta ve dördüncü alan tokmağı, uzak geçişte zincir sıfırlama ve ölümde hedef temizliği geçti. |
| Dash ve kaynaklar | İki mantık testi dosyası | Hazırlık iptali, basılı tutarken kısa kilit, dash sırasında hasar, stamina, küre ve adrenalin geçti. Çıkmış mermi yoluna devam eder. |
| Panel ve birimler | tests/arena_scene.gd ve tests/arena.gd | 1 ve yedi prototip, 500 toplam sınırı ve grid geçti. 20/40 düşman, Marcus ve üç yoldaşla 24/44 birim, aktör sayıları ve reset geçti. Rütbe çarpanı, ölümsüzlük, kaynaklar, dönüşüm, yavaş zaman, çizimler, yoldaş ekleme/çıkarma ve kayıtlı beceri kilidi denendi. |
| Mevcut sistemler | Godot 4.8 stable GL Compatibility, tests/run_tests.gd tek koşu ve ana sahne 30 kare | 221 kontrol geçti, 0 hata. Ana sahne hatasız açıldı. |

## Deneme ve sınırlar

Ana menü → Arena Testi. Sol tuşla kuklaya saldır, sağ tuşla yaklaş, sol tuşu tut. Boşluk ile hazırlığı kes. F8 → Temizle → adet → Ekle. F5 başlangıca, Esc menüye döner.

Linux sanal ekranında Mesa llvmpipe ile betikli fare isabeti, panel, tanılama, 20/40 düşman ve üç yoldaş, reset ve dönüş denendi. Windows, web, yayın ve manuel oyun hissi ölçülmedi. 500 yalnız mantık ve grid stres sınırı. FPS garantisi yok. Erişim engeli yok.

GDD değişmedi. Geçici kimlikler, mesafeler, süreler, maliyetler ve hasar çarpanları arena verisinde. Q/E kayıtlı beceriler, R mevcut altı kanat. İleri güçler, özel AI, boss fazları ve nihai görseller sonraki uzmanlarda. Öneri olarak hedef yardımı ve hit stop değerleri gerçek animasyonlarla tekrar denenmeli. Sıradaki adım Şef incelemesi.
