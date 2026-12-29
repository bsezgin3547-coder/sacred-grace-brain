# R-codex-003 · Arena ve ilk demo altyapısı

**Görev** [[G-codex-003]] · Codex · 29 Aralık 2026  
**Sonuç** Şef incelemesine hazır. [PR #8](https://github.com/bsezgin3547-coder/sacred-grace/pull/8) · `sg/codex-003` · taban `746af3e`. Merge yapılmadı.

| Aşama | Yeni iş ve korunan sistem | Kontrol ve sonuç |
|---|---|---|
| A · c8a188c | BoxActor ve Unit korunarak veriyle sahne, socket, animasyon, ses ve efekt adaptörleri bağlandı. Powers ve World olayları görsel oynatmayı besliyor. | presentation geçti. Örnek boss kapsülü, idle, el ve eksik socket, balta efekti, iptal, kutuya dönüş ve temizleme denendi. |
| B · ec00e95 | AI saatini, grid, nav ve squad yapılarını kullanan altı rol, elit örnekleri, yoldaş taktikleri, iki fazlı boss, kilit ve kol eşlemeleri eklendi. | tactics ve powers geçti. Dua, kalkan, güç sınırı, bekle, bayılma ve dönüş, iblis yardımı, trol, boss alanı, menzilli ve yakın saldırı, ölümde kilit ve uyarı temizliği denendi. |
| C · 20f8311 | World ve PlayScene üzerinde ayrı demo kaydı, köy, antrenman, orman, zindan, dalgalar, mühür, kamera ve ekipman bağlantısı. Mevcut ticaret, görev, ganimet ve yetenek sistemleri kullanıldı. Toplu üretim, ortak zemin, slot önbelleği, culling, ceset ve efekt sınırları eklendi. | arena, arena_scene, gameplay ve demo_route geçti. Satın alma, ekipman hasarı, sandık, pusu, Miranda kaybı, ölüm, yeniden yükleme, tek ödül, üç yoldaş ve F8 kayıt izolasyonu doğrulandı. Rota testi hareketi ve düşman ölümlerini programla tetikliyor. |

## Nasıl denenir

Ana menü → Demo Rotası. Köyde alışveriş yap, I ile ekipman değiştir. Mavi işaretten antrenmana gidip dön. Altın kapıdan ormana geç, pusuyu temizle. Zindanda Miranda'yı mühürde iki dalga boyunca koru. Son odaya ilerle, bossu yen ve köye dön. F6 kontrol noktasını yükler, bitmiş rotayı köyde tekrar açar. F8 testi kayda yazılmaz. F5 ile çıkıp demoyu aç. F1–F4 takip, bekle, koru ve saldır. L hedef, K boss kilidi. [Deneme kılavuzu](https://github.com/bsezgin3547-coder/sacred-grace/blob/20f8311/docs/DEMO.md).

## Ölçüm ve paketler

Godot 4.8 Linux. Tam paket bir kez çalıştı, 221 kontrol geçti, hata yok. Hızlı sahne değişiminde açık kalan yükleme isteklerinin teslimini düzelttim. Sonrasında yalnız ilgili arena_scene tekrar çalıştı ve kapanış uyarısı çıkmadı. Köyü çizimli oturumda kontrol edip ipucunu sayaçlardan ayırdım.

| Düşman | 0 | 20 | 40 | 100 | 200 | 500 |
|---|---:|---:|---:|---:|---:|---:|
| Başsız ms/adım | 0,02 | 0,83 | 3,39 | 7,22 | 13,73 | 28,50 |
| Yoldaş ve düşman AI ms/adım | 0,01 | 0,79 | 3,19 | 6,98 | 13,52 | 28,21 |

tests/benchmark.gd, 120 sabit adım, 60 Hz. 500 düşmanda grid 501 birim tuttu. AI süresi 16,67 ms bütçesini aştı. Çizimli ölçüm ayrı yapıldı. Xvfb 1280×720, Mesa llvmpipe yazılım çizimi, FPS sınırı kapalı, VSync desteklenmedi. Boss ve kılıç yağmuru ile 60 karede 20 birim 129,88 ms / 7,70 FPS, 40 birim 182,57 ms / 5,48 FPS. Son kare 74 ve 75 çizim çağrısı. Donanım ve gerçek rig için FPS taahhüdü yok.

Web ve Windows release export çıkış kodları 0. WASM, PCK ve Windows EXE imzaları, gömülü paket sonu, iki pakette demo verileri ve üç sahne doğrulandı. VFX Lab ayrı proje olarak atlandı. Tarayıcıda, Windows'ta ve fiziksel kolda çalıştırma yapılmadı. Windows yanıt sorunu üretilemedi. Büyük üretim 24'lü gruplara ayrıldı, model bağlama tur başına ikiyle sınırlı. Tek ağır sahnenin kurulumu hâlâ ana iş parçacığında. Windows'ta odak kaybı, art arda reset ve büyük üretim ayrıca izlenmeli. Main yayın akışı değişmedi.

## Devir ve açık noktalar

Karakter dalı `04b3fbf` henüz main dışında. git merge-tree metin çakışması göstermedi. Ortak combat_arena, box_actor ve level_view bağlantıları iki dal birlikte çalıştırılarak kontrol edilmeli. Karakter uzmanının kaynaklarına, export presetlerine ve VFX Lab'a dokunulmadı.

[Asset bağlantısı](https://github.com/bsezgin3547-coder/sacred-grace/blob/20f8311/docs/ASSET_INTEGRATION.md) ve data/presentation.json üzerinden Humanoid eşleme, klip, socket, efekt ve ses bağlanabilir. Uzmanlar gerçek rig, skin, shader ve seslerle yeniden ölçmeli. Haritalar, görseller, boss kimliği, tuşlar ve denge değerleri geçici. GDD değişmedi. Sırada Şef incelemesi ve birleşik cihaz testi var.
