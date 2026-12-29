# R-codex-002 · Ortak oynanış ve ileri savaş

- Görev ve tarih — [[G-codex-002]] · 29 Aralık 2026. Önceden 003 için düşünülen kapsam dahil.
- Sonuç — Şef incelemesine hazır. [PR #5](https://github.com/bsezgin3547-coder/sacred-grace/pull/5) açık, birleştirilmedi. Dal `sg/codex-002`, taban `17dc4ea`.
- Kod — [Ortak çekirdek b25e836](https://github.com/bsezgin3547-coder/sacred-grace/commit/b25e836) ve [ileri savaş 2b0c6ae](https://github.com/bsezgin3547-coder/sacred-grace/commit/2b0c6ae3722dfe7f6bc55284a129b704c77ae566). [Dosya farkı](https://github.com/bsezgin3547-coder/sacred-grace/pull/5/files) · [Kullanım, test ve entegrasyon](https://github.com/bsezgin3547-coder/sacred-grace/blob/2b0c6ae3722dfe7f6bc55284a129b704c77ae566/docs/ARENA.md).

## Ortak altyapı ve kabul kanıtları

| Koşul | Test | Sonuç |
| --- | --- | --- |
| Fare, WASD, kayıtlı ayar, odak | gameplay, arena_scene | Kalıcılık, normalize kamera ekseni, hikâyede WASD ve panelde durma, fareyle kuklaya isabet geçti. İki mod aynı PlayScene ve World üzerinden çalışıyor. |
| Mevcut sistemler | run_tests tek koşu | 221 geçti, 0 hata. Kapı, duvar, NPC, ganimet, kayıt, kaynak, sürü ve grid kontrolleri dahil. Stamina testi dördüncü vuruşun bedeli ödenmeden, üçüncü isabette kesiliyor. |
| İki alanda F8 | arena_scene, gameplay | Menü engeli, hikâyede test yuvası, ilerleme kopyası ve kayıt engeli, arena reset, 20/40 düşman ve üç yoldaşla 24/44 birim geçti. |
| Saldırılar ve kalabalık | arena, gameplay | Mermi, üç balta, alan tokmağı, dash iptali ve hasar açıklığı, hareketli saldırı, yerel yardım, pasif ve duvar sınırları, kişisel alan ve 500 toplam sınırı geçti. |
| Yayın zinciri | tools/export.sh, bash -n | Mevcut pakete dört hedefli test birer kez eklendi. Godot 4.8 stable GL Compatibility ile ana sahne ve arena 30'ar kare hatasız açıldı. Windows ve web derlemesi yapılmadı. |

Normal oyunda ilk F8 ilerlemeyi kopyalar, test güçlerini açar, kayıt yazımını ve öldürme ödüllerini durdurur. Panel kapanınca test oturumu sürer. F5 veya menü sonrası Devam son kaydı açar. Kaydedilmemiş değişiklikler bırakılır. Arena ayrı Dünya kullanır. İç test anahtarı PlayScene.DEVELOPER_TOOLS.

## İleri mekanikler

| Mekanik | Uygulama ve kanıt |
| --- | --- |
| Holy silahlar ve kılıç yağmuru | arena ve powers geçti. Hazır kılıç, hızlı atış ve süreli alan hasarı. İblis koşulu Q duasında kaldı. |
| Dev el, yıldırım, ejderha | powers geçti. Yumruk, ezme, kavrama, tokat, bırakınca ve stamina bitince duran kanal, iki hedefte tek geçiş ve dash ile iptal. |
| Telekinezi | powers geçti. Çoklu kaldırma, yere vurma, fırlatma, tekil birim/duvar çarpması, ölüm ve iptal temizliği, elit süresi ve boss dengesi. I–V sınırları D/C/B/A/S ve 1/2/3/5/8. |
| Mühür ve durumlar | powers geçti. Dost desteği, sabitleme, hasar artışı ve alan sonu, karma direnç, zehir istifi, susturma, Arınma, dışarıdan temizleme ve Beyaz Alev ölüm tipi. Tüm durumlar F8 ile uygulanabilir. Her durum-hedef birleşimi ayrı ölçülmedi. |
| Üçüncü Göz, kanat, savunma | powers ve görüntülü Linux denemesi. Göz açık/kapalı örnek boss darbesi aynı zamanda aynı hasarı verdi. Savaş dışında ücretsiz, dönüşümle tüketim toplandı. 2/4/6 kanat seçimi, tek kanat dash, yönlü blok ve Moonmirror için tek dönüşlü büyü mermisi uygulandı. |
| Ustalık, HUD ve olaylar | powers, arena_scene ve görüntülü deneme. Boş hazırlık puan vermedi. K/M, kritik rengi, kombo, alanlar ve atama yuvaları eklendi. Powers.event kaynak, yön, konum, yarıçap, menzil ve aşama taşır. Unit.inflict/cleanse/receive_parts, World.defeated ve hasar olayları ortak girişlerdir. |

İlk elit testinde listede olmayan bir prototip adı kullanıldığı için günlükte betik hatası görüldü. Test gerçek trol kimliğine geçirildi ve yalnız powers tekrar koşuldu. Son hedefli çıktılarda betik hatası yok.

## Kontroller ve geçici değerler

- Ayarlar → Fare veya WASD. Sağ tık yürüme, sol saldırı/etkileşim, Boşluk dash. Q/E/R mevcut güçler. F8 → 5 küre, sonsuz kaynaklar, ölümsüzlük, rütbe ve yuva ataması. Paneli kapatıp dene.
- 1 telekinezi, F yere vur, G fırlat. 2 yağmur, 3 mühür, 4 basılı yıldırım, 5 ejderha. X birinci yuvayı değiştirir. Elin dört modu ve Arınma F8'den atanabilir. T Göz, B blok. Boss ve iblis büyücüyü ayrı ekleyerek önizleme ve yansıtmayı dene.
- data/balance.json içinde algılama 9,5, takip 14, tek adım yardım 4,5, halka aralığı 1. Görüş, pasiflik ve lider kararı korunur. data/arena.json içinde saldırı yürüyüşü %86 ve hazır kılıç hazırlığı %25.
- data/powers.json içinde geçici menzil, süre, güç ve kaynaklar var. Yağmur 15 stamina + 1 küre, telekinezi 8 + 10/sn, mühür 22, yıldırım 3 + 25/sn, ejderha 12 + 3 küre. El hareketleri 15–24 stamina, karma pay %80 fiziksel. Göz 4 adrenalin/sn. Blok 9 stamina ve 0,7 sn, yansıtma ilk 0,24 sn. data/status.json süre, istif ve etki tanımlarını içerir. GDD değişmedi.

## Performans ve Windows sınırı

Windows'ta kullanıcının yaklaşık 250 FPS boş, 185 düşmanda 60 ve 220 civarında 30–40 FPS gözlemi ayrı bir başlangıç verisidir. Bu ortamda Windows Görev Yöneticisi ve aynı donanım yok. “Yanıt vermiyor” doğrulanamadı, kesin sebep bilinmiyor. Başlangıç, toplu oluşturma ve sahne düğümleri ana iş parçacığında hâlâ eşzamanlı. Aktör listesinde tekrar taramalar sözlükle değiştirildi, gereksiz 3B etiketler ve görünmeyen sağlık çubukları için kimlik çözümleme azaltıldı. Özel bir pencere mesaj döngüsü eklenmedi.

- Son başsız deneme, aynı arena, 120 adım, 60 Hz, ölümsüz Marcus, yakın dövüşçüler. 20/40/100/200 düşmanda 0,32 / 0,72 / 1,84 / 3,82 ms mantık/adım. 500 yalnız sınır testi.
- Linux Xvfb 1280×720, Mesa llvmpipe, FPS limiti serbest, VSync desteklenmedi. Aynı kamera, yakın dövüşçüler, Göz açık, panel kapalı, 12 kare ısınma ve 60 karelik kısa örnek. 20 düşmanda 41,13 ms/kare (24,3 FPS), 40 düşmanda 38,24 ms/kare (26,2 FPS). Bunlar son HUD sadeleştirmesinden önceki kısa yazılım çizimi örnekleri. Performans artışı çıkarılamaz.
- Windows tekrarı için çözünürlük, donanım, VSync ve FPS sınırını yaz. Her seferinde F5 → F8 → Ölümsüz → Temizle → 20/40/100/200 → Ekle. Panel kapalı 10 sn ısınma, 30 sn gözlem. Pencere taşıma ve giriş yanıtını ilk yükleme, ekleme anı ve sürekli savaş için ayrı kaydet.

## Kalanlar ve sonraki adım

Şef incelemesi ve Windows denemesi bekleniyor. Tam tuş özelleştirmesi yerine beş sabit tuşa güç ataması kullanıldı. Savaşan birimler ortak sözleşmede, statik diyalog NPC'leri savaşçıya çevrilmedi. Özel Miranda AI, gerçek boss fazları, nihai animasyon/VFX ve gerçek hikâye kilitleri kapsam dışı. Görsel deneme betikliydi, elle oynanış hissi ve gerçek cihaz performansı değerlendirilmedi.
