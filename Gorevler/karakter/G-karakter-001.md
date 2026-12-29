# G-karakter-001 · Mevcut MakeHuman modeli ile arena denemesi
- Sorumlu: Claude / karakter · 29 Aralık 2026
- Amaç: mevcut karakter editöründen tek kadın temel modelini (geçici görsel, nihai Marcus değil) arena oyuncusuna bağla. Saç ve giysi üretme; gerekirse sade geçici örtü kullan. Yeni model veya motor yapma.
- Dal: sg/karakter-001, güncel main. Önce docs/CHARACTER_CREATOR.md, mevcut CharacterModel/CharacterParams, scripts/ui/combat_arena.gd ve export ayarlarına bak. Sadece gerekli görsel entegrasyon, model kaynakları ve export dahil etme kurallarını değiştir; VFX Lab, savaş/AI hesapları ve GDD'ye dokunma.
- Mevcut varsayılan parametre/presetle oyunda iskeletli modeli göster, konum/yön/ölçek ve mevcut savaş hitbox'larını koru. F8 veya arena ayarında model/kutu arasında seçim, varsayılan kutu korunabilir. Yalnız oyuncu tek model; düşmanlara dağıtma. Oynanış hareketi sürsün; uygun mevcut animasyon varsa basit test, yoksa rig ve animasyon hazır bağlantıyı raporla (geçici T/A poz sınırlaması açık). Mesh'i her kare yeniden üretme.
- Oyunun Windows export'unun gereken model dosyalarını aldığını, karakter editörü büyük kaynaklarını gereksiz paketlemediğini kontrol et. GLB zorunlu değil; mevcut Godot CharacterModel doğrudan kullanılabilir. GLB gerekiyorsa shader/iskelet kaybını not et.
- Kabul: arena açılır; model görünür ve hareket/yönü oyuncuyu takip eder; kutuya dönülebilir; çarpışma/savaş değişmez; model ve rig ölçüsü/üçgen/kemik sayısı, mümkünse kısa görüntü, hedefli açılış/Windows export testi sonuçları; gerçek cihaz FPS ölçülmediyse açıkça yaz.
- Teslim: PR aç, merge etme. Raporlar/karakter/R-karakter-001.md ve Ekip/Rol-karakter.md güncelle. İzin engeli varsa dal/commit ve rapor içeriğini kullanıcıya ver. Kota için küçük görev, gereksiz GDD/kod taraması ve geniş test yok.

## Şef incelemesi
29 Aralık 2026: rapor ve PR #7 kabul; merge 076882a. Codex PR #8 sonrasında F8/model bağlantıları kaynakta mevcut. Model A pozunda, animasyon yok; yön testi ve Windows/FPS doğrulanmadı. Bir çalıştırmada 2 test hatası, sonraki 8'inde 0; nedeni belirsiz. Birleşik test bekliyor.
