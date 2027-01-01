# 12 · Kamera ve kontroller

[[Dizin]] · Karar defteri 0.21 / satır 204–213

**Kamera.** Normal oynanışta izometrik bakış açısı sabittir. Konuşma ve dükkânda kamera karşıdaki NPC’yi net gösteren üçüncü şahıs yakın planına geçer. [[22-Kesif]] Oyuncu kamerayı döndüremez. Fare tekerleğiyle sınırlı yakınlaştırma ve uzaklaştırma yapılır. Boss arenasında kamera hafifçe geri çekilir. Görüşü kapatan nesneler otomatik olarak saydamlaşır. Kamera sarsıntısı ayarlanabilir.

**Hareket ve nişan.** WASD, fareyle hareket ve oyun kolu desteklenir. Fareyle nişan imleç yönünü izler. Yakın hedefe hafif otomatik yönelme, hedef kilidi ve bossa kilitlenme isteğe bağlıdır. Marcus hareket ederken saldırabilir. Darbenin ağırlığını hissettirmek için saldırı sırasında hareket hızı çok az düşer. İksirlerin ayrı hızlı kullanım tuşları vardır.

**31 Aralık 2026 · Sağ tık saldırıya geçti.** Varsayılan hareket WASD. Fareyle yürüyüş ayarlarda durur; o seçenekte sağ tık yürütür, sağ tık saldırıları Shift+sağ tıkla yapılır. [[Savas]]

**Dash.** Hasar bağışıklığı vermez. Marcus normal saldırı animasyonunu kesip tehlike alanından çıkabilir. Bazı ağır saldırılarda ve ultide kısa iptal kilidi olabilir. [[20-Vurus]] ayrıntıları içerir. Geriye veya yana kaçarken yüzünü düşmana dönük tutabilir.

**Uygulama farkı · 28 Aralık 2026.** İncelenen prototipte data/balance.json içindeki dash_immunity 0,35 saniye. scripts/logic/world.gd bu süreyi player.immune alanına yazıyor. Dash kaynaklı bağışıklık kaldırılırken başka kaynakların sağladığı koruma süresi silinmemeli.


[[Kayit]] · [[Kapi-Savasi]]

**29 Aralık 2026 · Kullanıcı kontrol kararı.** Ayarlardan fareyle hareket veya WASD seçilebilir; tercih arena ve normal oyunda aynı ve kalıcı. Fare nişanı korunur. G-codex-002 bu altyapıyı uygular; oyun kolu daha sonra.


**30 Aralık 2026 · Kullanıcı test prototipi kararı (önceki sabit kamera kararının yerini bu denemede alır).** Fare tekerleği geniş zoom, orta tık varsayılan kameraya dönme, Ctrl+sağ fare basılı sürükleme yatay dönüş. WASD dash hareket yönünde, normal hareket koşu, diyalog yakın planına ve geri dönüşe smooth geçiş. Görüşü kapatan yüksek duvarın zeminden yaklaşık Marcus boyunun %120'sine kadar alt bölümü görünür; yalnız üst görüş engelleyici bölüm fade/cutaway. Çarpışma ayak izi görünür kalır. Ayrı etkileşim tuşu ile dungeon/bölge geçişi. [[G-codex-010]] ile prototip doğrulaması bekleniyor.

**31 Aralık 2026 · Kullanıcı onayı.** Serbest zoom ve Ctrl+sağ fare döndürme normal oyunda da açık kalır, F8 gerektirmez. Fareyle harekette sağ tuş basılı tutulunca karakter imleci canlı izler.

**1 Ocak 2027 · Baran'ın istekleri (kamera çalışması sürüyor).** poe2 ve Diablo 4 araştırılacak. Varsayılan uzaklık biraz daha geriden bakılabilsin, efektler net görünsün; Marcus sürekli tam ortada olmayabilir (emin değil). Ctrl+sağ tık yatayın yanında dikey açıyı da değiştirsin; orta tık varsayılana döndürsün. Merak için basit bir TPS modu denensin.
