# R-civilian-clothing-001 · Modüler sivil kıyafet paketi
[[Durum]] · 31 Aralık 2026 · Birleştirildi, görsel onay bekliyor

**Teslim:** [PR #56](https://github.com/bsezgin3547-coder/sacred-grace/pull/56). 19 tasarım, 30 kadın/erkek kesimi, 107 renk ve kumaş varyasyonu, 8 kategori için 24 hazır kombin. Asset Mağazası'nda `civ-*` adıyla 20 kayıt. Oyundaki karakterler değişmedi.

**Kullanım:** `CivilianWardrobe.dress(model, {"shirt": 0, "vest": 2})`. Ayrıntı ve üretim sırası kod deposunda `tools/civilian_clothing/README.md`. Onaylanan parça `tools/character/import_civilian.gd` ile oyuna alınır.

**Kararlar:** Kumaş kıvrımları gerçek kumaş simülasyonundan. Beden morfları, katman payı ve renk giyerken işlenir. Miranda'nın kıyafetine dokunulmadı.

**Denendi:** Bütün kombinler standart mankende, örnek kombinler ayrıca dolgun ve kaslı bedende. Kadın kesimleri otomatik testte Miranda gövdesine takıldı. Hedefli test geçti.

**Eksik:** Erkek kesimleri gerçek bir erkek stüdyo karakterinde denenmedi (henüz yok). Kalabalık için LOD yok. Çok geniş adımda bacak arkası pelerinden görünebilir. Windows ekran kartında denenmedi.
