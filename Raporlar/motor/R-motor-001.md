# R-motor-001 · Düşman görüş sorgusu ve telafi adımı sınırı
- Görev ve tarih — Proje sahibinin doğrudan görevi (teknik denetim K1 ve K2), 30 Aralık 2026.
- Sonuç — Tamamlandı, main'e birleştirildi. [build-22](https://github.com/bsezgin3547-coder/sacred-grace/releases/tag/build-22) yayında, Windows iş akışı geçti.
- PR — [#25](https://github.com/bsezgin3547-coder/sacred-grace/pull/25) görüş sorgusu, [#26](https://github.com/bsezgin3547-coder/sacred-grace/pull/26) telafi sınırı. Main: `c306fa0`.
- Ölçüm — Demo haritasında oyun adımı 40 düşman / 44 birimde 9,1 → 1,1 ms, 76 düşman / 80 birimde 18,1 → 2,1 ms. Arena aynı kaldı (80 birimde 1,5 → 1,6 ms).
- Teknik karar — Sorgu yalnız geçtiği 8 m'lik bölgelerin duvarlarına bakar; yanıtlar eskisiyle aynı. Hedef yük için önbellek ve ek seyreltme gerekmedi. Telafi sınırı 8 → 3: 20 FPS'e kadar tam oyun hızı, altında kilitlenme yerine yavaşlama.
- Yeniden ölçmek için — `godot --headless --script tools/bench/demo_bench.gd -- --limit=6`
- Test edilmeyenler — Ölçümler ekransız Linux'ta alındı. Gerçek Windows cihazında FPS ölçülmedi.
- Sonraki adım — Demo kampında gerçek cihaz denemesi.
