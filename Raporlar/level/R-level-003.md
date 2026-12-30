# R-level-003 · Vesper — Gotik mimari ve iç mekân 01

30 Aralık 2026 · [[G-level-003]] · [PR #18](https://github.com/bsezgin3547-coder/sacred-grace/pull/18) · `sg/level-003` · 936141c → [a077a88](https://github.com/bsezgin3547-coder/sacred-grace/commit/a077a88b21e8e8c61e151cc255864ff788c9d013). Şef incelemesi bekleniyor. Merge yapılmadı.

## Teslim

[36 modelin ölçüleri, üçgenleri ve yerleştirme kılavuzu](https://github.com/bsezgin3547-coder/sacred-grace/blob/a077a88b21e8e8c61e151cc255864ff788c9d013/assets/materials/gothic01/README.md) · [Görsel katalog](https://github.com/bsezgin3547-coder/sacred-grace/blob/a077a88b21e8e8c61e151cc255864ff788c9d013/docs/level/vesper/catalog.webp)

| Grup | Parçalar |
|---|---|
| 01–13 • Mimari | Sivri kemer, demet sütun, kaburgalı tonoz, payanda, gül vitray, sivri vitray ve söve, işlemeli çift kapı, merdiven, korkuluk, nişli duvar, yıkık duvar, moloz, kırık sütun |
| 14–26 • Han | Masa, oymalı sandalye, sıra, yatak, kitaplık, dolap, şömine, sandık, kitaplar, mumlar, beş kollu şamdan, duvar feneri, yolluk |
| 27–36 • Kilise ve zindan | Sunak, kaide, Yemin Muhafızı heykeli, lahit, demir kapı, zincir, ızgara, boyunduruk, sancak, güneş süsü |

Klasörler `assets/materials/gothic01` ve `docs/level/vesper`. Önceki paketler, oyun mantığı ve harita değişmedi. Sahneler Godot 4.8 biçiminde, bağımsız ve ortak materyal bağlantılı. Bir birim bir metre. 4 × 4 m tonoz, 2 m duvar, 3 × 2 m merdiven ve aynı kemere oturan iki kapı var.

## Görsel inceleme

| İzometrik | Yakın plan | Vitrin çizim çağrısı |
|---|---|---:|
| [Şapel](https://github.com/bsezgin3547-coder/sacred-grace/blob/a077a88b21e8e8c61e151cc255864ff788c9d013/docs/level/vesper/01.webp) | [Gül vitray](https://github.com/bsezgin3547-coder/sacred-grace/blob/a077a88b21e8e8c61e151cc255864ff788c9d013/docs/level/vesper/04.webp) | 126 |
| [Han](https://github.com/bsezgin3547-coder/sacred-grace/blob/a077a88b21e8e8c61e151cc255864ff788c9d013/docs/level/vesper/02.webp) | [Şömine ve mobilya](https://github.com/bsezgin3547-coder/sacred-grace/blob/a077a88b21e8e8c61e151cc255864ff788c9d013/docs/level/vesper/05.webp) | 82 |
| [Mahzen](https://github.com/bsezgin3547-coder/sacred-grace/blob/a077a88b21e8e8c61e151cc255864ff788c9d013/docs/level/vesper/03.webp) | [Muhafız ve şamdan](https://github.com/bsezgin3547-coder/sacred-grace/blob/a077a88b21e8e8c61e151cc255864ff788c9d013/docs/level/vesper/06.webp) | 100 |

Godot görüntülerinde aşırı parlaklık, vitray deseni, kemer ve duvar birleşimleri, tonoz desteği ve kadraj düzeltildi. `showcase.tscn` içinde 1–6 görünüm seçer, ok tuşları tekil parçayı değiştirir, Q ve E döndürür, H açıklamayı gizler.

## Kaynak, bütçe ve testler

- Özgün Blender geometrisi ve prosedürel dokular. Harici model, fotoğraf veya doku kullanılmadı. Ek üçüncü taraf lisansı yok. Dağıtım koşulları proje sahibine ait.
- 8 ortak materyal, 17 adet 1024² WebP. Taş, meşe, alaşım, keten ve işlemeli kumaşta renk, normal, ORM setleri, ayrıca iki ayrı cam deseni. Kaynak paket yaklaşık 8,9 MiB. Tam ayrıntıda toplam 158.469 üçgen, 75 yüzey. Birer örnekte model başına 1–4 yüzey.
- Temiz projede 36 sahne açıldı. Tüm modellerde LOD mevcut. 33 modelde içe aktarma LOD'u, üçünde ek sadeleştirilmiş indeksler var. 27 statik gövde. Kemer, kapılar ve rampadaki 12 ışın kontrolü geçti.
- Bağımsız Windows x64 vitrin exportu ve Godot projesi ZIP olarak çalışma alanına kaydedildi. ZIP doğrulaması ve gömülü pakette 6 görünüm ile 36 modelin açılışı geçti.

## Sınırlar ve devir

Görsel kontrol Linux Mesa llvmpipe üzerinde 1440 × 900 çözünürlükte yapıldı. Çizim sayıları tek kare gözlemidir. Gömülü paket Linux Godot ile sınandı. Fiziksel Windows GPU ve FPS ölçümü bekliyor. Kapılar statik, alevler ve vitraylar emisyonlu yüzeyler. Etkileşim ve harita entegrasyonu yapılmadı. Şefin görsel incelemesi ve Windows cihaz kontrolü bekleniyor.
