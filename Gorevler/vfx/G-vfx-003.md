# G-vfx-003 · Yeni nesil VFX tasarımı ve görsel pilot
30 Aralık 2026 · Atandı · Rol: vfx · Dal: sg/vfx-003

## Amaç
Sacred Grace'in özgün, kaliteli 3D dark fantasy / kutsal savaş efektleri için görsel üretim standardı ve yeniden kullanılabilir VFX bileşenleri. İlk aşamada VFX Lab; gerçek savaş entegrasyonu sonraki onaydan sonra.

## Araştırma
Mevcut VFX Lab ve kutsal silah efektlerini hedefli incele. Adaylar:
- https://github.com/effekseer/EffekseerForGodot4
- https://github.com/gdquest-demos/godot-4-VFX-assets (kod MIT, sanat assetleri NC-SA)
- https://github.com/reeboolabs/reeboo-stylized-vfx-free
- https://github.com/haowg/GODOT-VFX-LIBRARY (2D ağırlıklı; yalnız uygun fikirler)
Kendi araştırmanı da yap; daha uygun açık kaynak 3D VFX/texture/shader araçları bulabilirsin. Seçmeden önce lisans, Windows Godot renderer uyumu, runtime maliyeti ve görsel kaliteyi değerlendir. Tüm kütüphaneyi kopyalama; gereksiz bağımlılık ekleme. Web uyumu artık gerekmiyor.

## Teslim
1. Özgün sanat yönü: yüksek kontrastlı ama kontrollü sıcak altın/beyaz kutsal enerji; okunabilir silüet, hacim ve zamanlama, izometrik kamerada kaliteli görünüm; neon/plastik görünümden kaçın. Glow, mesh, trail, shader, particle, flipbook gibi parçaları tekrar kullanılabilir tasarla.
2. Önce görsel tasarım ve küçük pilot: mevcut Holy Sword / Floating Swords / Holy Axe / Warhammer efektlerini koruyarak ayrı alternatif örnekler oluştur. İlk pilot için bir kutsal silah izi ve bir darbe/patlama örneği yeterli; gerekirse araçlar arasında karşılaştır. Eski efektlerle kıyaslanabilir aynı kamera ve ışık.
3. Pilot sahneyi gerçekten çalıştırıp ekran görüntüsü ve mümkünse kısa GIF/video al; yalnız koda bakıp görsel onay verme. Görsel kanıt yoksa bunu açıkça raporla. Kullanıcıya tasarım alternatiflerini sun, onaydan önce ana savaş efektlerini değiştirme.
4. Tekil ve küçük grup yükü için hedefli performans kontrolü; ölçülemediğinde belirt. Windows masaüstü hedefi; mevcut renderer değişikliği gerekiyorsa ayrı öner.
5. Bulgular, seçilen yaklaşım, kaynak ve lisanslar, görsel çıktılar, eksikler ile kısa rapor.

## Sınırlar
Yeni VFX Lab kaynakları ve yeni efekt assetleri dışında oyun mekanikleri, düşman AI, modeller, haritalar, launcher/CI değişmesin. Gerekli lisansları kaydet. Kullanıcı görsel onayı öncesi mevcut savaş efektlerini değiştirme.
Rapor: Raporlar/vfx/R-vfx-003.md. Ayrı PR aç, merge etme.

## Kullanıcı geri bildirimi · devam (30 Aralık 2026)
İlk görsel çalışma olumlu bulundu; henüz push edilmedi. Aynı dalda devam et, ilk çalışmayı kaybetme. Kalite çizgisini genişleten 4 özgün VFX animasyonu tasarla: kutsal kılıç yağmuru, kutsal yıldırım, kutsal mühür (zemin alanı), kanat dash (kısa silüet ve iz). Her birinde hazırlık/ana hareket/sönümlenme belirgin, izometrik kamerada okunabilir ve süreleri ayarlanabilir olsun. Oynanış mekaniklerini değiştirme. VFX Lab'da ayrı test seçenekleri olarak göster, ekran görüntüsü ve mümkünse hareketli önizlemeyle kendin değerlendir. Mevcut ilk pilotu ve eski efektleri koru. Sonuçları aynı dalda commit/push et, rapor ve PR hazırla; ana savaş entegrasyonuna henüz geçme.

- Ek kullanıcı isteği: Zedekiel'in dev kutsal el/kol silüeti (belirme, açılma, hedefi kavrama/çekme, yere bastırma, çözülme) ve Marcus'un tam altı kanat formu (üç çift, açılış, kısa bekleme/idle, kapanış) da ayrı animasyonlu VFX Lab örnekleri olarak üretilecek. Tek kanat dash ayrı kalsın. Özgün, altın-beyaz sakral enerji, okunabilir silüet; görsel test ve hareketli önizleme. Oynanış davranışı değişmesin.
