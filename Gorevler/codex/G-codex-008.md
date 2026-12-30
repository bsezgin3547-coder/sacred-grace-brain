# G-codex-008 · Oyun içi görünüm, yoldaş etkileşimi ve bağlantılı dünya
30 Aralık 2026 · Atandı · Codex · Dal: sg/codex-008

## Amaç ve kaynak
Mevcut Windows prototipinin üzerine oyuncu/yoldaş görünüm sistemi, diyalogla açılan özelleştirme ve köy–orman–zindan bağlantılı dolaşım ekle. GDD/24-Demo.md, GDD/Dunya.md, GDD/Iliskiler.md ve gerektiğinde ilgili kayıt/arayüz notları. Yeni hikâye veya GDD kararı üretme. Mevcut sistemleri incele ve yeniden kullan.

## A · Görünüm ve giydirme
- Marcus ve üç demo yoldaş (Miranda, Isolde, Demeter/Demether mevcut kod adını koru) için ayrı görünüm kayıtları.
- Saç, sakal (uygunsa), üst/alt giysi veya tam kıyafet, ayakkabı, zırh/aksesuar slotları. Veri güdümlü katalog: asset yolu, kimlik, slot, uyumlu gövde/rig, varsayılan materyal ve gerekli bind/offset metadata. Aynı sistem oyuncu ve yoldaşlarda.
- Ana karakterde envanter/karakter ekranından görünüm paneli. Her yoldaşla savaş dışında konuş; "Görünümünü değiştirelim" seçeneğiyle sağ yanda panel açılır. Seçili yoldaşın 3B önizlemesi, kategori, mevcut/alternatif seçenek, renk varsa, döndürme, uygula/iptal/varsayılana dön. Diyalog kamera düzeni korunur; panel kapanınca normal oyuna dön.
- Saçı kafaya bağla, rig uyumlu kıyafetleri aynı iskelet üzerinde animate et; desteklenen gövde gizleme maskesi, slot çakışmalarını çöz. Aktif sahnedeki model anında güncellenir; karakter iskeleti, animasyonu, hitbox, istatistik, AI ve kimlik bozulmaz. Görsel slot ekipman istatistiğinden ayrı; nihai ekonomi/kilit koşulları tasarım kararına bırakılır. Uyumlu olmayan asseti sessizce takma; anlaşılır hata/fallback.
- Mevcut kullanılabilir lisanslı assetlerle her uygun kategori için mümkün olan en az iki seçenek veya özgün sade test parçaları; gerçek saç/kıyafet üretimi kapsam dışı. CharMorph uzmanının gelecekte sağlayacağı rigli GLB/assetler için belgelenmiş katalog örneği, gövde uyum sözleşmesi ve veri ekleme yolu. CharMorph/MakeHuman editörü veya özel ana karakter modellerine dokunma; her harici modelin otomatik uyacağını iddia etme.
- Görünüm kayıt/yükleme, eski save uyumu, alan değişimi, yoldaş çıkarıp tekrar ekleme; karakter ve yoldaşlar ayrı saklanır. F8 ile test görünümü değiştirme kolaylığı mevcut paneli bozmadan.

## B · Bağlantılı yarı açık dünya prototipi
- Mevcut demo köy, orman, arena ve zindan sahnelerini kullan; yürüyerek köy–orman bağlantısı, zindan girişi/çıkışı ve geri dönüş. Arena ana menüden bağımsız kalır; mümkünse köyden eğitim alanına da erişim.
- Bölge/bağlantı verisi, spawn/çıkış noktaları, oyuncu ve yoldaşların birlikte geçişi; sahne yükleme, geri dönüş, yanlış konum ve tekrar spawn sorunlarını önle. Tek büyük harita zorunlu değil: modüler bölge yaklaşımı ve oynanabilir küçük örnek.
- Önceden birleştirilmiş zemin, orman ve Vesper parçalarıyla okunabilir geçici yollar/dekorlar. Final level design veya yeni sanat üretimi yok. Çarpışma ve navigasyon, kamera/occlusion, yoldaşların dar geçitlerde toparlanması.
- GDD ile uyumlu dünya haritası/minimap: konum, keşfedilen bölge, bağlantılar ve hedef işareti; hızlı seyahat/teleport ekleme. GDD'deki Grim/araba ile fiziksel yolculuk için mevcut sistem varsa kullan; yoksa küçük demo güzergâhı, hedef seçimi/başlat/durdur ve yoldaşların güvenli biniş/iniş prototipi veya somut teknik sınırı raporla.
- Mevcut gün/gece, kamp/han ve kayıt altyapısını kullan; yalnız eksik bağlantıları tamamla. Basit test NPC etkileşimi ve bir tekrar kullanılabilir bölge olayı (ör. yol pususu) ile köy–orman–zindan–köye dönüş döngüsünü göster. Mevcut düşman/AI kullan; boss/mob uzmanının modellerini veya davranış dosyalarını değiştirme. F8 tüm oynanabilir bölgelerde çalışmaya devam etsin.

## Sınırlar ve kabul
- Öncelik A; B için çalışan küçük demo akışı, devasa açık dünya veya nihai harita yok. Ciddi engel çıkarsa A ve tamamlanan B kısmını teslim et, eksikleri açık yaz.
- İzinli: oyun görünüm/asset katalog & bağlama, etkileşim/diyalog UI, save, bölge geçişleri, navigasyon ve demo sahneleri; gerekli hedefli testler. Kapsam dışı: editörler, yeni VFX/SFX, düşman/boss üretimi, nihai sanat, GDD/hikâye değişikliği, geniş motor refactor. Ortak dosya gerekiyorsa minimal değişiklik, eşzamanlı uzmanların çalışmasıyla çakışma riskini bildir.
- Hedefli doğrulama: Marcus + her yoldaşta slot değiştirme ve iptal, rigli yürüyüş/saldırı, save/reload ve alan geçişinde görünüm korunması; köy–orman–zindan–köy döngüsü, yoldaş geçişi, F8 ve Windows export. Tam test matrisini tekrar tekrar çalıştırma; gerçek GPU/FPS testini doğrulanmadıysa belirt.
- Ayrı PR aç, merge etme. Raporlar/codex/R-codex-008.md ve Ekip/Rol-codex.md güncellensin. Ekran görüntüsü/ kısa kayıt, çalıştırma ve test adımları, sınırlamalar ve yeni asset ekleme örneği. Windows masaüstü; web kapsam dışı.

## Şef kabulü — 30 Aralık 2026
Prototip kabul edildi. [PR #20](https://github.com/bsezgin3547-coder/sacred-grace/pull/20) main merge `8b0870e`; [[R-codex-008]]. Rapor ve değişen dosya kapsamı kontrol edildi; bağımsız test, gerçek Windows cihazı ve nihai GLB uyumu bekliyor.
