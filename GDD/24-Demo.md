# 24 · İlk demo ve geliştirme sırası
[[Dizin]] · [[Durum]] · [[23-Performans]] · [[15-Rota]]

## 29 Aralık 2026 · Onaylanan kapsam
İlk demo yalnızca proje ekibinin sınırlarını görmek için hazırlanan, ana hikâyeden bağımsız bir oynanış prototipidir. Süre hedefi yok. Tek küçük alanda bir arena, küçük bir köy, kısa bir orman rotası ve küçük bir zindan bulunur. İlk çalışan bölüm arena olacak. Diğer alanlar aynı prototipe eklenecek.

Marcus oynanır. Miranda, Isolde ve Demether test kadrosuna dahildir. Hikâyede katılacakları zamanı beklemek gerekmez. Geçici hazır modeller kullanılabilir. Nihai model kalitesi, sinematikler, kilise açılışı ve Daybringer’a ulaşmak bu prototipin tamamlanma koşulu değildir. Herkese açık bir demo yayını planlanmadı.

## Önerilen geliştirme ve deneme sırası
| Adım | Oyun içinde yapılacak deneme | Yanıt aranacak soru |
|---|---|---|
| 1 · Arena | Aynı gruba uzaktan kılıçla gir, yaklaşınca baltaya geç, dördüncü vuruşu tokmakla tamamla. Dash ile normal saldırıyı kes. | Mesafe değişince hedef ve kombo kontrolü oyuncuda kalıyor mu? |
| 2 · Ekip | Aynı karşılaşmayı yalnız ve üç yoldaşla tekrarla. Miranda geride, Isolde korumada, Demether önde savaşsın. | Marcus’un katkısı ve düşman uyarıları hâlâ seçiliyor mu? |
| 3 · Köy | Bir tüccarla konuş, ganimeti sat, ekipman değiştir. | Yakın plan, envanter ve izometrik kameraya dönüş akıcı mı? |
| 4 · Orman | Köyden zindan girişine ilerle, bir pusuyla karşılaş. | Dar geçitte ekip takılıyor mu, ağaçlar görüşü engelliyor mu? |
| 5 · Zindan | Miranda mührü çözerken dalgaları durdur. Son odada bir boss dene. Ganimetle köye dön. | Koruma hedefi, boss uyarıları ve ödül anlaşılır mı? |

## İlk arena ölçümü
Öneri olarak, karşılaşmayı anında sıfırlayan bir kontrol ve aynı düşman dizilimini kullan. Önce küçük bir grupta saldırı geçişini dene. Ardından 20 ve 40 düşmanda ekip ve efektler açıkken kare sürelerini karşılaştır. Windows ve tarayıcı sonuçlarını ayrı kaydet. [[20-Vurus]] ve [[23-Performans]].

## Onaylanan arena içeriği
- Holy Sword, Holy Axe ve dördüncü vuruşta Warhammer, telekinezi, dev el, kutsal mühür, Holy Lightning, kılıç yağmuru, kanatlı dash, altı kanat dönüşümü ve ejderha ultisi. F8 üzerinden ileri güçlerin test edilmesi ana hikâyedeki açılma koşullarını değiştirmez.
- [[Emanetler|Üçüncü Göz]] için saldırı alanı önizlemesi belirlendi. Boss denemesinde sınanması önerilir. İlk arena sürümüne yetişmesi zorunlu değil.
- Altı düşman rolü ve bir boss. Yakın dövüşçü ile okçu için iskelet veya başka asker modeli kullanılabilir. Diğerleri kurt, iblis askeri, iblis büyücü ve büyük trol. Proje sahibi 3D varlıkları olduğunu belirtti. Dosyaların oyuna aktarılması, rig uyumu ve animasyonlar henüz doğrulanmadı. Boss kimliği açık.
- Taş döşeli arena, gotik mimari, meşale, sis ve ışıklandırma. Geçici karakter modelleri kullanılabilir. Saldırı hazırlıkları sis ve efektler açıkken de seçilmeli.

## F8 · Geliştirici paneli
Düşman türü ve 1–500 arası adet seçimi, Marcus’un rütbesi, yoldaş ekleme ve çıkarma, yetenek açma, ölümsüzlük, sonsuz stamina ve adrenalin, zamanı yavaşlatma, FPS ve performans, vuruş alanları ve yapay zekâ davranışlarını görüntüleme. 500 bir stres testi üst sınırıdır. Normal çatışma hedefi [[Dusman]] içinde. F8 tanılama çizimleri Üçüncü Göz’den bağımsızdır. Oyuncu görünümü test edilirken kapatılır.

## Boss denemesi · öneri
Aynı saldırıyı iki kez çalıştır. Göz kapalıyken hazırlık hareketi ve ses var, yerde alan işareti yok. Göz açıkken yalnız saldırının vuracağı bölge önceden belirir. İki denemede de darbe zamanı ve hasar alanı aynı kalır. Hazırlık kesilirse işaret anında silinir.

[[25-Devir]] · [[Acik-Kararlar]]

## 29 Aralık 2026 · Windows denemesi ve F8 kararı
F8 geliştirici paneli yalnız arena ile sınırlı kalmayacak; tüm oynanabilir alanlarda mevcut olacak. İç test sırasında açık, kalıcı hikâye ilerlemesini debug işlemleriyle kirletmemeli. Kontrol seçimi [[Kamera]]. Kullanıcının kutu görselli Windows arena denemesi yaklaşık 250 FPS sakin, 85 birimde yaklaşık yarısı, 185 düşmanda 60 FPS ve 220 civarında 30–40 FPS; görselde 219 düşman/220 birim, 40 FPS. Yan yana iki grup farklı tepki verebiliyor; kalabalık oyuncuda yığılıyor. Görev Yöneticisi “Yanıt vermiyor” gösterirken oyun çalışmaya devam ediyor (sebep doğrulanmadı). [[G-codex-002]] bu sorunları ve ortak altyapıyı ele alır. Model/VFX performansı ve minimum cihaz sonucu değildir.
