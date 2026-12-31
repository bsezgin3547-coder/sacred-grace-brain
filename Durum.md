# Sacred Grace · Durum
[[Basla]] · [[Dizin]] · [[Acik-Kararlar]] · [[15-Rota]]

**29 Aralık 2026 · Karakter üretimi ve Windows araçları — atandı**  
Altyapı ve demo hazırlığı. [[24-Demo]] ilk kapsamı belirlendi. Ekip içi prototipte önce arena, ardından küçük köy, orman ve zindan. Taşınan eski işler yeni görev istatistiğine dahil edilmedi.

| Sorumlu | Son bilinen durum |
|---|---|
| [[Rol-sef|Şef GPT]] | [[25-Devir]] hazır. [[24-Demo]] arena kapsamı ve F8 onaylandı; ilk altyapı işi kabul edildi. [[G-codex-002]] ve [[G-vfx-001]] teslim edildi; birleştirildi; kullanıcı denemesi bekleniyor; [[G-karakter-001]] ve [[G-codex-003]] prototip olarak kabul edildi, Build 7 kullanıcı geri bildirimi alındı; [[G-codex-004]] teslim ve merge; yeni Windows testi bekliyor. |
| [[Rol-level|Bölge tasarımı]] | [[G-level-001]] taş avlu arena ve eğitim kuklası kabul · PR #10 birleştirildi; diğer bölgeler geçici. |
| [[Rol-karakter|Karakter tasarımı]] | MakeHuman yüz/cilt editörü yayında (uzman raporu); [[G-karakter-001]] arena modeli birleştirildi; [[G-karakter-002]] erkek ve saç çalışıyor; kullanıcı erişim engelini çözdüğünü bildirdi. |
| [[Rol-dusman|Boss ve mob]] | Altı düşman rolü ve bir boss onaylandı. Model ve rig kontrolleri bekliyor. |
| [[Rol-vfx|VFX]] | [[G-vfx-001]] teslim edildi: Holy Axe ve Warhammer, yalnız VFX Lab; PR #6 birleştirildi; [[G-vfx-002]] ana savaş entegrasyonu atandı. |
| [[Rol-hikaye|Hikâye]] | [[15-Rota]] sonrası ayrıntılar ertelendi. |
| [[Rol-motor|Motor]] | Prototip mevcut. Codex son demo altyapısını teslim etti; motor rolü beklemede. |
| [[Rol-arge|Ar-Ge]] | Atama yok. Gemini veya erişimi olan başka bir sohbet üstlenebilir. |
| [[Rol-codex|Codex]] | [[G-codex-001]] kabul edildi, [[G-codex-002]] kabul edildi; [[G-codex-003]] prototip kabul · [[G-codex-004]] kabul · [[G-codex-005]] kabul · birleştirildi; yayın bekliyor. |

## Görev panosu
| Kimlik | Durum | Görev | Rapor | Sonraki adım |
|---|---|---|---|---|
| G-codex-001 | Kabul · birleştirildi | [[G-codex-001]] | [[R-codex-001]] | Windows denendi; geri bildirim G-codex-002 |
| G-codex-002 | Kabul · birleştirildi | [[G-codex-002]] | [[R-codex-002]] | Windows oynanış denemesi |
| G-vfx-001 | Prototip kabul · birleştirildi | [[G-vfx-001]] | [[R-vfx-001]] (geçici Şef kaydı) | Görsel onay ve ölçüm |
| G-karakter-001 | Prototip kabul · birleştirildi | [[G-karakter-001]] | [[R-karakter-001]] | Model/animasyon ve Windows denemesi |
| G-codex-003 | Prototip kabul · birleştirildi | [[G-codex-003]] | [[R-codex-003]] | Birleşik cihaz testi; sanat ve varlık bağlama |

| G-codex-004 | Kabul · birleştirildi | [[G-codex-004]] | [[R-codex-004]] | Windows kullanıcı testi |

| G-karakter-002 | Birleştirildi · Windows CI geçti | [[G-karakter-002]] | [[R-karakter-002-r2]] | PR #12; birleşik LFS/Windows test |
| G-codex-005 | Kabul · birleştirildi | [[G-codex-005]] | [[R-codex-005]] | Windows launcher yayın ve gerçek cihaz testi |

