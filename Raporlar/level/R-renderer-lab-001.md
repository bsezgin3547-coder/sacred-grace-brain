# R-renderer-lab-001 · Tek tıkla Windows çizici ölçümü (U7)

- **Biten:** Compatibility ve Forward+ aynı pakette arka arkaya ölçülüyor, tek `cizici-olcumu.txt` çıkıyor. [PR #45](https://github.com/bsezgin3547-coder/sacred-grace/pull/45), kaynak `labs/renderer/`.
- **Kapsam:** arazi, T-Çizici yükü (3.000 obje, 60 iz, 12 meşale, 80 birim), ışık sahneleri, atmosfer, 40 ve 80 birimlik savaş, paketli iki bölge, 20 bölge geçişi (T-Yükleme). Arazi, savaş ve yükleme için ayrı ölçüm gerekmez.
- **Paket:** proje dosyalarında `level-design/07-cizici-olcumu/CiziciOlcumu-Windows.zip`.
- **Bekleyen:** Baran'ın bilgisayarındaki ölçüm. Çizici kararı ve bölüm 11 bütçeleri o dosyayla kesinleşir. `project.godot` değişmedi.
- **Denendi:** ekran kartsız Windows'ta exe açıldı, savaş satırı iki çizicide ölçüldü ve dosya yazıldı. Bütün satırlar gerçek ekran kartında henüz çalışmadı.
- **Karar kuralı:** Forward+ bütün karar satırlarında %99 karede 16,67 ms altındaysa ya da Compatibility'den yavaş değilse seçilir. Son karar dosya okununca verilir.
- **Bulunan hata:** atmosferin ateş gölgesi Compatibility'de desteklenmeyen kip kullanıyordu, `flame.gd` içinde düzeltildi.
