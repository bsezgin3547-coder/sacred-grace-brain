# R-interior-floors-001 · İç mekân zeminleri
- 31 Aralık 2026 · Proje sahibinden doğrudan atama (Görev 3). [PR #27](https://github.com/bsezgin3547-coder/sacred-grace/pull/27) main ile birleştirildi (`9110b37`). Görsel onay bekliyor, hiçbir haritaya bağlı değil.
- **Tamamlanan:** sekiz zemin ailesi, 24 m iki arena ve 44 × 44 m boss odası düzeni, yedi profilli kenar takımı, 16 iz, vitrin sahnesi. Hepsi `assets/inbox/`, üretim betikleri `tools/interior_floors/`.
- **Teknik kararlar:** aile başına kenarları uyuşan iki 8 m çeşitleme, taş başına ton veren gölgelendirici, oda başına tek mesh ve tek kutu collision. Ayarlar `assets/inbox/interior-floors/README.md` içinde; ortak çevre shader'ına taşınacak.
- **Asset Studio:** `sg/` PR'larındaki birden çok manifesti ve main'deki onay bekleyen `assets/inbox` içeriğini listeler. Yeni ZIP gerekir. main'deki içerikte karar yalnız yerelde tutulur.
- **Kontrol:** sekiz ailede dikiş denetimi, 3 Asset Studio testi, canlı depodan 12 öğe listeleme, Godot 4.8 içe aktarma ve oyun kamerasından görüntü.
- **Bekleyen:** gerçek Windows ekran kartında FPS, Windows'ta Asset Studio arayüzü ve ZIP denemesi, kullanıcı görsel onayı. Paket yaklaşık 102 MB ve LFS dışında.