| G-vfx-002 | Birleştirildi · Windows CI geçti | [[G-vfx-002]] | [[R-vfx-002]] | PR #13; birleşik LFS/Windows test |

| G-level-001 | Prototip kabul · birleştirildi | [[G-level-001]] | [[R-level-001]] | Arena görsel/Windows denemesi |

## Kanıt ve sınırlar
- [Oyun](https://sacred-grace.pages.dev/) · [Karakter editörü](https://sacred-grace.pages.dev/character-creator/) · [VFX Lab](https://sacred-grace.pages.dev/vfx-lab/)
- [Kodun kontrol edilen sürümü](https://github.com/bsezgin3547-coder/sacred-grace/tree/bde43844af3ba832f3a68b507d060ce2f68c5b27). Kılıçlar için ekran görüntüleri var. 2–13 FPS ölçüm ortamı belirsiz. Kendi cihazında doğrulanmış performans olarak aktarma.
- [Editör belgesi](https://github.com/bsezgin3547-coder/sacred-grace/blob/main/docs/CHARACTER_CREATOR.md) · [VFX kodu](https://github.com/bsezgin3547-coder/sacred-grace/tree/main/vfx-lab)
- İlk teknik inceleme: [feccc2c](https://github.com/bsezgin3547-coder/sacred-grace/commit/feccc2c517186bc3445177d789d8e574c7010f8b) · [Web CI](https://github.com/bsezgin3547-coder/sacred-grace/actions/runs/52408118752) başarılı, 0 başarısız test; karakter editörü tarayıcı smoke testi geçti. Kişisel cihazda oynanış/FPS doğrulanmadı.
- [PR #4](https://github.com/bsezgin3547-coder/sacred-grace/pull/4) main merge: [17dc4ea](https://github.com/bsezgin3547-coder/sacred-grace/commit/17dc4ea13b2a61267c5ccc99ff4a1ea9c5aae7bf). 221 kontrol ve iki arena testi Codex tarafından geçmiş olarak raporlandı; Şef kaynak/test kodunu inceledi, yeniden çalıştırmadı. Windows kullanıcı denemesi alındı; web ve kontrollü grafik ölçümü bekliyor. Kullanıcı kotası bildirimi yaklaşık haftalık %4, 5 saatlik %15.
- Windows kullanıcı gözlemi: yaklaşık 250 FPS sakin, 85 birimde yaklaşık yarısı, 185 düşmanda 60 FPS, 220 civarında 30–40 FPS; görüntüde 219 düşman/220 birim ve 40 FPS. Kutularla ölçüm, donanım/ayar bilinmiyor. Algılama kısa, kalabalık yığılması ve 'Yanıt vermiyor' durumu araştırılacak.
- [PR #5](https://github.com/bsezgin3547-coder/sacred-grace/pull/5): ortak oynanış, kontroller, F8, kalabalık AI ve ileri güçler. Codex 221/221 kontrol ve ek testleri geçtiğini bildiriyor; Şef kodu inceledi, tekrar çalıştırmadı. Windows/Web export ve gerçek FPS doğrulanmadı; yanıt vermiyor sorunu yeniden üretilmedi.
- [PR #6](https://github.com/bsezgin3547-coder/sacred-grace/pull/6): Şef tarafından açıldı; yalnız sekiz VFX Lab dosyası. Tam görsel/performans kanıtı eksik. #5 merge ef56aac, #6 merge 7acf7cc. Görsel kabul ayrı.
- Kullanıcı kararı: rapor sonrası yeterli kontrolle doğrudan merge, kota için yalnız rapor/PR özeti ve gerektiğinde hedefli inceleme. Şef yeni Windows paketini hazırlatır ve linkini verir.
- Karakter uzmanı önceki işi bitirdiğini bildirdi: 36.924 üçgen, 56 kemik; GLB, gerçek FPS ve Windows test edilmemiş; saç, giysi, mimik ve LOD yok. Kaynak docs/CHARACTER_CREATOR.md.
- Windows otomatik main derlemesi etkin; [build-5](https://github.com/bsezgin3547-coder/sacred-grace/releases/tag/build-5) yayımlandı. G-codex-003 sonrası yeni build beklenir.
- [PR #7](https://github.com/bsezgin3547-coder/sacred-grace/pull/7) merge 076882a; [PR #8](https://github.com/bsezgin3547-coder/sacred-grace/pull/8) merge a4081bd. Ortak F8/model bağlantısı kaynakta mevcut; bağımsız yürütme yapılmadı. Karakter A pozunda kayıyor; bir test çalıştırmasında 2 belirsiz hata, sonraki 8 çalıştırmada 0.
- Codex 003: 221 kontrol, hedefli testler ve iki export rapora göre geçti. 500 düşman başsız 28,50 ms/adım, 200 13,73 ms; gerçek render/FPS/Windows yanıt sorunu doğrulanmadı. Demo Rotası köy/orman/zindan/boss geçici içerik. [Birleşik Windows derlemesi](https://github.com/bsezgin3547-coder/sacred-grace/actions/runs/52534644995) başlatıldı.
- Build 7 Windows 45,7 MB yayın tamamlandı; kullanıcı denemesinde mermi/isabet görünümü, auto attack stamina ve tam ekran sorunları bildirildi. [[G-codex-004]]. Önceki 39 MB eski paket ile karışmış.
- [PR #9](https://github.com/bsezgin3547-coder/sacred-grace/pull/9) merge dca7bda. Mermi temas sırası, normal saldırı regen gecikmesi 0,28 sn, F11 ve kalıcı ekran seçimi, VERSION.txt. Uzman hedefli testler ve Windows export geçti; gerçek cihaz ve birleşik yayın testi ayrı. Sonraki öneri: tek karakter animasyonları, kutsal kılıç/balta/tokmak entegrasyonu; ardından tek gerçek düşman ve arena çevresi.
- Kullanıcı isteği: MakeHuman erkek ve saç tamamlanmalı, yerel editör EXE ve son sürüm launcher. CharMorph ana dörtlü için aday araştırma/pilot; henüz araç kararı kesin değil. Sırada kıyafet/GLB ve CharMorph Miranda denemesi. Kod deposu private; erişim genişletme yok, güvenli GitHub oturumu.
- [Build-8](https://github.com/bsezgin3547-coder/sacred-grace/releases/tag/build-8) yayınlandı (dca7bda).
- Karakter uzmanı yeni oturumda private kod deposuna erişemedi; kod değişikliği yok. Engelli raporu kullanıcıdan alınarak Şef tarafından kasaya kaydedildi. Erişim sağlandığında aynı 002 görevini sürdür, devam raporu R-karakter-002-r2.
- Kullanıcı G-karakter-002'nin erişim engelini giderdiğini ve çalıştığını bildirdi. VFX 002 bağımsız üçüncü çalışma; karakter ve paketleme alanlarıyla çakışmayacak.
- [PR #10](https://github.com/bsezgin3547-coder/sacred-grace/pull/10) merge 6996313. Kod/LFS dört dosya; uzman arena_scene ve Linux görüntü denemesi geçti, Windows/Web/FPS doğrulanmadı. Kullanıcı doğrudan görevlendirmiş; Codex 005 launcher işi ayrı ve açık.
- G-codex-005 güncellendi: .pyw tercih, oyun/editör için yayın ve güncelleme tarihi, kullanıcının seçtiği PR'ı main'e güvenli merge, yayın durumunu gösterme. Launcher merge yaptığında Şef kayıtları daha sonra rapora göre günceller.
- PR #11 merge 4d732f6; üç paket, .pyw/EXE, seçili PR merge, tarihler. Uzman 6 launcher testi ve iki export geçti; gerçek Windows/gh/merge ve Actions yayını doğrulanmadı. Kullanıcı artık her mesajda oyun linki istemiyor; yalnız gerektiğinde ve launcher ilk yayınında paylaş. Kısa rapor, hedefli sorgu, gereksiz tarama yok.
- 30 Aralık 2026: karakter 002 r2 ve VFX 002 raporları teslim edildi. Uzmanların PR izni yok; Şef PR #12 (erkek/saç) ve #13 (VFX) açtı. Her iki dal mergeable; birleşik LFS/Windows testleri eksik, kullanıcı launcher üzerinden inceleyebilir. Henüz kabul/merge yok.
- Durum tarihli bir özettir. Güncel rapor için [[Protokol]] adımlarını uygula.

- **30 Aralık 2026 — Kullanıcı kararı:** Sacred Grace artık yalnızca masaüstü Windows oyunudur. Web/Cloudflare oynanabilirlik ve web export uyumluluğu bundan sonraki görevlerde kabul ölçütü değildir. Masaüstü launcher, Windows sürümü ve gerçek cihaz performansı önceliklidir. Mevcut web altyapısını bu kayıt tek başına silmez; gerekiyorsa ayrı teknik temizlik görevi açılır.
- PR #13 (VFX), #14 (rastlantısal test düzeltmesi) ve #12 (erkek MakeHuman + saç) main ile birleştirildi; Windows run #13 başarılı. Kullanıcı görsel ve performans denemesi bekleniyor.

## 30 Aralık 2026 — Yeni atamalar
| Görev | Durum | Rol |
|---|---|---|
| [[G-charmorph-001]] | Ertelendi; PR #15 beklemede | [[Rol-charmorph]] · bağımsız araç pilotu |
| [[G-level-002]] | Birleştirildi · prototip kabul | [[Rol-level]] · modüler zemin materyalleri |
| [[G-dusman-001]] | Atandı | [[Rol-dusman]] · melee ve elit Behemoth |

MakeHuman beklemede. Web hedefi kaldırıldı; Morgan beklemede. SFX üretimi Şef sohbetinde planlanacak.

- [[G-vfx-003]] atandı: yeni VFX tasarım araştırması, görsel pilot ve kıyaslama; ana savaş entegrasyonu sonraki kullanıcı onayına bağlı.

- [[G-charmorph-002]] atandı: bağımsız editör yerine doğrudan yüksek kaliteli Miranda karakteri, Vitruvian, kullanıcının 14 görsel referansı; görsel onay öncelikli.

- PR #16 (12 PBR zemin materyali) birleşti: 936141c. Yaklaşık 42 MB import boyutu; kullanılmayan assetlerin Windows export kapsamı ileride düzenlenecek. Görsel kalite ve gerçek donanım testi bekliyor.

- [[G-level-003]] atandı (Codex): özgün gotik mimari, han/kilise/dungeon dekorları; ayrı asset paketi, tam harita yok.

- **30 Aralık 2026 — G-codex-007:** [PR #17](https://github.com/bsezgin3547-coder/sacred-grace/pull/17) birleştirildi (`136a549`), [[R-codex-007]] prototip kabul. 40 orman sahnesi, F8 3B asker ölçümü, Windows önceliği. 261 kontrol uzman raporuna göre geçti; 500 aktif düşmanda 17,56 ms (çizimsiz), gerçek Windows GPU ve nihai iskeletli model testi bekliyor. Şef hedefli dosya/PR kontrolü yaptı, testleri yeniden çalıştırmadı.
- **30 Aralık 2026 — G-level-003:** [PR #18](https://github.com/bsezgin3547-coder/sacred-grace/pull/18) birleştirildi (`002fd5c`), [[R-level-003]] prototip kabul. 36 özgün gotik modüler sahne, 17 doku, 8 materyal, LOD ve vitrin. Görsel katalog ve cihaz testi ayrıca onaylanacak. Windows birleşik yayın bekliyor. CharMorph #15 ertelenmiş olarak kalır.

- **30 Aralık 2026 — [[G-codex-008]] atandı:** Marcus ve yoldaşlar için saç/kıyafet özelleştirmesi, diyalogla yan panel, bağımsız görünüm kayıtları ve bağlantılı köy–orman–zindan demo dolaşımı. Yarı açık dünya, küçük prototip; nihai harita/sanat ve CharMorph editörü kapsam dışı.

- **30 Aralık 2026 — [[G-codex-008]] kabul ve merge:** [PR #20](https://github.com/bsezgin3547-coder/sacred-grace/pull/20) `8b0870e`. [[R-codex-008]]; dört karakter görünümü, diyalog yan paneli, kalıcı görünüm, bağlı köy/orman/zindan, Grim, kamp/han ve harita. Dört hedefli test uzman raporuna göre geçti. Şef rapor ve dosya kapsamını inceledi; bağımsız yürütme yok. Windows gerçek cihaz ve nihai GLB uyumu bekliyor. Diğer çalışan asset görevine dokunulmadı.

- **30 Aralık 2026 — G-level-004:** [PR #21](https://github.com/bsezgin3547-coder/sacred-grace/pull/21) birleştirildi (`a4f691c`). [[R-level-004]], Hollow 53 GLB/sahne, 10 PBR seti, dört vitrin, 33 collider'lı model ve 95/96 mesh LOD uzman raporuna göre. Değişiklikler yalnız assets/cave01. Şef rapor ve dosya kapsamına göre prototip kabul etti; 4.8 birleşik Windows CI, gerçek cihaz ve görsel kabul ayrı. Harita entegrasyonu yapılmadı.

- **30 Aralık 2026 — [[G-codex-009]] atandı:** gerçek oynanabilir demo haritası: köy, orman, yıkık manastır ve ayrı mağara. Mevcut bağlantılı dünya ve birleştirilmiş assetler; kullanıcı ek Gothic arşivleri sağlayacak. Nihai hikâye/harita değil, Windows test bölgesi.

- **G-codex-009 kabul ve merge:** [PR #22](https://github.com/bsezgin3547-coder/sacred-grace/pull/22) `a044a69`, [[R-codex-009]]. 28 izinli Gothic model, köy/orman/manastır/maden; uzman dört hedefli testi geçtiğini bildirdi. Şef rapor ve dosya kapsamını kontrol etti, yeniden yürütmedi. Köy–orman ayrı bölge geçişi sürüyor; zemin kabartısı görsel/düzlemsel nav; manastır 968 draw call yazılımsal ölçüm. Gerçek Windows GPU/FPS ve kullanıcı görsel onayı bekliyor.

- **30 Aralık 2026 — Kullanıcı testi / yeni karar:** G-codex-009 haritası reddedildi (dar doğrusal rota, zayıf asset kalitesi, görünmez collider, kamera sıçraması, hissedilir FPS düşüşü; sayısal gerçek cihaz ölçümü yok). Sadece son harita aktif oyundan kaldırılacak; arena ve oyun sistemleri korunur. Otomatik onaysız asset serisi durduruldu; yeni assetler referans ve Asset Studio onay kapısından geçecek. [[G-codex-010]] atandı: kamera zoom/dönüş/reset, duvar üst cutaway, WASD dash/varsayılan koşu, smooth diyalog, manuel geçiş/loading, collider/FPS/perf raporu, geniş graybox demo, bağımsız hafif kategorili Asset Studio. Uygulama henüz teslim edilmedi.

- **G-codex-010 prototip kabul ve merge:** [PR #23](https://github.com/bsezgin3547-coder/sacred-grace/pull/23) `77095a0`, [[R-codex-010]]. 009 haritası kaldırıldı; 224×224 m grid, sekiz kamp, ayrı manastır ve mağara, kamera/cutaway/koşu/dash, J geçiş, global FPS ve performance.json, bağımsız Asset Studio. 262 kontrol uzman raporuna göre geçti; Windows cihaz/manual kalite/gerçek GPU ve staging PR test edilmedi. Şef rapor ve dosya kapsamını inceledi; yeniden test yok. Asset Studio ZIP ayrı; launcher düğmesi aracı yerelden açıyor, otomatik indirmiyor.

- **30 Aralık 2026 — Ortak karakter iskeleti birleştirildi:** [PR #28](https://github.com/bsezgin3547-coder/sacred-grace/pull/28), [[R-ortak-iskelet]]. Standart `sg_humanoid56_v1`; Karakter Stüdyo karakteri ve kıyafetleri oyuna aktarılabiliyor. Windows denemesi ve LOD bekliyor.

- **30 Aralık 2026 — Miranda gotik rahibe kıyafeti V1.1 birleştirildi:** [PR #31](https://github.com/bsezgin3547-coder/sacred-grace/pull/31), [[R-miranda-kiyafet]]. F8 ile parça parça giyilir; kayıtlı görünüm değişmedi. Windows denemesi, koşu/dash klibi ve LOD bekliyor.

- **30 Aralık 2026 — Arazi sistemi (Terrain Lab) birleştirildi:** [PR #32](https://github.com/bsezgin3547-coder/sacred-grace/pull/32), [[R-terrain-lab-001]]. Terrain3D 1.1.0 tabanlı bağımsız laboratuvar; oyuna bağlı değil. Gerçek Windows GPU ölçümü ve görsel onay bekliyor.

- **31 Aralık 2026 — Savaş ölçüsü sahneleri birleştirildi:** [PR #34](https://github.com/bsezgin3547-coder/sacred-grace/pull/34), [[R-combat-space-lab-001]]. 36 m ve 40 m savaş çapları doğrulandı, kamp aralığı için 28 m öneriliyor. Windows denemesi bekliyor.

- **31 Aralık 2026 — Ortak çevre shader'ı ve duvar kesme birleştirildi:** [PR #37](https://github.com/bsezgin3547-coder/sacred-grace/pull/37), [[R-env-shader-001]]. İki çizicide çalışıyor, oyuna henüz bağlı değil (U8, U9). Gerçek ekran kartı ölçümü bekliyor.

- **30 Aralık 2026 — U8 oyuna bağlama birleştirildi:** [PR #38](https://github.com/bsezgin3547-coder/sacred-grace/pull/38), [[R-oyuna-baglama-001]]. Pişmiş bölge paketleri oyunda açılıyor; mevcut haritalar aynı. Gerçek ekran kartında yükleme ölçümü bekliyor.

- **30 Aralık 2026 — Hasar tepkileri ve ölüm sistemi birleştirildi:** [PR #40](https://github.com/bsezgin3547-coder/sacred-grace/pull/40), [[R-combat-reactions-001]]. Savaş kuralları değişmedi. Klipler ve kan dokusu yer tutucu; animasyon ve decal kütüphanelerine bağlanacak. Windows denemesi bekliyor.

- **31 Aralık 2026 — Mağara ve kayalık paketi birleştirildi:** [PR #41](https://github.com/bsezgin3547-coder/sacred-grace/pull/41), [[R-cave-assets-001]]. 58 parça görsel onay bekliyor, oyuna bağlı değil. Windows cihaz denemesi bekliyor.
- **31 Aralık 2026 — Çevre etkileşimleri birleştirildi:** [PR #43](https://github.com/bsezgin3547-coder/sacred-grace/pull/43), [[R-environment-interaction-001]]. Sekiz obje görsel onay bekliyor, haritalara konmadı, F8 ile denenir. Ganimet kararı ve Windows denemesi bekliyor.
- **31 Aralık 2026 — Bölge denetimi birleştirildi:** [PR #42](https://github.com/bsezgin3547-coder/sacred-grace/pull/42), [[R-region-check-001]]. Bölge dosyalarına dokunan PR'lar otomatik ölçülür. Gerçek bölgede henüz denenmedi.
- **31 Aralık 2026 — Atmosfer ve hava sistemi birleştirildi:** [PR #44](https://github.com/bsezgin3547-coder/sacred-grace/pull/44), [[R-atmosphere-lab-001]]. Gün döngüsü, yedi hava, üç kalite; oyuna bağlı değil. Windows ekran kartı ölçümü ve görsel onay bekliyor.

- **31 Aralık 2026 — Diyalog ve yüz animasyonu birleştirildi:** [PR #46](https://github.com/bsezgin3547-coder/sacred-grace/pull/46), [[R-dialogue-animation-001]]. Türkçe dudak senkronu, ifade, bakış ve dinleme hazır; oyunun diyalog ekranına henüz bağlı değil. İnsan sesi ve gerçek ekran kartı denemesi bekliyor.
- **31 Aralık 2026 — Decal kütüphanesi birleştirildi:** [PR #47](https://github.com/bsezgin3547-coder/sacred-grace/pull/47), [[R-environment-decals-001]]. 64 iz ve 12 mağaza kaydı görsel onay bekliyor, oyuna bağlı değil. Savaş kanı atlası önerisi ayrıca onay bekliyor.
- **31 Aralık 2026 — İnsan animasyon kütüphanesi birleştirildi:** [PR #48](https://github.com/bsezgin3547-coder/sacred-grace/pull/48), [[R-animation-library-001]]. 132 klip, beş mağaza kaydı görsel onay bekliyor. Darbe ve düşme klipleri oyunda, diğerleri bağlı değil. Windows denemesi bekliyor.
- **31 Aralık 2026 — Çizici ölçüm paketi birleştirildi (U7):** [PR #45](https://github.com/bsezgin3547-coder/sacred-grace/pull/45), [[R-renderer-lab-001]]. Tek exe iki çiziciyi, savaşı, atmosferi ve bölge geçişini ölçer. Baran'ın bilgisayarındaki sonuç dosyası bekleniyor; çizici kararı ona bağlı.
- **31 Aralık 2026 — Gelişmiş karakter materyalleri birleştirildi:** [PR #52](https://github.com/bsezgin3547-coder/sacred-grace/pull/52), [[R-character-rendering-001]]. F8'den denenir, varsayılan kapalı. Görsel onay ve Windows ekran kartı denemesi bekliyor.
- **31 Aralık 2026 — Bölge Denetçisi (editör düğmeleri) birleştirildi:** [PR #54](https://github.com/bsezgin3547-coder/sacred-grace/pull/54), [[R-region-tools-001]]. Pişir, denetle, göster ve oyna düğmeleri editörde. Windows denemesi bekliyor.
- **31 Aralık 2026 — Modüler sivil kıyafet paketi birleştirildi:** [PR #56](https://github.com/bsezgin3547-coder/sacred-grace/pull/56), [[R-civilian-clothing-001]]. 19 tasarım, 107 renk, 24 kombin görsel onay bekliyor, oyuna bağlı değil. Erkek stüdyo karakteri ve kalabalık LOD eksik.

- **31 Aralık 2026 — Fare takibi, zoom ve kamera döndürme:** [PR #62](https://github.com/bsezgin3547-coder/sacred-grace/pull/62). Sağ tuş basılıyken karakter imleci izler. Zoom ve Ctrl+sağ tuş yalnız F8 oturumunda açıktı, artık her haritada açık. Duvar kıyısı yol araması 40 ms'den 5 ms altına indi. Windows denemesi bekliyor.

- **31 Aralık 2026 · Demo harita FPS:** [PR #63](https://github.com/bsezgin3547-coder/sacred-grace/pull/63) birleşti. Sebep: 8 karakter her karede tam ayrıntıyla çiziliyordu (411 bin üçgen). Uzaklık basamakları ve mini harita dokusu ile 80 bin üçgen, 434 yerine 222 çizim. Miranda seti sebep değil (kare süresine yaklaşık %5); F8 stüdyo gövdesi ağırdı, o da hafifledi. Gerçek Windows FPS'i doğrulanmadı. Kural: kodda kurulan karakter mesh'i `MeshLod` ile eklenir.

**Okçu siper davranışı (Codex, 31 Aralık 2026):** Okçu siper arkasındaki hedefe boşa ateş etmez, açık atış noktasına geçer. Hasar ve denge değişmedi. PR #59 maine birleştirildi. `archer_cover`, `build_004` ve `tactics` testleri Godot 4.8 ile geçti. Kalabalık ve gerçek oyun denenmedi. #36, #57, #58 ve #60 açık, Baran kararını bekliyor.

- **31 Aralık 2026 — Marcus oyunda:** [PR #66](https://github.com/bsezgin3547-coder/sacred-grace/pull/66), [[R-marcus-oyunda-001]]. Onaylı yüz, yeni gövde, sivil kıyafet ve klip tabanlı hareketler. Konuşma jestleri ve mimikler diyaloğa bağlandı ([PR #67](https://github.com/bsezgin3547-coder/sacred-grace/pull/67)). Mob koşusu klipleri eksik. Windows denemesi bekliyor.
- **31 Aralık 2026 — Asset lisans listeleri:** [PR #69](https://github.com/bsezgin3547-coder/sacred-grace/pull/69), [[R-asset-lisans-001]]. Yeni Yasak ve Bilinmiyor içerik yalnız `assets/gecici/` altında durur. Yeni asset ekleyen her görev `docs/lisanslar/kayitlar.json` içine kayıt yazar. Atıf ekranı eksik.
- **31 Aralık 2026 — Exe yalnız istenince:** Baran kararı ([PR #69](https://github.com/bsezgin3547-coder/sacred-grace/pull/69), [PR #70](https://github.com/bsezgin3547-coder/sacred-grace/pull/70)). main’e birleştirme exe başlatmaz, zamanlama yok. Baran denemek isteyince "Windows sürümü" iş akışı elle çalıştırılır. Launcher gizli depodan GitHub CLI oturumuyla indirir.

- **31 Aralık 2026 — Yeni dövüş düzeni:** [PR #71](https://github.com/bsezgin3547-coder/sacred-grace/pull/71) birleşti. Sol ve sağ tık, basılı tutma, 6 kanat saldırıları, çan (V) ve beyaz alev; tasarım [[Savas]]. Varsayılan hareket WASD oldu. Görüntüler artık gerçek efekt: Baran isteyince PR #64'teki yedi efekt [PR #77](https://github.com/bsezgin3547-coder/sacred-grace/pull/77) ile bağlandı. Baran henüz oynayıp onaylamadı, süre ve güç sayıları değişebilir. Engebeli zemin denenmedi. Beyaz alev ilk deneme olarak kutsal mühre bağlı (1,2 sn), Baran onayı bekliyor. Oyun kolu ve Windows denenmedi.

- **31 Aralık 2026 — Yeni moblar:** [PR #74](https://github.com/bsezgin3547-coder/sacred-grace/pull/74) birleşti. Uçan iblis, trol, cehennem köpeği ve kurt kendi modeli ve animasyonuyla oyunda; ikisi mağaranın ikinci dalgasında kurt ve iblis askerinin yerine geçti, dalgaya bir trol eklendi. Yeni mob ekleme yolu kod deposunda `tools/mobs/README.md`. Kurt gövdesinin hak sahibi doğrulanamadı, yayından önce kaynağı netleşmeli ya da değişmeli. Mob sesleri yok, Windows ve gerçek GPU denenmedi.
- **31 Aralık 2026 — Mob tepkileri:** [PR #75](https://github.com/bsezgin3547-coder/sacred-grace/pull/75) birleşti. Her mobun taşıyacağı ortak hareket listesi belirlendi ve üç gövdeye yapıldı: telekinezide asılı kalma ve çekilme, beyaz alevle yanma ve küle dönme, çanda kulak kapatma, uzuv kopması. Liste kod deposunda `tools/mobs/README.md`. Trolün vuruş alanı yumruklarının indiği yere alındı, köpek koşusu yenilendi. Baran oynayıp onaylamadı. Kör olma, korku ve ikiye ayrılma için özel hareket yok.
- **31 Aralık 2026 — Yüzükler oyunda:** [PR #79](https://github.com/bsezgin3547-coder/sacred-grace/pull/79) birleşti. Fantasy Rings paketinden 19 yüzük (The One Ring hariç) kendi görseliyle düşer, takılır ve dükkânda görünür. Nadirlik ve ana stat `data/rings.json`, adlar `data/texts.json` içinde; ad ve değerler ilk öneri, Baran onaylamadı. F8 panelindeki "Bütün yüzükler" düğmesi hepsini çantaya koyar. Yerdeki düşen eşya hâlâ kutu, Windows denenmedi.
