# Codex · codex
[[Protokol]] · [[Durum]]

**Kapsam** — Şefin atadığı bağımsız geliştirme ve hata düzeltmeleri

**Aktif görev** — Yok. Son numara 010.

**Gerektiğinde başvur** — [[Oyun]]

**Devir** — Arena çekirdeği ve geliştirici altyapısı main'e birleştirildi. Kullanıcı Windows denemesinden sonra ortak oynanış çekirdeği, kontroller, F8, kalabalık AI ve ileri savaş mekanikleri tek görevde atandı.

## Çalışma kaydı
29 Aralık 2026 · 001 ve 002 kabul edildi. [[G-codex-003]] · Son numara 003. `sg/codex-003` üzerinde A `c8a188c`, B `ec00e95`, C `20f8311` gönderildi. [PR #8](https://github.com/bsezgin3547-coder/sacred-grace/pull/8) birleştirildi (a4081bd). [[R-codex-003]] · 221 kontrol geçti, Web ve Windows paketleri doğrulandı. Windows çalıştırma, tarayıcı, fiziksel kol ve karakter dalıyla birleşik test bekliyor. Şef prototip teslimini kabul etti; Build 7 kullanıcı denemesi alındı. Son numara 004; sg/codex-004; mermi/hitbox, stamina ve tam ekran düzeltmeleri. [[R-codex-004]] · 8733e68 · [PR #9](https://github.com/bsezgin3547-coder/sacred-grace/pull/9) birleştirildi (dca7bda). Hedefli testler ve Windows export geçti. Şef rapor/PR özeti kabul; Build 8 yayınlandı. Son numara 005 · sg/codex-005 · [[G-codex-005]] · A cc8331d, B 79ba459, C 626d2ff. [PR #11](https://github.com/bsezgin3547-coder/sacred-grace/pull/11) açık. [[R-codex-005]] · Editör ve oyun exportları, ZIP kurulumu ve 6 hedefli test geçti. G-karakter-002 ile paylaşılan dosyada yalnız yerel hires yolu değişti. Şef incelemesi, Windows launcher EXE üretimi ve üçlü yayın cihaz kontrolü bekleniyor.

Rapor yolu `Raporlar/codex/R-codex-NNN.md`. NNN görev numarasıdır.

Şef kabulü: PR #11 main'e birleştirildi (4d732f6). Windows yayın ve kullanıcı testi bekliyor.

Son numara 006 · sg/codex-006 · 262e016 · [PR #14](https://github.com/bsezgin3547-coder/sacred-grace/pull/14) açık. [[R-codex-006]] · Düşman hasarı ve iksir kontrolleri düzeltildi. 221 kontrol, holy_vfx ve iki platformun yerel oyun exportları geçti.

30 Aralık 2026 · Son numara 007 · sg/codex-007 · 0d258ee, 84230af · [PR #17](https://github.com/bsezgin3547-coder/sacred-grace/pull/17) açık. [[R-codex-007]] · 500 aktif askerde 23,42 → 17,56 ms. F8, ormanlı test, 40 LOD sahnesi ve Windows x64 export tamamlandı. Hedef donanımda nihai karakterlerle ölçüm ve Şef incelemesi bekleniyor.

30 Aralık 2026 · Şef prototip kabulü: PR #17 main merge 136a549. Windows birleşik yayın ve kullanıcı performans testi bekliyor; yeni görev yok.

30 Aralık 2026 · G-codex-008 atandı: oyun içi saç/kıyafet, yoldaş diyalog paneli, bağlantılı demo dünyası. Dal sg/codex-008.

30 Aralık 2026 · [[R-codex-008]] · sg/codex-008 · 439c5b4 ve d6d9cf0 · [PR #20](https://github.com/bsezgin3547-coder/sacred-grace/pull/20) açık. Dört karakterin görünümü, diyalog, bağlantılı bölgeler, Grim ve Windows x64 export tamamlandı. Hedefli testler geçti. Yerel Windows/GPU denemesi ve Şef incelemesi bekleniyor.

30 Aralık 2026 · Şef prototip kabulü: PR #20 main merge 8b0870e. Windows birleşik yayın ve kullanıcı testi bekleniyor. Nihai CharMorph giysi uyumu doğrulanmadı.

30 Aralık 2026 · G-codex-009 atandı: ilk gerçek demo haritası, köy–orman–manastır–mağara. Eski Gothic paketleri kullanıcı sağlayacak. Dal sg/codex-009.

30 Aralık 2026 · [[R-codex-009]] · sg/codex-009 · 0db2896 · [PR #22](https://github.com/bsezgin3547-coder/sacred-grace/pull/22) açık. Dört alan, Gothic içe aktarımı, hedefli tur ve Windows x64 paketi teslim edildi. Windows cihaz testi ve Şef incelemesi bekleniyor.

Şef prototip kabulü: PR #22 main merge a044a69. Windows birleşik yayın, gerçek cihaz testi, görsel onay bekliyor.

30 Aralık 2026 · Kullanıcı G-codex-009 haritasını görsel/oynanış ve performans açısından reddetti. [[G-codex-010]] atandı: yalnız son harita kaldırılacak; kamera, hareket, geçiş, collider, performans raporu, geniş sade grid demo ve bağımsız Asset Studio. Dal sg/codex-010.

30 Aralık 2026 · [[R-codex-010]] · sg/codex-010 · df91514, 00b7264, a48f4d3 · [PR #23](https://github.com/bsezgin3547-coder/sacred-grace/pull/23) açık. 009 yerleşimi çıkarıldı. Kamera, hareket, onaylı geçiş, performans kaydı, geniş grid ve ayrı Asset Studio teslim edildi. Windows x64 exportları hazır. Yerel cihaz, görsel ve oynanış kabulü bekliyor. Merge Şef’e bırakıldı.

Şef prototip kabulü: PR #23 main merge 77095a0. Windows yayın, gerçek kullanıcı performans/oynanış ve Asset Studio staging/LFS doğrulaması bekliyor.
