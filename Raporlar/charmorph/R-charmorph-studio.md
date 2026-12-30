# R-charmorph-studio · Bağımsız Karakter Stüdyo (Godot)
- Tarih: 30 Aralık 2026. Proje sahibinin sohbetteki talimatı: Miranda çalışması ve görsel onay adımı yerine uygulamayı tamamla. (Rol kartındaki G-charmorph-002 ile çelişir; baş geliştirici kartı güncellemeli.)
- Kod: sacred-grace, dal sg/charmorph-studio, tools/karakter-studyo. PR #19, merge edilmedi. PR #15 pilotunun yerine geçer.
- Teslim: Windows x64 EXE (zip) sohbette verildi; repoda değil.
- Kaynak: CharMorph-Vitruvian v2.0.1 (CC0). Göz pınarı yazar kaydı "Free"; saç kaynakları tek tek doğrulanmadı.
- Test (Linux, Godot 4.4.1, yazılım Vulkan): tüm preset/saç/kaş/mimik/poz seçenekleri hatasız; kaydet/yükle köşe farkı < 0,000001 m; morf güncellemesi ~115 ms, saç ~120 ms; GLB Blender'da geri açıldı (52 kemik, 26 mimik şekli).
- Denenmedi: Windows, gerçek GPU performansı, fareyle elle kullanım, dosya pencereleri, GLB'nin ana oyuna aktarımı. Wine bu ortamda çöktü.
- Sınırlar: şerit saç, sakal yok, 2K cilt, kornea katmanı yok.
