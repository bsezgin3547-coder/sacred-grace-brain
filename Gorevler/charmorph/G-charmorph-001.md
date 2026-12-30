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

## Şef incelemesi ve revizyon · R2
PR #15 açık, birleştirilmedi. Kullanıcı Windows'ta pilotu açınca standart Blender arayüzü ile karşılaştı; bağımsız editör beklentisini karşılamıyor. Önceki teslimde Blender çalışma alanına izin verilmişti, bu kabul koşulu şimdi netleştiriliyor.
- Mevcut CharMorph morf/rig/GLB verisini kaybetme; özel, sade bir Windows editörü arayüzü oluştur. Tam Blender arayüzü, komut satırı veya elle Blender paneline geçiş kullanıcıya gösterilmesin. Blender gerekirse yalnız arka planda veya üretim aşamasında kullanılabilir.
- Bağımsız çalıştırılabilir hedef; MakeHuman ile aynı süreçte açılmasın. 3D döndürülebilir model önizlemesi, yüz/vücut slider grupları, cilt/göz/saç, kayıt/aç ve GLB. Yüz/vücut morfları gerçek modeli değiştirmeli. Kullanıcıya Windows uygulaması/tek tık başlangıç ver.
- Önce önerilen mimariyi, performans ve lisans koşullarını ve uygulanabilirliğini açıkla. Dış görünüşü kullanıcıya göstererek ilerle; gerçek cilt dokuları/saçlar için doğrulanmış kaynaklar kullan, lisans belirsiz parçaları dağıtma. Oyunun ana sahnesi veya MakeHuman değişmesin. R2 raporunda Windows testini ve gerçek kullanıcı arayüzünü ayır.

- **Ek kabul koşulu:** Blender kullanıcı bilgisayarında arka planda dahi çalışmayacak ve kurulumu gerekmeyecek. Blender/CharMorph yalnız geliştirici ortamında çevrimdışı mesh, morf (blend shape/delta), rig ve texture hazırlığı için kullanılabilir. Bağımsız editör kendi hafif 3D motoruyla (tercihen Godot, ayrı proje/EXE) morfları canlı uygular; GLB aktarımı runtime Blender çağırmadan yapılır. Rig/morf uyumu ve gerçek performans pilotta doğrulanır.

## Görsel kalite kapısı — kullanıcı referansı Vitruvian
Antonia yer tutucu yeterli değil. Önce en güncel uyumlu Vitruvian veri paketini araştır: https://github.com/seenbuklee/CharMorph-Vitruvian ve https://github.com/Upliner/CharMorph-Vitruvian (config CC0 olarak işaretlenmiş; seçilen sürüm ve her kullanılan asseti doğrula). Godot tarafında https://github.com/ibrews/VitruvianGodot baş/skin shader ve FACS aktarımına teknik örnek olarak incele; tam vücut editörü değildir. 4K UDIM cilt dokuları, göz/kornea, normal/roughness, saç, gerçekçi yüz detaylarıyla erkek/kadın test renderı üret; aynı ışıkta mevcut MakeHuman ile kıyasla. İlgili lisanslı kaynakları ve sürümleri belirt, düz renk fallback ile yetinme. Kaliteyi kullanıcı onaylamadan yeni editör UI uygulamasına geçme. Blender kullanıcı runtime'ında yok; Godot gerçek zamanlı render kalitesini ayrı kanıtla.
