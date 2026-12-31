# R-environment-interaction-001 · Çevre etkileşimleri
[[Durum]] · [[22-Kesif]] · 31 Aralık 2026 · Birleştirildi, haritalara henüz obje konmadı

**Teslim:** [PR #43](https://github.com/bsezgin3547-coder/sacred-grace/pull/43). Açılan kapı ve sandık, kırılan fıçı, kasa ve çömlek, savrulan kova ve tabure. Tek veri tabanlı sistem, kullanım kod deposunda `docs/CEVRE_ETKILESIMI.md`. Sekiz model Asset Mağazası'nda görsel onay bekliyor.

**Teknik karar:** Kırılma fiziği üretimde bir kez hesaplanıp dokuya yazıldı, oyunda shader oynatır. Uçan parçalar duvara çarpmaz. Kapı ve engeller yürüme ızgarasını `PassageGate` ile değiştirir.

**Ölçüm (ekran kartsız Linux, 600 obje):** uyurken 0,03 ms, 42 obje birden kırılırken 0,45 ms/kare.

**Açık karar (Baran):** Fıçı, kasa ve çömlek ganimet verecek mi? Şimdilik kapalı. Mevcut haritalardaki geçici sandıklar yeni modele görsel onaydan sonra geçer.

**Eksik:** Windows'ta ve gerçek ekran kartında denenmedi. Sesler geçici. Düşman saldırıları objeleri kırmaz, alan etkili yetenekler kırar.
