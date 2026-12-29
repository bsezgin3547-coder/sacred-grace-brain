# R-vfx-002 · Kutsal silah VFX'leri gerçek arena savaşında
- Görev ve tarih — [[G-vfx-002]] · 2026-12-29
- Sonuç — incelemeye hazır; PR'ı token açamadı (aşağıda)
- Değişen dosyalar ve commit ya da PR — kod deposu, dal `sg/vfx-002`, commit `40eeb87`. PR açma bağlantısı: https://github.com/bsezgin3547-coder/sacred-grace/pull/new/sg/vfx-002
  - Yeni: `scenes/vfx/holy/`, `tests/holy_vfx.gd`
  - Değişen: `data/presentation.json`, `scripts/view/presentation.gd`, `scripts/view/arena_overlay.gd`, `scripts/ui/combat_arena.gd`, `tests/presentation.gd`
  - `scripts/logic`, `vfx-lab`, karakter ve launcher dosyaları değişmedi.

## Kabul ölçütü → test → sonuç
- Bekleyen kılıçlar, uçuş yörüngesi, isabet temizliği → `tests/holy_vfx.gd` (uç sapması < 1 cm) → geçti
- 3 balta + tokmak, tek silah görünür, halka yarıçapı = hasar alanı → aynı test → geçti
- İptal, dash, alan sıfırlama, efekt kapalı → aynı test → geçti
- 20 / 40 birim, sürekli saldırı → düğüm sayısı sabit (105), havuz sınır içinde → geçti
- presentation, build_004, arena, powers, run_tests, gameplay, tactics, demo_route → geçti
- arena_scene → 2 hata (fare ile kukla isabeti, hikâyede test yuvası); değişiklikten önceki tabanda da vardı
- Windows export paketi yeni dosyaları içeriyor (rebase öncesi kontrol)
- VFX Lab açılıyor; yalnız zorla çıkışta RID sızıntı mesajları (rebase öncesi kontrol)

## Bilerek yapılan sunum kararları
- Geçici kutu görünürken salınım merkezi 1,7 m (kutu silahı yutuyordu); modelde 1,3 m.
- Bekleyen üç kılıç, nişan yönüne değil kameraya bakan yelpazede (yoksa üst üste biniyordu).
- İptal/dash, hasar mekaniğinde yaşamaya devam eden uçan mermiyi silmez; görsel de sürer.
- VFX açıkken geçici 2B çizgi ve halkalar gizlenir; kapalıyken geri gelir.
- Düşük kalitede parçacık sayısı azalır.

## Proje sahibi nasıl dener?
PR dalının Windows/Web yapısında arenayı aç: boşa saldır (üç kılıç bekler), uzaktaki hedefe saldır, hedefe yaklaşıp basılı tut (3 balta + tokmak), dash at.

## Test edilmeyenler, bilinen sorunlar ve engeller
- Son tabandaki taş avlu zemini görülmedi: çalışma ortamı `courtyard.glb` LFS dosyasını indiremedi. Rebase sonrası testler avlu yüklemesi yalnız yerelde geçici kapatılarak çalıştırıldı.
- Görüntüler rebase öncesi, Linux yazılım render'ı (llvmpipe) ve ızgara zeminle alındı. Windows, Web ve FPS ölçülmedi.
- CI sonucu görülmedi.
- Tokmak halkası duvarları dikkate almaz (görsel).
- PR açma: "Resource not accessible by personal access token".

## GDD önerisi ve sonraki adım
GDD önerisi yok. Sıradaki: PR'ı aç, CI'yi kontrol et, kullanıcı görsel onayı, Şef incelemesi.
