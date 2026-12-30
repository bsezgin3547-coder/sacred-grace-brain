# G-charmorph-002 · Miranda — 3D karakter çalışması
30 Aralık 2026 · Atandı · Dal: sg/charmorph-002

## Amaç
Kullanıcının yüklediği 14 görsel referanstan yararlanarak Miranda adlı özgün, yüksek ayrıntılı 3D karakter modeli üret. Yeni karakter editörü yapma. Blender ve CharMorph yalnız kendi çalışma ortamında kullanılacak.

## Teknik kaynaklar
- https://github.com/seenbuklee/CharMorph-Vitruvian
- https://github.com/Upliner/CharMorph-Vitruvian
- https://github.com/ibrews/VitruvianGodot (materyal ve aktarım teknikleri için)
Güncel, lisansı uygun Vitruvian karakter tabanı ve yüksek kaliteli cilt/göz/saç verilerini değerlendir.

## Aşama 1 — Görsel kalite
14 referansı farklı açılardan birlikte değerlendir; yüz oranları, burun, çene, gözler, dudak, kaş, saç ve genel ifade üzerinde çalış. Özgün Miranda modeli oluştur. Gerçek cilt dokuları, normal ve roughness, iris/kornea, kirpik/kaş, kaliteli saç. Düz renk Antonia veya kaba yer tutucu kabul edilmez. Yakın plan ön, 3/4 ve profil; tam vücut renderı. Kullanıcıya görselleri gönder ve görünüş onayı al. Kıyafet kesinleşmemişse nötr kıyafet kullan.

## Aşama 2 — Onay sonrası
Rig, mimik şekilleri, eklem deformasyonu, materyaller ve saç; kaynak .blend ile rigli GLB dosyasını hazırla. Basit poz ve deformasyon testi. Lisans ve kaynakları belgeleyerek teslim et. Kullanıcı bilgisayarına Blender kurma, editör geliştirme ya da başka entegrasyon yapma.

Rapor: Raporlar/charmorph/R-charmorph-002.md. Görsel çıktı, seçilen kaynaklar, model/rig bilgileri ve eksikler. Kullanıcı onayından sonra dosya teslimi ve PR, merge etme.
