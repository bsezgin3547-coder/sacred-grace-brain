# G-level-002 · Özgün zemin materyal kütüphanesi 01
30 Aralık 2026 · Atandı · Rol: level · Dal: sg/level-002
## Amaç
Tam harita tasarımı yok; uzun vadeli yeniden kullanılabilir asset havuzunun ilk paketi. Mevcut köy/kilise sanat yönüyle tutarlı, kirli ve yaşanmış gotik ortaçağ.
## Teslim
- Altı dikişsiz PBR zemin ailesi: şehir taş döşemesi, bina içi taş/karo, bina içi eski ahşap, köyde çamurlu taş/toprak, orman zemini (yaprak/kök/çimen), toprak yol (iz ve çakıl). Her ailede mümkünse 2 belirgin varyasyon.
- BaseColor, normal, roughness, gerektiğinde height/AO; 1K varsayılan, gerekliyse 2K; metre bazlı doğru UV ölçeği. Yalnız renk değiştirip kopyalama; kenar kırıkları, yaşlanma, çatlaklar, farklı desenler; izometrik mesafede okunabilir detay. Dikiş/tekrar artefaktı olmamalı.
- Ayrı, isimlendirilmiş dosyalar; Godot'da kullanılabilir materyal kaynakları ve küçük önizleme sahnesi/kontak sayfası. Kaynak/lisans kaydı.
- CPU render darboğazını önle: kısa düşük çözünürlüklü önizlemeler, tek temas sayfası, ağır Cycles render veya bütün harita renderı yok; önce materyalleri teslim et. Mevcut paketi değiştirme.
## Sınırlar
Yalnız yeni çevre materyal/asset dizini, önizleme sahnesi ve ilgili belge; oyun haritası, navigation, savaş ve diğer görevler kapsam dışı. Windows hedefi.
## Rapor
Raporlar/level/R-level-002.md; liste, örnek görsel, ölçek, dosyalar, lisans, eksikler. PR aç; merge etme.
## Şef incelemesi
30 Aralık 2026: R-level-002 ve PR #16 dosya kapsamı incelendi. 12 materyal, hedefli test 0 başarısız, özgün prosedürel üretim; Windows/FPS ve görsel kabul ayrı. Prototip kabul, merge 936141c. Paket boyutu artışı bu aşamada kabul; kullanılmayan geliştirme assetlerini üretim export'undan ayırma ileride. 
