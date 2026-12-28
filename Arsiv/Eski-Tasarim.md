# Eski-Tasarim · tarihsel kaynak

> Eski sürüm. Güncel kararlarla çelişen bilgiler içerir.
[[Dizin]] · Karar defteri 0.21 / satır 374–452

> [!warning] Tarihsel kaynak
> Aşağıdaki metinlerde eski rütbeler, 2000 yıllık döngü ve önceki oyunun olayları bulunur. Çelişkide yukarıdaki kararlar geçerlidir.

### Not 1
~~~~text
Diablo tarzı izometrik pov hack & slash bir oyun yapmak istiyorum .

Classlar yok tek oynanabilir bir karakterimiz var ,range büyücü tarzı kutsal holy saldırılar,alan kontrollü ae saldırıalr vs yapıyor, oyuncun yoldaşları var onlarında kendi savaş mekanikleri var bu yoldaşlar oyun ilerledikçe artıyor,bir maske var o maskeyle askerler özel kendi bossunu vs kendisiyle savaşmak için çağırabilyor yani summon mekaniğide var.

Evrende herkesin kabul ettiği bir harf rank sistemi var "D-,D,D+,C-,C,C+,B-,B,B+,A-,A,A+,S,SS,SSS,X ""s ten sonra +  yok "
sayıların tatmin etmesi açısından oyuncu her iç kademe atladığında % 10 gibi bir hasar artışı olurken ,Harf atladığında %30 40 arası artış olur bunu dengeleriz sonra,X ler evrende 10dan az ,SSS ler 25 civarı ,SS ler 50 den fazla , S ler 150 civarıdır,yani oldukça nadirler diğerleri daha sıradandır A olanlar elit sayılabilir.

her birinin clası var tank , büyücü , destek , düelistsavaşçı,özel sınıf (oyuncu bu sınıfta kendine has uniqe özllikleri olan).
........................................................

sayılar oyun ilerledikçe oyun başından çok farklı büyüklülte olmalı , oyun sonu artık birkaç milyon hasar verme olayı olmalı oyun başı birkaç bin iken ,örnek oyun başı full combo 15k hasar oyun sonu 4 milyon gibi. 
3 farklı güçlenme yolu var stat çarkı (statları arttırır ), skill ağacından yeteneğin düğümünü arttırma , üzerindeki takıların verdikleri vs .
oyuncunun harf artışı bütün speclerinin ortalaması bir sayı olur onunda bir harf karşılığı olur o arttıkça harfte yükselir.
• Zincirleme Katlama: Örneğin; 1. düğüm vuruş hızını artırır, 2. düğüm her 3. vuruşun kritik olmasını sağlar, 3. düğüm ise kritik vuruşların yakındaki düşmanlara sıçramasını tetikler. Küçük bir ağaçta bile bu üçü birleştiğinde ekrandaki sayılar katlanarak büyür.

2. Hasar Sayılarının Görsel Sunumu (Floating Combat Text)

Sadece sayının büyümesi yetmez, oyuncunun o sayıyı okuması ve hissetmesi gerekir:
• Dinamik Yazı Boyutu ve Rengi: Normal vuruşlar küçük ve beyaz çıkarken; kritik vuruşlar kırmızı ve 1.5 kat büyük yazı tipinde mobun üzerindeç çıksın ,bir crit efektide olur .
Sayı Kısaltma ve Sıçrama Animasyonu: Sayılar büyüdükçe 15.4K, 1.2M gibi formatlara geçsin ve ortaya çıkarken hafifçe büyüyüp küçülen (pop-up) bir animasyonla düşmanın üzerinden yukarı doğru sıçrasın.

• Hasar Biriktirme (Damage Accumulation): Çok hızlı vuruşlarda ekranda okunmayan 50 tane 100 yazısı çıkarmak yerine, kısa sürede verilen hasarı tek bir büyüyen sayıda (100 -> 450 -> 1.200!) toplayarak göstersin ama combonun total puanı olduğu belli olsun

Kombo Sayacı (Hit Streak): Düşmanlara vurdukça sağ üstte veya karakterin yanında yükselen bir sayaç (örneğin x5, x50, ) koy ve her 20 kombo basamağında saldırı hızını veya kritik şansını anlık artır.
 




........................................................

Kopya ve Yankı Mekanikleri: "Saldırıların %25 şansla 0.2 saniye sonra aynı noktaya %70 hasarla bir kez daha vurur" gibi mekanikler, hem yeni animasyon çizme yükünü ortadan kaldırır hem de ekrandaki hasar sayılarını ikiye katlar.
gibi skill tree seçimleri olabilir, her yeteneğe aynı zamanda artıda basılabilir düğümleri olur saldırı gücü ,krit şanıs, saldırı hızı vs gibi . 
        
........................................................

kontroller 3 türlü olucak wasd ile hareket, mouse ile hareket, oyun konsol kolu olucak. 



• Görsel geliştirme Odak Noktası: Akıcı yetenek efektleri (VFX), statları yükseltip daha yüksek hasar vurmak ,kalabalık düşman birimleri mob olarak, epic bosslar, tatmin edici vuruş hissi (game feel), akıcı karakter kontrolleri 




• Anında Tepki: Oyuncu saldırı animasyonunun ortasındayken bile kaçınma (dash/dodge) tuşuna bastığında animasyonu iptal edip karakteri hemen hareket ettirebilmelidir (Animation Canceling).
• Çarpışma Kutuları (Hitbox) Cömertliği: İzometrik açıda derinlik algısı zor olabildiği için oyuncunun saldırı alanlarını (hitbox) görselden biraz daha geniş, düşmanlarınkini ise biraz daha dar tutmak oyunu daha adil hissettirir


•Silüet ve Renk Kontrastı: Ekranda onlarca düşman ve büyü efekti varken oyuncunun kendi karakterini, düşman saldırılarının alan işaretlerini (telegraph) ve yerdeki eşyaları anında ayırt edebilmesi şarttır.
...........

• Sadece Sayısal Artış Olmayan Eşyalar: "+5 Hasar" veren bir kılıç yerine, "Her 3. vuruşta etrafa ateş dalgası yayar" gibi oynanışı değiştiren özellikler oyuncuyu oyuna bağlar.
• Ödül Temposu: Düşman kes -> Daha iyi eşya/yetenek bul -> Daha güçlü düşmanları daha hızlı kes döngüsünün oyuncuya sürekli gelişim hissi vermesi gerekir.
















~~~~
