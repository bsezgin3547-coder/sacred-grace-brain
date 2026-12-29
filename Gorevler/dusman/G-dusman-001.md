# G-dusman-001 · Basit yakın dövüş mobu ve elit Behemoth
30 Aralık 2026 · Atandı · Rol: dusman · Dal: sg/dusman-001
## Amaç
Kullanıcının bu sohbete yükleyeceği iki 3D modeli mevcut arenada gerçekten oynanabilir düşmanlara çevir. Normal melee mob + elit Hellforged Behemoth. Morgan (boss) bu görevde kapsam dışı; mevcut rig/animasyonuna dokunma.
## Teslim
- Dosyaları önce incele: ölçü, yön, mesh, texture, skeleton, mevcut animasyon, lisans/yayın izni. Rig yoksa oluştur, ağırlıkları ve deformasyonu düzelt; var olan kullanılabilir rig/klipleri koru. İzin doğrulanmayan dosyayı depoya veya yayına koyma; lisans/attribution kaydet.
- Normal mob: idle, yürüme, koşma (varsa), 1 temel yakın dövüş saldırısı, hit reaction, ölüm. Elit Behemoth: idle, ağır yürüyüş/koşu, iki farklı melee saldırısı (yumruk/süpürme), ağır yere vurma (belirgin hazırlık), hit reaction ve ölüm; uygun geçişler. Animasyonlar in-place; kök hareketi varsa mevcut hareket sistemiyle uyumlu hale getir.
- Mevcut düşman AI, can/hasar ve çarpışma sistemini yeniden kullan. Saldırı hasarı animasyonun temas anıyla eşleşsin; collider gövde boyutuna uysun, oyuncunun içinden geçmesin. Elit daha ağır/yavaş ve ayırt edilebilir; yeni kapsamlı boss sistemi yok.
- F8 arena panelinde ayrı seçilebilir/spawn edilebilir iki tip; placeholder diğer düşmanları koru. Model/texture ağırlığını ve gerçek performans riskini raporla. Hedefli tekli ve küçük grup testi; mümkünse gerçek görüntü/video. Windows dışında platform testi gerekmez.
## Sınırlar
Yalnız düşman modelleri/animasyonları, düşman sahneleri ve gerekli arena spawn bağlantısı; VFX/karakter editörleri/haritalar/CI değişmesin. Model dosyalarında Git LFS kurallarına uy. Morgan'ı getirme.
## Rapor
Raporlar/dusman/R-dusman-001.md; animasyon listesi, lisans, dal/commit, hedefli test ve bilinen eksikler. PR aç; merge etme.