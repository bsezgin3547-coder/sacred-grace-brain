# R-yetenek-agaci-001 · Yetenek ağacı, tuş atama ve sade HUD
[[Durum]] · 31 Aralık 2026 · Birleştirildi, Windows denemesi bekliyor

**Teslim:** [PR #81](https://github.com/bsezgin3547-coder/sacred-grace/pull/81). Tab yetenek ağacını açar. Yeteneğe tıkla, sonra tuşa bas ya da yuvaya tıkla. 12 tuş: 1-5, Q, E, R, T, V, X, Z.

**Yapı:** `Loadout` (atamalar, ayar dosyasında), `SkillBook` (ad, ikon, bedel, durum, kullanım), `SkillScreen`. Yeni yetenek: `powers.json` + `skills_tree.json` düğümü + `assets/icons/<kimlik>.png` + `skill_`/`about_` metinleri.

**HUD:** Tuş listesi, güç adları, bölüm ve saat kalktı. C ekranında yalnız ruh çarkı var.

**Eksik:** Bütün yetenekler açık; puanla ya da hikâyeyle açma tasarlanmadı. Ekran oyun koluyla gezilmez. Gerçek ekran kartında denenmedi. Test: `tests/skill_screen.gd`.
