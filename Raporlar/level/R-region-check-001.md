# R-region-check-001 · Bölge denetimi (U2)
[[Durum]] · 31 Aralık 2026 · Birleştirildi

**Teslim:** [PR #42](https://github.com/bsezgin3547-coder/sacred-grace/pull/42). `tools/region/check/denetle.py` ve PR'larda çalışan `Bölge denetimi` kontrolü. Kullanım kod deposunda `tools/region/check/README.md`.

**Denendi:** 009 ormanı ve zindanı reddediliyor. İki örnek şema ve gri kitin `t_dongu` sahnesi geçiyor. Eksik geçit, ulaşılamayan kamp, sandık ve hedef, eskimiş paket yakalanıyor.

**Kural:** Bölge sahnesinin kök düğümünde `tur` metası (`dis` veya `zindan`) zorunlu.

**Eksik:** Gerçek bölge olmadığı için yalnız örneklerle denendi. G1 sınırları oyuncu denemesiyle ayarlanmadı. `gorsel.scn` güncelliği denetlenmiyor. Editör düğmeleri U12'de.
