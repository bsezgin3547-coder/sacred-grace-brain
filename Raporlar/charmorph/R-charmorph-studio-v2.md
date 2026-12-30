# CharMorph Studio V2: devir notu (30 Aralık 2026)

## Nerede ne var
- Kod: `bsezgin3547-coder/sacred-grace`, dal `sg/charmorph-studio-v2`, klasör `tools/karakter-studyo`. V1: dal `sg/charmorph-studio` (PR #19). Merge yok.
- Proje hafızası: `sacred-grace-brain/Raporlar/charmorph/R-charmorph-studio-v2.md`
- İkili veri repoda YOK. Yeniden üretim:
  1. https://github.com/seenbuklee/CharMorph-Vitruvian/releases/download/v2.0.1/character.zip dosyasını açın; `VITRUVIAN` = `Vitruvian` klasörü.
  2. Python 3.11: `pip install bpy==4.5.11 "numpy<2" "scipy<1.15" pyyaml openimageio pillow`
  3. `python tex.py` (önce), `python bake.py` (post.py'yi çağırır), `python make_samples.py`
  4. Godot 4.4.1: `godot --headless --export-release Windows build/SacredGraceKarakterStudyo.exe`

## V2'de yapılanlar
- Adem elması: `Gender_Male` içindeki yaklaşık 7 mm çıkıntı ayrıldı; `Neck_AdamsApple` -0.4..1.2.
- Morf taraması (ters dönen yüzey), 20 uç daraltıldı; 5 asimetri morfu; rig ağırlıkları yumuşatıldı.
- Cilt: 4K kafa dokusu, gözenek, pürüz, kırışıklık, çil, ben, kusur, kızarıklık. Makyaj (ruj, eyeliner, far, allık).
- Göz: kornea katmanı, iris boyutu, göz bebeği.
- Gardırop: GLB/glTF içe aktarma, 8 kategori, uyum ayarları, ağırlık aktarımı, morf takibi, beden gizleme.
- Işık ortamları, HDRI yükleme, kalite düzeyi, geri al, resim alma, 3 animasyon, kayıt v2 (v1 okunur).

## Doğrulanan (Linux, yazılım Vulkan)
- 4 örnek parça içe aktarıldı; kayıt/yükleme 4/4; köşe farkı ~0; v1 kaydı açıldı.
- GLB (parçalı, göz/kaş düzeltmesinden ÖNCEKİ aktarım) Blender'da açıldı: 52 kemik, 3 animasyon, 26 mimik şekli.
- Son EXE paketi portre/profil/tam boy aşamasını betik hatasız geçti.

## Kalan işler (öncelik sırasıyla)
1. Uzaktan saç soluk/sarımsı görünüyor (alpha-to-coverage + ince şerit). Mesafeye göre genişlik veya mip/alfa düzeltmesi.
2. Portrede cilt ve ışık V1'e göre düz/soluk; kontrast ve pürüz ayarı. Kaşlar soluk.
3. Son GLB aktarımını kontrol et (kornea çıkarıldı, kaş/kirpik inceltildi): göz ve kaş.
4. Windows'ta V2 hiç denenmedi: dosya pencereleri, HDRI/doku yükleme, geri al, resim alma da denenmedi.
5. main.gd içindeki `_test/_test3` ve `SG_PART` test kodunu ayır.
6. Anatomi (çene, omuz, trapez, göğüs, kalça) gözle iyileştirme; morf etkileşimleri (yalnız cinsiyet çifti sınırlandı).
7. Yeni mimikler; anatomik yaşlanma kırışıklıkları; asimetri morflarını gözle kontrol.
8. Gardırop: çizme/pantolon iç içe geçiyor (katman sırası); üçüncü taraf GLB ile deneme.
9. GLB ~124 MB, yazılım render ortamında ~150 sn: doku sıkıştırma ve boyut seçeneği.
10. Godot headless derlemede `Parameter "t" is null` uyarıları: kaynağını incele.
11. Saç assetlerini proje sahibi sağlayacak; yeni saç modeli üretilmeyecek.

## Dikkat
- Yalnız yetişkin karakter: `Age_Baby` pakete alınmaz, giysisiz seçeneği yok. Bunu koru.
- Lisans: Vitruvian CC0; göz pınarı yazar kaydı "Free"; saç kaynakları tek tek doğrulanmadı.
- GitHub token'ı sohbette açık yazıldı: iptal edilmeli, yenisi gerekli.
