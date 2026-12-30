# R-codex-007 · Kalabalık savaşlar ve Dark Fantasy Forest 01

30 Aralık 2026 · Doğrudan kullanıcı talebi · [PR #17](https://github.com/bsezgin3547-coder/sacred-grace/pull/17) · `sg/codex-007` · 936141c → 0d258ee → 84230af · Şef incelemesi bekleniyor. Merge ve yayın yapılmadı.

**Uygulama** — Yakın hedef ve ayrım sorguları, uzaktaki sakin birimlerin karar sıklığı, görüş kontrolü, animasyon güncelleme bütçesi, toplu model LOD, ceset havuzu ve çoklu VFX yönetimi güncellendi. Arena F8 panelinde **3B asker** seçilir, adet girilir ve **Ölç** düğmesine basılır. Windows varsayılan hedef oldu. Web yalnız elle çalışır.

**Çizimsiz ölçüm** — Godot 4.8, tohum 7, 120 adım ve iki koşu ortalaması. Süreler ms/adım.

| Düşman | Önce | Sonra | Kazanç |
|---|---:|---:|---:|
| 100 | 4,36 | 2,47 | %43 |
| 200 | 8,82 | 6,01 | %32 |
| 500, son adımda 293 aktif | 16,84 | 12,34 | %27 |
| 500, tamamı aktif | 23,42 | 17,56 | %25 |

Her koşuda oyuncunun aldığı hasar, aktif sayı ve sıra ağırlıklı konum toplamı temel sürümle eşleşti. [Test komutları ve CPU/GPU sayaçları](https://github.com/bsezgin3547-coder/sacred-grace/blob/84230af/docs/CROWD.md).

**Çevre** — [40 ayrı Godot modeli](https://github.com/bsezgin3547-coder/sacred-grace/tree/84230af/assets/forest01), 15 ortak materyal, üç özgün prosedürel PBR doku seti ve küçük vitrin. Vitrin bağımsız projede çalıştı, görüntüsü incelendi ve 40 modelde LOD doğrulandı. Çevre testi 67 dekor, hareketli zırhlı askerler ve kılıç yağmuru içeriyor. Normal 500 kişilik koşuda çizim çağrıları 2365 → 642, primitif sayısı 1555659 → 556542 ve kare süresi 1075,43 → 417,33 ms oldu. 960 × 540 llvmpipe yazılımsal çizim bu koşunun ana darboğazı.

**Kontroller** — Ana testte 261 kontrol geçti. Arena, ortak çekirdek, ileri savaş, sunum, taktik, demo, holy_vfx ve F8 havuz testi geçti. Windows x64 oyun ve Character Creator exportları hazırlandı. Gömülü paketler Linux Godot ile açıldı. Oyun paketinde F8 testi de geçti. Asker modelleri dahil edildi. Vitrin, testler ve kullanılmayan geliştirme materyalleri dışarıda. Diğer uzmanların assetleri değişmedi.

**Sınırlar** — 500 aktif askerde çizimsiz 17,56 ms, 60 FPS bütçesini aşıyor. Parçalı yürüyüş animasyonu ve sekiz uzak poz kullanıldı. Nihai iskeletli modeller, fiziksel GPU ve Windows cihazında FPS doğrulanmadı. Temel sürümde de görülen iki RefCounted kapanış uyarısı sürüyor. Windows ZIP, bağımsız orman ZIP ve iki görüntü çalışma alanında teslim edildi.
