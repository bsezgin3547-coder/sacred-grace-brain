# Sacred Grace · Durum
[[Basla]] · [[Dizin]] · [[Karar-Gunlugu]] · [[Acik-Kararlar]]

**Son güncelleme: 2 Ocak 2027.** Yeni sohbet önce yalnız bu sayfayı okur, sonra yalnız işinin GDD sayfasına gider. İşi biten ya da karar alan sohbet burayı kısaca günceller; ayrıntı rapora, eski satırlar [[Durum-2026-12-28-31|arşive]] gider.

## Nerede duruyoruz
Yalnız Windows, Godot 4.8. Oynanan: arena, geniş graybox demo haritası ve mağara. Demo hâlâ prototip; Baran oynayıp düzeltme listesi yazdı (1 Ocak).

## Biten (kodda, çoğu Windows'ta denenmedi)
- **Dövüş:** sol/sağ tık düzeni, 6 kanat saldırıları, çan, beyaz alev (ilk deneme); bütün yeni kutsal efektler ve yetenekler oyunda (PR 71, 77, 83). Hasar, süre ve bedeller geçici. [[Savas]]
- **Hareket:** yumuşak ruhani binek, iki dash, kanatla süzülme, sol elde dua kitabı (PR 90). Ayrıntı aşağıdaki açık kararlarda. [[Kamera]]
- **Yeni yetenekler:** Son Hüküm (infaz ultisi) ve 4 kutsal klon (PR 94, [[R-infaz-klon-001]]). Tuşu Tab'dan atanır; senfoni bekleniyor.
- **Arayüz:** Tab yetenek ağacı, tuş atama, sade HUD (PR 81).
- **Kamera:** zoom ve Ctrl+sağ tık döndürme her haritada (PR 62).
- **Karakterler:** Marcus yeni gövde, kutsal kol ve kıyafetiyle, boy 1,82 m (PR 88, [[R-marcus-oyunda-002]]), Isolde geçici kıyafetle (PR 78), Miranda kaba hâliyle (PR 85) oyunda. Diyalogda jest ve mimik (PR 67).
- **Düşman ve eşya:** uçan iblis, trol, cehennem köpeği, kurt ve ortak tepkiler (PR 74, 75); 19 yüzük (PR 79); okçu siper davranışı (PR 59).
- **Astek demo mobları:** zombi (düz), boynuzlu iblis (elit) ve Malgorath (boss, yeşil efektli beş saldırı) arenada (PR 96, [[R-demo-moblari-001]]). Sayılar geçici, Baran bakmadı.
- **Yoldaş yapay zekâsı:** dizilim, F1–F4, ortak saldırılar, replikler, düşman hedef önceliği, görünmez suikastçı ([PR 93](https://github.com/bsezgin3547-coder/sacred-grace/pull/93)). Sayılar geçici. [[Yoldas-AI]]
- **Altyapı:** demo FPS düzeltmesi (PR 63), bölge pişirme ve denetim araçları, asset lisans listeleri (PR 69).
- **Yükleme ve "Yanıt vermiyor":** Windows uyarısının nedeni Godot 4.8 hatasıydı, küçük kütüphaneyle giderildi (gerçek Windows'ta denendi). Sahne geçişleri `Curtain.travel` ile: perde hemen açılır, arkada yükler; moblar ve efektler perde arkasında derlenir ([PR 103](https://github.com/bsezgin3547-coder/sacred-grace/pull/103)). Yeni sahne ya da efekt ekleyen bu yolu kullanır. 1050 Ti'de Baran denemedi.
- **Hazır ama oyuna bağlı değil:** arazi, atmosfer, decal, mağara paketi, çevre objeleri, sivil kıyafet kataloğu, materyaller. Çoğu görsel onay bekliyor.

## Süren
| İş | Not |
|---|---|
| **Astek demo bölümü** | Yeni ana iş; Bölüm oynanıyor (ekip, moblar, Malgorath, yeşil taş); giriş sahnesi eklendi (replikler taslak); eski demo silindi; build-72 Baran'ın isteğiyle çıkarılıyor. [[26-Astek-Demo]] |
| Kutsal yetenek düzeltmeleri | Baran'ın 1 Ocak listesi. [[Yetenek]] · [[Savas]] |
| Kamera | [[Kamera]] |
| Arayüz ve küçük ayarlar | [[Arayuz]] |
| Demether görünüm düzeltmesi | Baran'ın onayını bekleyecek; mağaza taslağı [PR 68](https://github.com/bsezgin3547-coder/sacred-grace/pull/68) |

## Sırada
1. **Yoldaş ince ayarı:** Baran oynadıktan sonra; taslak repliklerin onayı. [[Yoldas-AI]]

## Baran'dan beklenen
- Açık tasarım soruları: [[Acik-Kararlar]] (en başta zıplama, dash bedelleri ve kitabın duruşu).
- Görsel onaylar: Miranda'nın son görünümü, Isolde'nin yüzü ve kıyafeti, yeni efektler, asset mağazasındaki paketler.
- Yükleme ekranı görselleri (Baran verecek).
- Son Hüküm: hikâye boss'u %15 altında ölsün mü (şimdilik hayır), senfoni dosyası.
- Windows çizici ölçüm dosyası (`CiziciOlcumu`, [[R-renderer-lab-001]]).

## Açık PR'lar (sacred-grace)
68 Demether · 65 Marcus savaş zırhı (görsel onay) · 76 sonbahar ağaçları · 60 ikonlar · 58 Miranda LOD · 57 düşman modelleri · 36 köy modülleri · 24, 19, 15 eski karakter editörü işleri.

## Bilinen sorunlar ve kurallar
- Gerçek Windows ekran kartında FPS ölçülmedi. Baran (1050 Ti) kalabalık dövüşte düşüş görmedi, GPU %55–75.
- Miranda: hareket ederken çorap altından ten görünüyor, saç çizgisi kırık.
- Yayından önce değişmeli: Marcus ve Isolde saçı (Yasak lisans), kurt gövdesi (kaynağı belirsiz). Künye ekranı yok.
- Exe yalnız Baran isteyince "Windows sürümü" iş akışı elle çalıştırılarak çıkar.
- Görsel onayı olmayan ana karakter ve asset kalıcı değiştirilmez.

## Bağlantılar
[Oyun deposu](https://github.com/bsezgin3547-coder/sacred-grace) · [Raporlar](Raporlar) · [[24-Demo]]
