# R-vfx-003 · Kutsal efekt seti (VFX Lab)
- Görev ve tarih — [[G-vfx-003]] · 2026-12-31
- Sonuç — bütün efektler oyunda (PR 83); Baran oynayıp düzeltme verecek
- Kod — dal `claude/project-thread-r2c3js`, [PR #64](https://github.com/bsezgin3547-coder/sacred-grace/pull/64), klasör `vfx-lab/forged_light/`

## Tamamlanan
- Baran'ın geri bildirimiyle yenilenenler: mühür (referans görseldeki heykel), kutsal ejder, Zedekiel'in eli, 3B yatay kılıç ve kılıç yağmuru, serbest yıldırım, ilahi figür saldırısı.
- Yeni: mutlak savunma, dev kutsal haç, haçlardan oluşan kutsal kale. Haçın oyundaki işlevi sonra belirlenecek.
- Önceki mühür karşılaştırma için lab menüsünde duruyor.
- Rötuş: ejder uzadı ve inceldi, Zedekiel'in eli saydamlaştı, ilahi figür saldırısı ve tacı yenilendi.
- İkinci istek turu: modüler yer izleri, günah damgası (yakın dövüş), göğe sıçrayış, kutsal binek (arka bacaksız yarım at).

## Yeni dövüş sistemi görselleri (2026-12-31, Baran oyuna bağlanmasını istedi)
- Beyaz alev (`FlameField`), şarjlı tokmak (`HolyMaul`), 6 kanat yumruğu (`SeraphFist`), esnek yatay kılıç (`SeraphSword`), sürekli yıldırım (`HolyStream`), kılıç yağmuru ölçeği (`SwordRain.scale_up`), çan (`HolyBell`).
- PR 64 birleşti. Oyun kopyası `res://forged_light/`, kaynak `vfx-lab/forged_light`; eşitleme `tools/sync_game.py`. Bağlama dövüş konusunda, `scripts/view/combat/holy_moves.gd`.
- Aynı anda 64 düşman yanabilir; bütün alevler tek MultiMesh.

## Tam bağlama (2026-12-31, Baran istedi)
- [PR #83](https://github.com/bsezgin3547-coder/sacred-grace/pull/83) birleşti: eski efektler (`scenes/vfx/holy`, kutu kanatlar, 2B çizgiler) silindi, yerlerine yenileri geldi.
- Yeni yetenekler: binek, ulu haç, kutsal kale, ilahi figür, mutlak savunma, göğe sıçrayış, günah damgası. Kod `scripts/view/combat/holy_skills.gd`, `holy_blades.gd`.
- Süren alan `over` ile biter; `end` yalnız yetenek toparlanmasının sonudur.
- Exe çıkarılmadı.

## Oynayış düzeltmeleri (2027-01-01, Baran'ın listesi 1, 3, 5, 6, 8, 9, 12, 13 ve Buda kalkanı)
- [PR #86](https://github.com/bsezgin3547-coder/sacred-grace/pull/86). Çan, haç ve kubbe çağrıldığı yerde kalır; oyuncu kubbeden çıkamaz.
- Ejder boss'ta durup 2,2 sn vurur (`hold`, `ram_every`, `ram`); boss ölürse yoluna devam eder.
- Yıldırım vurulan hedefe kilitlenir, 3 kol serbest. Kılıç yağmuru yükselip dalar. 6 kanat kılıcı elden uzakta. Yumruklar beş ayrı yoldan gelir.
- Yeni yetenek `pin` (Yere mıhlama) ve `pin` durumu, efekt `GroundPin`. Geçmişte ayrı bir sürümü bulunamadı, tarifle kuruldu. Yoldaş replikleri `"pin" in unit.statuses` ile bağlanabilir.

## Teknik kararlar
- Yer izleri ortak `ScarField` ile parçalardan rastgele kuruluyor; iki çizim çağrısı, sınırlı iz sayısı. Bazı parçalar PR #47 decal atlasından.
- Modeller betikle üretiliyor (`tools/`), dış asset yok. Bütün figürler ortak aura malzemesini kullanıyor.
- Kılıç yağmuru tek MultiMesh ile çiziliyor.

## Kontroller
- 28 seçeneğin hepsi açılıp tamamlandı.
- En yüksek çizim çağrısı 146 (göğe sıçrayış). En yüksek üçgen sayısı yaklaşık 520 bin (ilahi figür saldırısı).

## Eksik ve bilinen
- Gerçek ekran kartında FPS ölçülmedi. Yer izleri yalnız düz zeminde çalışıyor.
- Yeni yedi yeteneğin hasar, süre ve bedeli geçici.
- Windows paketi oluşturuldu, gerçek Windows'ta denenmedi.
