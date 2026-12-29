# R-level-001 · Arena 01 oyun içi uygulama

29 Aralık 2026 · Bölge tasarımı ve Codex · Şef incelemesi bekleniyor  
[PR #10](https://github.com/bsezgin3547-coder/sacred-grace/pull/10) · sg/level-001 · dca7bda → 40f332c

Proje sahibi ilk demo alanı için önce modüler paket ve görsel istedi. Konsept, gerçek 3B önizleme ve paket sunulduktan sonra aynı sohbette uygulamaya onay verdi. Görev doğrudan iletildi, ayrı bir görev dosyası yok.

## Uygulama

36 × 36 m savaş arenasında taş döşeme, pirinç güneş, kemer, payandalar, duvarlar, sancaklar, mangallar, kaya ve otlar yerleştirildi. Onaylanan Arena_Study.glb dosyası assets/arena/courtyard.glb olarak Git LFS ile gönderildi. 179 sabit parça 13 MultiMesh grubunda çiziliyor. 14. model mevcut eğitim kuklasının gövdesine bağlandı. İkinci bir hedef üretilmedi.

Savaş, çarpışma, navigasyon, doğma noktaları ve kamera kuralları değişmedi. Köy, orman, zindan ve köyden erişilen ayrı antrenman alanı mevcut görünümünü koruyor.

## Doğrulama

- Godot 4.8 ile tests/arena_scene.gd geçti. Menüden giriş, kuklaya fareyle isabet, F5, karakter ve kutu geçişi, F8 temizleme ve 20/40 düşman kontrolleri çalıştı.
- Linux X11 üzerinde merkez ve −Z kenarındaki kapı orta ve yüksek kaliteyle görüntülendi. Temizleme sonrası düşman görseli sayısı sıfırdı. LFS dosyası ayrı önbelleğe indirilip kaynakla birebir karşılaştırıldı.
- Görsel kontrol için ana menüden savaş arenasına gir. Merkezde güneşi ve kuklayı, −Z yönünde sancaklı kemeri incele. F8 → Temizle kuklayı kaldırır, F5 geri getirir.

## Sınırlar ve devir

Kapı dekoratif, mangal alevleri sabit geometri. Konseptteki uzak dağlar ve orman fonu bu pakette yer almıyor. Çizim yazılımsal Mesa llvmpipe ile yapıldı. Ekran görüntülerindeki anlık FPS donanım ölçümü değildir. Windows ve Web sürümü denenmedi. Ana dala birleştirme ve yayın yapılmadı.
