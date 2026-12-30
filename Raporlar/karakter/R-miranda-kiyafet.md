# R · Miranda gotik rahibe kıyafeti V1.1
30 Aralık 2026 · Birleştirildi · [PR #31](https://github.com/bsezgin3547-coder/sacred-grace/pull/31)

**Tamamlanan:** Görsel onaylı tasarım, sekiz bağımsız parça. Oyunda F8 → Gotik rahibe ile tamamı ya da parça parça giyilir. Korse matlaştırıldı, çizme topuğu ayağı izler, etek bacak açısını izleyen düzeltmelerle açılır, yırtmaçtaki siyah noktalar giderildi. Asset Mağazası kaydı: `assets/inbox/miranda-gothic-nun`.

**Karar:** Gelecek kıyafetler aynı yolu kullanır: parça GLB'leri + `outfit_preset.json` → `tools/character/import_outfit.gd` → `Outfit`. Yalnız Karakter Stüdyo gövdesine oturur.

**Eksik / bilinen:** Oyunda koşu ve dash klibi yok, sabit pozlarla denendi. Tam kombin 90 bin üçgen, LOD yok. Etek astarında küçük ışık izi kalabilir. Windows ve gerçek GPU denenmedi. Kayıtlı görünüm değişmedi; ana karaktere kalıcı bağlama ayrı karar.

Kullanım: kod deposunda `docs/ISKELET.md`.
