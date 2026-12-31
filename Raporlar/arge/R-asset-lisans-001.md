# R-asset-lisans-001 · Asset lisans listeleri
[[Durum]] · 31 Aralık 2026

**Teslim:** [PR #69](https://github.com/bsezgin3547-coder/sacred-grace/pull/69). Listeler `docs/lisanslar/`, tek kaynak `kayitlar.json`. Yasak, Bilinmiyor, Atıf ver, Atıf gerekmez, Orijinal.

**Kural:** Yeni Yasak ve Bilinmiyor içerik yalnız `assets/gecici/` altında durur, mağaza paketi `assets/inbox/gecici-*` adını alır. Ortak dosyaya gömülmez. Oyun deposu gizli değilse push edilmez. Bu kasa herkese açıktır, buraya asset konmaz. Yeni asset ekleyen her görev kaydını `kayitlar.json` içine yazar ve `python3 tools/lisans/lisans.py yaz` çalıştırır.

**Denetim:** Windows derlemesi Yasak assette yalnız uyarır. `v` etiketi, herkese açık depo ve web yayını Yasak asset varken durur.

**Açık:** Marcus'un oyundaki saçı Yasak'ta (sayfasında "ALL CREDITS TO ZEPETO" yazıyor), yayından önce değişmeli. Miranda'nın saçı ve göz pınarı ile ruh çarkı görselleri Bilinmiyor'da. Arayüz panelini Google yapay zekâsı üretmiş (dosyada kayıtlı), Orijinal'e geçti. Oyunda atıf ekranı yok; Cinzel, CMU ve Godot metinleri orada yer almalı.
