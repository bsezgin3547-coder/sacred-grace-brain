# R-env-shader-001 · Ortak çevre shader'ı ve duvar kesme (U4)
- 31 Aralık 2026 · Üretim standardı U4. [PR #37](https://github.com/bsezgin3547-coder/sacred-grace/pull/37) main ile birleştirildi (`f50c632`). Oyun betikleri ve `project.godot` değişmedi.
- **Tamamlanan:** obje, kesilen kütle ve iç zemin sürümleri; dört bölge ayarı; hava girişi; kesme denetleyicisi; T-Kesme sahnesi. Kullanım: `assets/shaders/env/README.md`.
- **Sonuç:** Compatibility ve Forward+'ta 31/31 kontrol. 4 ve 6 m duvarın dibindeki Marcus %0'dan %80'e, düşman ve uyarı %100'e çıktı.
- **Standartta değişen:** 2,17 m'lik kalıntı gövdenin önünde 1 m'ye, yer uyarısında 0,35 m'ye iner. Sabit kalsaydı duvara yaslanan karakter görünmezdi.
- **Kural:** duvarın dönüş noktası tabanda, mesh kapalı hacim olmalı; pişirmede tek mesh yerine MultiMesh kullanılmalı.
- **Bekleyen:** gerçek ekran kartında süre, oyuna bağlama (U8), paketlerin çevrilmesi (U9). Köşe maskesi ve birikinti ayrı örnekle sınanmadı.
