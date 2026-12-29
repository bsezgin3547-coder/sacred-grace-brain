# GitHub üzerinden ekip çalışması
[[Basla]] · [[Kurulum]] · [[Gorev-Sablonu]] · [[Rapor-Sablonu]] · [[Karar-Gunlugu]]

## Bir kez
Proje sahibi her sohbete [[Kurulum]] içindeki kimlik metnini verir. Roller sabit kalır, model değişebilir. Rol adı işin sahibidir. Aynı anda iki sohbet aynı rolü devralmasın. Kasa için varsayılan dal main. Kod için görev başına ayrı dal.

## Şef → görev
1. Proje sahibi iş istediğinde [[Durum]] ve ilgili rol kartını güncel main üzerinden oku. Bir rolün aynı anda tek aktif işi olsun. Son numaraya bir ekle, eski numarayı kullanma. Kapsamlar çakışıyorsa sırala.
2. Örnek beşinci görev için Gorevler/level/G-level-005.md oluştur. [[Gorev-Sablonu]] kullan. En fazla birkaç doğrudan kaynak, ölçülebilir kabul koşulu, izinli dosyalar ve kapsam dışını yaz.
3. Rol kartına aktif görev bağlantısını, panoya satırını aynı değişiklikte koy. GitHub’a kaydı doğrula. Proje sahibi ilgili sohbete “görev var” yazar.

## Uzman → rapor
1. Kendi rol kartını güncellemeden önce GitHub’dan en son sürümü oku. Aktif görev yoksa dur. Aynı numaranın raporu varsa tekrar çalışma. Sadece görev ve gerekli referansları aç.
2. Kartına “Çalışıyor” veya “Engelli” yaz. Koda dokunacaksan örnek dal sg/level-005. İş yarım kalırsa son çalışan commit ve kaldığın adımı kartına işle. Yeni sohbet oradan sürdürür.
3. Başarılı veya engelli sonucu Raporlar/level/R-level-005.md olarak [[Rapor-Sablonu]] ile yaz. Kartı güncelle ve rapora bağla. Kendi raporunu onaylama. Başka rolün notunu veya genel GDD’yi değiştirme. Tasarım önerilerini rapora yaz. Şefin kontrolünden önce ana dala kod birleştirme.
4. Kasa için yazma erişimi yoksa proje sahibine dosya yoluyla birlikte içeriği ver. Şef kaydettiğini doğrulayana kadar teslim bekler.

## Şef → kontrol
“Rapor var” dendiğinde rol belirtilmişse doğrudan o kartı aç. Belirtilmediyse panodaki açık görevlerin beklenen rapor yollarını kontrol et. Raporun işaret ettiği kod farkını, testleri ve varsa görüntüleri kabul koşullarıyla karşılaştır. Kota için rapor ve PR özetini temel al; yalnız şüpheli/kritik değişikliklere hedefli bak, kapanan kodu yeniden tarama. Kullanıcı 29 Aralık 2026 kararı: engel yoksa Şef ayrıca onay beklemeden merge yapar; güncel Windows paketi hazırlatır ve doğrulanmış indirme linki verir. Yayın ve oynanış testini ayrı kaydet. Görmediğin sonucu doğrulandı sayma.

Onayı görev dosyasının sonuna tarih ve kanıtla ekle. İade gerekiyorsa aynı kimlikle revizyon belirt. Uzman ilk raporu koruyarak R-level-005-r2.md gibi yeni dosya yazar. Kabulde kartın aktif bağlantısını temizle, son numarayı koru. Pano ve gerekiyorsa ilgili GDD notu ile [[Karar-Gunlugu]] kaydını güncelle. Eski görev ve rapor dosyalarını silme.

## “Neredeyiz?”
Panoyu ve yalnız açık işlerin rol kartlarını, yeni raporlarını ve ilgili PR durumunu kontrol et. Tarih, kabul edilenler, çalışanlar, kontrol bekleyenler, engeller, proje sahibinden gereken karar ve sıradaki adımı bildir. İstenen oranda kabul edilen / kapsamı belirlenmiş demo görevleri sayısını ver. Payda yoksa yüzde verme. Kapanan işleri yeniden tarama.

## Yazma düzeni
Ortak sayfaları şef, uzmanlar yalnız kendi kartları ve raporlarını yazar. Bunlar ekip kurallarıdır, GitHub erişim kısıtı sağlamaz. Her yazımdan önce güncel sürümü al. Çakışmada başka birinin değişikliğini ezme. Şef önemli kararı o konuşmada ilgili nota kaydeder ve dosya yolunu bildirir. Gündem değişince kısa devir bırak. Sohbetler birbirini otomatik uyandırmaz.
