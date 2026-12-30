# G-charmorph-002 · Miranda — doğrudan karakter üretimi
30 Aralık 2026 · Atandı · Dal: sg/charmorph-002
## Amaç
Bağımsız CharMorph editörü geliştirmeyi durdur; eski PR #15 (001) beklemede, birleştirme yok. Bunun yerine ana kadro için doğrudan asset üretim yöntemini Miranda üzerinde doğrula. Kullanıcı Blender öğrenmeyecek veya kurmayacak.
## Kaynak ve sanat yönü
- CharMorph Vitruvian: https://github.com/seenbuklee/CharMorph-Vitruvian ve https://github.com/Upliner/CharMorph-Vitruvian
- Godot'a aktarım araştırması: https://github.com/ibrews/VitruvianGodot
- Görsel referans: Dune filmlerinde Rebecca Ferguson'un canlandırdığı Lady Jessica'nın yüzü ve olgun, zarif, ciddi, asil ifadesi; Miranda'nın özgün kimliğine uyarlanmalı. Film kostümü/karakter tasarımını birebir kopyalama. Kullanıcının yüklediği referanslar öncelikli. Mevcut GDD'de Miranda'ya ait kesinleşmiş nitelikler korunur.
## Aşama 1 — kalite onayı
Lisansı doğrulanmış güncel Vitruvian tabanı; gerçek cilt dokuları, normal/roughness, göz, kirpik, kaş ve kaliteli saç. Düz renk Antonia veya yer tutucu kabul edilmez. Referansa yaklaşan özgün yüz ve vücut oluştur. Ön, 3/4, profil ve tam vücut görselleri; yakın plan ve gerçek zamanlı Godot örneği. Kullanıcıya göster, görünüşü onaylat. Önce yüz ve saç; kıyafet ve zırh tasarımı kesin değilse doğrudan sorma ya da öneri sun; film kıyafeti kopyalama.
## Aşama 2 — kullanıcı onayından sonra
Temiz, oyun için optimize edilmiş rigli GLB; materyaller, saç, yüz mimikleri, eklem deformasyonu; idle/yürüme gibi kısa animasyonla deformasyon ve Godot import testi. Gerekirse yüksek ayrıntılı kaynak ile oyun sürümünü ayrı tut. Orijinal kıyafet tasarımını doğrula; kullanıcı onayı olmadan nihai kıyafet uydurma. Derleme/kurulum Blender gerektirmesin. Windows masaüstü hedefi.
## Sınırlar
Yeni karakter editörü yazma. Mevcut MakeHuman, launcher, savaş ve ana oyun sahnelerini değiştirme. Gerekirse ayrı karakter önizleme sahnesi. Lisansları ve kaynakları kaydet; büyük assetlerde LFS kurallarına uy. Dışarıdan temin edilen assetlerin haklarını doğrula.
## Rapor
Raporlar/charmorph/R-charmorph-002.md; renderlar, kaynak/lisanslar, model ölçüleri, rig ve aktarım durumu, eksikler. Görsel onayı bekle; sonra PR aç; merge etme.