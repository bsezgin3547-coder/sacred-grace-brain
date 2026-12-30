# R-nav-grid-001 · Yürüme ızgarası ve pişirme (U1)
[[Durum]] · 30 Aralık 2026 · Birleştirildi, oyuna henüz bağlı değil

**Teslim:** [PR #29](https://github.com/bsezgin3547-coder/sacred-grace/pull/29). `NavGrid`, komut satırı pişirme aracı, T-Nav sahnesi ve testi. Biçim ve kaynak sahne kuralları kod deposunda `tools/region/bake/BICIM.md`.

**Ölçüm (bulut makinesi, başsız):** 256 m pişirme 1,0–1,3 sn (sınır 2). 80 birimde ortalama adım 2,8–3,2 ms (sınır 4), en kötü 5,9 ms. Dönük duvar, kaya, siper, teras, rampa ve merdivende görünmez engel bulunmadı.

**Eksik:** Oyuna bağlama U8'de. Mermi yeni ızgaradaki engelde o zamana kadar durmaz. Toplu çizim dosyası `gorsel.scn` üretilmiyor. Terrain3D geçici projede denendi, otomatik testi yok. Windows'ta denenmedi.
