# R-region-tools-001 · Editör düğmeleri (U12)
[[Durum]] · 31 Aralık 2026 · Birleştirildi

**Teslim:** [PR #54](https://github.com/bsezgin3547-coder/sacred-grace/pull/54). Godot editöründe **Bölge** paneli: Pişir, Denetle, Göster, Oyna. Kullanım kod deposunda `addons/region_check/README.md`.

**Denendi:** Linux'ta gerçek editörde dört düğme, tür seçimi, geri alma, eksik Python. Hedefli testler geçti.

**Pişirme değişti:** ProtonScatter serpmesi beklenip toplu çizime katılıyor. Önceden serpilen bitkiler pakete girmiyordu.

**Yerleştirme eklentileri (Godot 4.8):** Asset Placer 1.7.4 ve ProtonScatter 4.2.0 çalışıyor, ikisi de MIT. Depoya eklenmedi. ProtonScatter kurulursa `demos/` klasörü silinmeli, içindeki `.blend` dosyası editör taramasını durduruyor.

**Eksik:** Windows editöründe ve Python paketlerini kuran düğmede deneme yok. Terrain3D'li sahnede denenmedi.
