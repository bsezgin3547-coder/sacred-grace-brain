# G-codex-009 · İlk gerçek yarı açık demo haritası
30 Aralık 2026 · Atandı · Codex · Dal sg/codex-009

## Amaç
G-codex-008 ile tamamlanan bağlantılı demo altyapısına gerçek, özgün, izometrik dark fantasy 3D çevre tasarımı kazandır. Ana hikâyeden bağımsız oynanabilir test bölgesi. Mevcut sahneleri ve sistemleri yeniden kullan, geçici çevreyi kaliteli asset yerleşimiyle değiştir. Windows masaüstü. Kaynak: GDD/24-Demo.md, GDD/Dunya.md, G-codex-008 raporu ve oyun docs/codex-008/README.md.

## Asset kaynakları
- Mevcut zemin PBR (assets/materials/ground), forest01 (40 sahne), Vesper (assets/materials/gothic01, 36 sahne), Hollow (assets/cave01, 53 sahne) ve oyun içi diğer ilgili kaynaklar.
- Kullanıcının ekleyeceği gothic_godot_part1 ve gothic_godot_part2 arşivleri: önce yerel dosya yapısını ve lisans/menşei bilgisini incele, mevcut depodakilerle karşılaştır. Gerçekten eksik ve uygun parçaları kontrollü ithal et; yolları, materyalleri, ölçek ve pivotları düzelt. Aynı asset kopyalama, eski proje ayarlarını/ana kodu üzerine yazma, gereksiz kaynak/önizlemeleri Windows paketine ekleme. Erişim yoksa mevcut kütüphaneyle devam et, eksikliği raporla. Uygun lisans/izin bilgisi belirsiz üçüncü taraf parçaları dahil etme.
- Gerektiğinde eksik gerçekçi bağlantı parçalarını özgün olarak oluştur; ana odak yeni kit üretimi değil sahne kompozisyonu.

## Dört bölüm
1. **Gotik başlangıç köyü:** organik sokaklar ve meydan, kuyu, han, demirci, tüccar, küçük kilise/şapel, mezarlık, yaklaşık 10–15 farklı görünümlü yapı. Mevcut NPC, kamp/han, tüccar, yoldaş diyalogları için erişilebilir noktalar. Girişler/kapılar okunur. Gerektiğinde birleşik modüller; her bina içi zorunlu değil.
2. **Karanlık orman:** köyden yürüyerek devam edilen ana yol, yan patikalar, açıklıklar, dere/köprü, terk edilmiş kamp ve mevcut pusu/savaş grupları. Ağaç dağılımı doğal, aynı assetlerin desen tekrarları kırılmış. Araç güzergâhı ve dönüş noktaları korunur.
3. **Yıkık manastır:** ormanın yan kolunda gotik yıkıntı, mezar, sütunlar ve geniş elit karşılaşma avlusu. Mevcut elit rolü veya geçici proxy; düşman uzmanının işiyle çakışma yok. Köy–orman–manastır bağlantısı fiziksel ve geri dönülebilir.
4. **Yer altı mağarası/maden:** Hollow varlıklarıyla ayrı yüklenen zindan, okunabilir doğal giriş, tünel, maden galerisi, yer altı suyu ve geniş açıklıklar, mühür/koruma bölümü ve boss odası. Mevcut dungeon akışı ve boss davranışı korunur. Boss modeli uzmanının alanına girme. Çıkış tekrar ana dünyaya döndürür.

## Kompozisyon ve dolaşım
- Ana alan için hedef bir uçtan diğer uca 3–5 dk normal yürüme (mağara hariç); kesin metreyi mevcut hareket hızına göre belirle. Köy–orman–manastır mümkünse kesintisiz; mağara ayrı sahne. Gerçekçi ölçek, yeterli savaş açıklıkları, topografya, doğal harita sınırları; düz kare platform, siyah boşluk, görünmez keyfi duvar veya tek sıra ev görünümünden kaçın. Haritanın bütünü oyun içinden erişilebilir.
- Ana yol ve alternatif patikalar, keşif noktaları, belirgin siluet/landmarklar, harita rotası ve geri dönüşler. Mevcut RouteMap/minimap, Grim yolculuğu, kamp/han, F8, kayıt, görünüm ve parti geçişleri çalışmaya devam etsin. Arena bağımsız kalır.
- İzometrik ARPG okunabilirliği: göz hizasına giren ağaç, çatı, duvar ve mağara tavanı için görünürlüğü çöz (fading/occlusion/uygun yerleşim), zemin ve karakter gözle ayırt edilir. Düşman saldırı telegraphları kapanmaz. Karanlık atmosfer, sıcak yerel ışıklar, yumuşak sis, doğru gölge, su yüzeyi ve ortam detayları; gece/gündüz mevcut sistemle uyumlu. Nihai sinematik/asset renderı değil gerçek Godot oynanış görüntüsü.

## Teknik ve kapsam
- Godot sahnelerini modüler, düzenlenebilir ve ayrı bölgeler olarak tut; statik collider, navigasyon, yoldaş takip/toparlanma, spawn ve araç geçişlerini doğrula. Mevcut LOD, materyal paylaşımı, MultiMesh ve uygun görünürlük/occlusion kullan, gereksiz shader/geometri ve draw call artışını önle. Tek kare render yerine gerçek hareket halinde kontrol. Mevcut hedef donanımda ölçüm yapılmadıysa FPS iddiası yok.
- İzinli: demo çevre sahneleri, bölge/asset yerleşim ve import, navigasyon, görünürlük/optimizasyon, gerekli minimal entegrasyon. Kapsam dışı: yeni hikâye veya GDD, dövüş/boss/mob/VFX/SFX/CharMorph geliştirmesi, mevcut çalışan sistemlerin yeniden yazılması. Ortak dosya değişikliği gerekiyorsa minimal tut ve raporla.
- Önce köy ve orman; sonra manastır ve mağara. Dört bölümün hepsi oyun içinde oynanır, yalnız vitrin sahnesi teslim etme. Kalite adet/harita büyüklüğünden daha önemli.

## Kabul/teslim
- Ana menü Demo Rotası üzerinden gerçek haritada oynanabilsin; köy–orman–manastır–mağara–köy hedefli turu, yoldaş geçişi, rota/araba, kamp, F8 ve kayıt kontrolü. Mevcut savaş ve görünüm sistemi bozulmasın. Kısa hedefli kontroller, Windows x64 export.
- Dört bölümden en az bir izometrik oynanış ekranı, yakın planlar ve bütün bölge yerleşimini gösteren üstten plan; gerekirse kısa video. Görselleri gerçek oyun çıktısından al, görsel sorunları teslimden önce düzelt. Kullanılan paketler, yeni importlar ve eksikler, ölçülen draw calls/perf koşulları, testler ve kullanım adımları raporlansın.
- Ayrı PR ve Raporlar/codex/R-codex-009.md, Ekip/Rol-codex.md güncellemesi. Merge Şef'e bırakılır. Web ve mobil test yok; kota için gereksiz tam test matrisinden kaçın.

## Şef kabulü
Prototip kabul. PR #22 main merge a044a69, [[R-codex-009]]. Rapor ve değişen dosya kapsamı incelendi. Köy–orman geçişi ayrı, arazi hareketi düzlemsel; fiziksel Windows ve görsel onay ayrıca bekliyor.
