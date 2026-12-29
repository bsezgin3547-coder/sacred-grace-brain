# G-vfx-001 · Holy Axe ve Warhammer — VFX Lab
- Sorumlu ve tarih — Claude / vfx · 29 Aralık 2026
- Hedef — Codex ortak savaş motoru ve ileri güçleri çalıştırırken bağımsız VFX Lab içinde Marcus'un kısa kutsal baltası ve dördüncü vuruş büyük kutsal tokmağının görsel prototiplerini hazırla. Ana oyun entegrasyonu bu işte yok.
- Durum ve bağımlılık — Tek Holy Sword ve Floating Swords laboratuvar prototipleri mevcut. Bunların mevcut tasarımı/ayarları korunur. Codex [[G-codex-002]] aktif; aynı dosyalara dokunma. Bu iş için önceki bekleme talimatı yalnız balta/tokmak açısından kalktı.
- Kaynak notlar — `GDD/Gorsel-Yon.md` (Kutsal efektler), `GDD/Yetenek.md` (Kutsal silahlar), `GDD/20-Vurus.md` (vuruş hissi). Kod [17dc4ea](https://github.com/bsezgin3547-coder/sacred-grace/commit/17dc4ea13b2a61267c5ccc99ff4a1ea9c5aae7bf), `vfx-lab/holy_sword.gd`, `holy_energy.gdshader`, `holy_glow.gdshader`, `lab.gd`, `project.godot`. Yalnız lab kaynaklarını, gerekiyorsa doğrudan referans dosyalarını oku.
- Kod dalı — `sg/vfx-001`, güncel main tabanlı. Yalnız `vfx-lab/**` değiştirilebilir (lab içi kısa doküman dahil). Ana oyun `scripts/`, `scenes/`, `data/`, export/workflow ve karakter editörü dosyalarına dokunma. Kod/GDD değişikliği gerekiyorsa rapora öneri yaz. Merge etme.

## Uygulama
1. Mevcut kutsal kılıcın altın sarısı, açık parlak merkezi, amber parçacıkları ve yarı saydam enerji dilini temel al. Kısa balta ve büyük tokmak farklı, özgün ve izometrik uzaklıktan okunur silüete sahip olsun. Balta savaşta hızlı seri saldırı, tokmak dördüncü vuruşta yukarıdan inen ağır alan darbesi. Nihai şekil onayı kullanıcıda: tasarım prototipi olarak sun.
2. Holy Axe ve Warhammer için bağımsız tekrar kullanılabilir 3D scene/mesh/shader bileşenleri oluştur. Referans kılıç shader/materyalini uygun yerlerde paylaş; mevcut kılıcın görünümünü değiştirme. Lab'da iki yeni seçeneği aç; geçici hedef üzerinde görünme, saldırı izi, vuruş ve kaybolma aşamaları, tokmakta yere vuruş halkası/dalga ve kısa parçacıklar. Balta üç ardışık kısa vuruş, tokmak ayrı gösterim veya dördüncü vuruş olarak önizlenebilir. Oyun hasarı hesaplama, AI veya ana oyun kodu yok.
3. Lab'da mevcut kamera ayarları, tekrar/oynat, ayarlanabilir boyut, renk, enerji parlaklığı, opaklık ve efekt yoğunluğu ile çalışsın; kontrol seçeneklerini gereksiz çoğaltma. Normal izometrik kamera mesafesinden ve yakın planda okunabilirlik kontrol et. Eğer gölge/glow GL Compatibility'de farklı görünüyorsa belirt; 3D geometriyi aşırı çoğaltma, CPU/GPU maliyetini düşük tut. Mevcut FPS/draw/üçgen/parçacık göstergelerini kullan; aynı kamera/donanımla kısa ölçüm ve ekran görüntüsü sun. Gerçek kullanıcı cihazında ölçülmemiş sonuçları doğrulanmış performans diye aktarma.
4. Sonraki entegrasyon için kısa sözleşme: kabza bağlantı noktası/orientasyon ve ölçek, etkilerin başlangıç/etkinlik/isabet/iptal ve temizlenme çağrıları; reset veya tekrar oynatmada düğüm/efekt birikmesin. Oyundaki gerçek saldırı süreleri Codex'ten sonra bağlanacak; lab zamanları geçici.

## Kabul ölçütleri
- [ ] VFX Lab'da kılıç ve yüzen kılıçlar korunur; Holy Axe ve Warhammer seçilir, oynatılır ve tekrar edilebilir.
- [ ] İki yeni kutsal silah aynı görsel ailede ama belirgin silüet, kısa seri ile tepeden ağır darbe ve alan etkisi tanınabilir.
- [ ] Boyut/parlaklık/yoğunluk ayarlanabilir; geçici efektler düzgün temizlenir; mevcut lab kontrolleri bozulmaz.
- [ ] Godot GL Compatibility altında çalışır; kısa görüntü/ölçüm ve deneme adımları, test edilemeyen platformlar, entegrasyon noktası raporda.
- [ ] Sadece vfx-lab dosyaları değişmiş; ana savaş motoruna müdahale yok.

## Kapsam dışı
Dev el, kanatlar, yıldırım, mühür, ejderha, telekinezi, kılıç görselini baştan yapmak, nihai animasyon/model, ana oyun/VFX bağlama, yeni motor veya render altyapısı. Bunlar sonraki görevlerde.

## Teslim
Dal push, PR aç; merge yok. `Raporlar/vfx/R-vfx-001.md` ve güncel `Ekip/Rol-vfx.md`. Şablon `Sablonlar/Rapor-Sablonu.md`. Ekran görüntüsü veya kısa video yolu, PR/commit, deneme adımı, bilinen performans sınırlaması. Kasa yazma erişimi yoksa rapor içeriğini kullanıcıya dosya yolu ile ver. Yalnız ilgili lab dosyalarına odaklan; gereksiz geniş test/tarama yok.

## Şef incelemesi
29 Aralık 2026: teslim dalı ve kaynak değişiklikleri incelendi. Sekiz dosya yalnız VFX Lab altında; kayıt [[R-vfx-001]]. PR #6 Şef tarafından açıldı. Görsel kalite, tekrar oynatma davranışı ve gerçek performans bağımsız doğrulanmadı. Kullanıcı merge kararı ve görsel onayı bekliyor; nihai kabul verilmedi.

29 Aralık 2026: kullanıcı otomatik merge talimatı uyarınca lab prototipi kabul edilip PR #6 merge edildi (7acf7cc). Nihai görsel kabul/performans ölçümü ayrı bekliyor.
