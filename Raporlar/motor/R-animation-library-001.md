# R-animation-library-001 · İnsan animasyon kütüphanesi
[[Durum]] · 31 Aralık 2026 · Birleştirildi, görsel onay ve Windows denemesi bekliyor

**Teslim:** [PR #48](https://github.com/bsezgin3547-coder/sacred-grace/pull/48). Ortak iskelette 132 klip: hareket 37, savaş 27, darbe/düşme 22, günlük 29, konuşma jesti 17. Kullanım: `tools/animation/README.md`, liste: `tools/animation/KLIPLER.md`.

**Kararlar:** Quaternius ve KayKit (CC0) ile CMU mocap (ticari kullanıma açık) aktarıldı, eksikler projede üretildi. Klipler yerinde oynar; yolu `speed` ve `travel` metası söyler. `MotionLibrary` klipleri herhangi bir gövdeye bağlar. Silah ekseni sağ elin yerel +X'i.

**Oyunda değişen:** Tepki sistemi yer tutucu yerine bu darbe, düşme ve ölüm kliplerini oynatır. Diğer dört kategori oyuna bağlı değil.

**Eksik:** Yürüme, saldırı ve günlük kliplerin oyuna bağlanması ayrı iş. Diyalog jestleri için `face.player` bağlanmalı. Büyük hamlelerde yol verilmezse ayak kayar. Windows, gerçek ekran kartı ve Stüdyo gövdeleri (Miranda) denenmedi.
