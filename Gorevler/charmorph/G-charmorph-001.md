# G-charmorph-001 · Bağımsız ana karakter üretim aracı
30 Aralık 2026 · Atandı · Rol: charmorph · Dal: sg/charmorph-001
## Amaç
Marcus, Miranda, Isolde ve Demeter için CharMorph tabanlı, MakeHuman'dan bağımsız Windows üretim aracı pilotu. Kaynak: https://github.com/Upliner/CharMorph ve ilgili lisanslar. MakeHuman görev geçmişini okuma; eski editörü değiştirme.
## Teslim
- Uyumlu Blender/CharMorph sürümünü seç, kurulum bağımlılıklarını sabitle; mümkünse ayrı, tek tıkta açılan Windows giriş noktası (dedike Blender çalışma alanı/arka uç kabul). Mevcut MakeHuman veya oyunun main sahnesi açılmamalı; ayrı süreç ve bağımsız giriş noktası.
- Yasal olarak kullanılabilir karakter tabanını ve veri/texture lisansını ayrı doğrula. AGPL veri/modeli kapalı dağıtıma uygunmuş gibi sunma; uygun taban bulamazsan raporla.
- İlk pilot Miranda: yüz/vücut morfları, cilt/göz, saç seçenekleri, kayıt ve yeniden açma. Rig ve GLB dışa aktarım örneği; oyunda zorunlu entegrasyon yok.
- Kullanıcıya basit açma talimatı ve gerçek arayüz görüntüsü; Windows'ta denenmediyse belirt.
## Sınırlar
Yalnız yeni bağımsız araç dizini ve belgeleri. MakeHuman, Godot ana sahnesi, savaş, CI ve mevcut launcher koduna dokunma; üçüncü parti büyük ikilileri depoya gereksiz ekleme. Web hedefi yok. Sonraki launcher bağlantısı ayrı aşamada.
## Rapor
Raporlar/charmorph/R-charmorph-001.md; kurulum, lisans, GLB/rig sonucu, dal/commit, eksikler. PR aç; merge etme.