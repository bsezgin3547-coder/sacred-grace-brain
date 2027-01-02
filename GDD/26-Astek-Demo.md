# 26 · Astek demo bölümü
[[Dizin]] · [[Durum]] · [[24-Demo]] · [[Dusman]]

## Baran kararları · 1 Ocak 2027
- Mevcut demo silinecek, sıfırdan bir bölüm yapılacak. Oyunun ortasından bir an, bütün ekip yanında; Demether dahil.
- Ufak bir açık alan, gerçek level design. Terk edilmiş, ormanın yuttuğu, yosunlu duvarlı Astek mimarisi. Zemin arazi sistemiyle, boss yeri kare seramik döşeme.
- Başlangıç at arabasında, oyun içi canlı sinematik, kısa diyalog. Render video yok. Ateş başı ya da doğrudan araba, ikisi de olur.
- Mob: kırmızı tenli, vücudunda dikenli sarmaşık olan düşmanlar.
- Baran'ın verdiği mob modelleri (1 Ocak 2027), oyunda hazır: zombi düz mob (`hortlak_savasci`), boynuzlu iblis elit (`iblis_tank_elit`), Malgorath boss (`iblis_tank_boss`, yeşil efektler). Can, hasar ve süreler geçici. [[R-demo-moblari-001]]
- Amaç boss'u öldürüp yeşil taşı almak. Taşın alnında olması fikir, kesin değil.
- Isolde, Miranda ve Marcus'un büyük yenilemeleri çok sonraya kaldı.

## Öneri · onay bekliyor
1. Arabada kısa konuşma, yakın plan yüzler. Yol kapanır, ekip iner.
2. İlk savaş (8–10 düşman), sonra iki yoldan biri (12–16'şar düşman), boss'tan önce büyük savaş (20–24).
3. Boss: seramik avlu, 44 × 44 m. Yenilince alnındaki yeşil taş sökülür.
4. Kapanış: ateş başında taş elden ele geçer. Ateş başı sahnesi başa değil sona.

**Üç plan:** A Tören Yolu, B Batık Tapınak (önerilen), C Teraslar. Görseller proje klasöründe `astek-demo/plan-a.jpg`, `plan-b.jpg`, `plan-c.jpg`; çizim ve ölçüm `astek-demo/planlar/planlar.py`. Kaba ölçüm standarda göre: C bütün sınırları geçiyor. B'de boss'a yol dolambaçlı (2,1; sınır 1,6), plan gereği. A'da büyük kütle 3 (sınır 4) ve 24 m açıklık %59 (sınır %60); gri kurulumda düzeltilir.

Sonraki adım: seçilen plan gri 3B kurulur, oyun kamerasından görüntü alınır, Baran boyatır, asset listesi boyalı resimden çıkar.

## 2 Ocak 2027 · Plan C seçildi
- Baran Plan C'yi (Teraslar) seçti. Gri 3B hâli kuruldu, üretimi `tools/region/astek/` içinde. Kotlar 0, 2, 4, 6 m; boss avlusu 44 × 44 m, arkasında piramit. Rota 171 m.
- Ölçüm: kamp açıklıkları 27–45 m, boss 40 m. Harita geneli 24 m açıklık %48 (sınır %60), teras duvarları böldüğü için; kamp yerleri yeterli. Oyunda denenmedi.
- Moblar: zombi, boynuzlu elit, boss Malgorath ([[R-demo-moblari-001]]).
- Gri görüntüler `astek-demo/gri/`, Baran boyatacak.

**Baran'ın modelleri** (`astek-demo/modeller/` ve proje klasörünün kökü; lisans ve atıfı Baran sonra toplu verecek)
| Model | Yer |
|---|---|
| Takvim taşı (Världskulturmuseerna, 4K) | Boss avlusunun ortası |
| Kafatası | Büyük taş kafa, boss merdivenleri |
| Monument, idol 6 | Dev anıt ve dikili taşlar |
| Tepetlacalli kutusu, kapaklı | Sandık (açık ve kapalı hâl) |
| Podium | Üst meydan |
| Yeşil taşlı yüzük | Boss'un yeşil taşı ya da ödül yüzük |
| Temple | Yalnız sütun ve kapı parçaları, uzak dekor |
| İkinci takvim taşı | Yedek, kırık duvar kabartması |
| Chacmool | Beklemede: dosyadaki lisans CC BY-NC-ND, satış ve değişiklik yasak |

**Eksik:** geniş yapraklı ağaç, sarmaşık, yer bitkisi, kapalı araba ve at, yılan başı, taş mangal. Duvar, merdiven, piramit ve seramik bizde üretilecek.

## 2 Ocak 2027 · Zemin
- Boyalı resimler geldi (`astek-demo/boyali/`). Hedef tarz koyu, düzgün kareli boss resmi.
- Arazi tek parça mesh, sekiz katmanlı boya; kare taşlar 2 m, 16 çeşit; duvar ve piramit taş örgü. Kaynak `assets/aztec01/`, üretim `tools/region/astek/`. Görüntüler `astek-demo/zemin/`.
- Takvim taşı, kafatası, anıt ve idol haritaya kondu. Podium ve tepetlacalli henüz konmadı.
- Ağaç, bitki, yılan başı, mangal, çömlek ve araba Codex'te üretiliyor (`astek-demo/asset-promptlari.md`). Haritadaki ağaç ve araba yer tutucu.
- Oyuna bağlı değil; gerçek ekran kartında hız ölçülmedi.

## 2 Ocak 2027 · Orman ve süsler
- Codex paketi (16 model) geldi ve haritaya kondu: ağaç, bitki, sarmaşık, merdivenlerde yılan başı, yanan mangal, çömlek. Kaynak paket proje klasöründe `All.tar.xz`. Görüntüler `astek-demo/orman/`.
- Araba geçici (Carriage, Farkhad, CC BY 4.0). Baran kendi arabasını sonra detaylı yapacak. **At şimdilik yok** (Baran).
- Karakteri örten ağaç kesiliyor; ayrı denemede doğrulandı, oyunda denenmedi.

## 2 Ocak 2027 · Oynanır hâl
- Menüdeki **Demo** artık bu bölümü açıyor. Ekip (Demether dahil) arabanın önünde başlıyor.
- Dört grup: 28 zombi, 4 boynuzlu iblis. Boss Malgorath (5200 can). Yenilince yeşil taş düşüyor, alınca demo bitiyor.
- Ölünce son temizlenen gruptan devam; ölen moblar geri gelmiyor, boss baştan başlıyor.
- Otomatik oyuncu bölümü baştan sona bitirdi; boss dövüşü 42 sn. Zorluk insan eliyle denenmedi. Sayılar `data/astek.json`.
- Eski demo rotası silindi (Baran istedi). Bölge geçişi, araba yolculuğu ve kamp sistemi kodda duruyor, yalnız testlerde kullanılıyor.

## Açık
- Giriş sahnesi hazır: oyun içi, yaklaşık 37 sn. Tapınaktan arabaya uçuş, ekibin yürüyüşü, yakın plan konuşma. Boşluk satırı, Esc sahneyi geçer; yeni oyunda bir kez oynar. Metin ve yerler oyun deposunda `data/astek_intro.json`. Replikler taslak, Baran bakacak. Baran bu sahnede 2D portre yerine yakın plan yüz istedi.
