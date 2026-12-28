# 06 · Ordu ve büyük savaşlar

[[Dizin]] · Karar defteri 0.21 / satır 89–102

**Kadro ve kayıplar.** İlk denemede Marcus’un emrinde yaklaşık 20 sıradan iblis askeri düşünülüyor. Yeni askerler zindan tamamlandığında kadroya katılır. Aynı zindanda hemen kullanılamazlar. İblis askeri satın alma ve başka bir orduyu topluca ele geçirme yok. Belirli bir iblisin askerlerini kazanmak için özel hikâye görevleri olabilir. Sıradan askerlerin kaybı kalıcıdır.

**Sahaya çıkış.** Tam ordu yalnız özel büyük savaşlara katılır. Bazı zindanlarda küçük bir birliğe izin verilmesi düşünülüyor. Girişte asker sınırı gösterilir. Oyuncu tür ve sayı seçer. Örnek sınırlar 5 veya 20 askerdir. Oyuncu seçtiği birlikle içeri girebilir veya önden gidip daha sonra maskeyle işaret verebilir. Askerlerin fiziksel geliş yolu henüz açık.

**Büyük savaşlar.** 100 ve 500 asker farklı test ölçekleridir. Hedef, yüzlerce askerin aynı çatışmaya fiilen katılması. Binlerce asker uzun vadeli bir olasılık. Kadro sınırı, sahadaki toplam sayı ve aynı anda ayrıntılı simüle edilen sayı ayrı ayrı ölçülecek. Saldır, savun, geri çekil ve bölgeyi tut komutları denenebilir.

**Seyahat seçenekleri.** Büyüyen birlik için ek araba maliyet getirir. Çok büyük birlikler uzaktan takip edebilir veya belirlenmiş yerlerde Morvane’in havadan vereceği işareti bekleyebilir.

### Teknik karar · Sürü ve Spatial Grid

Lider ortak hedef ve taktik kararı verir. Üyeler hareketlerini ve saldırılarını ayrı uygular. Düşmanların üst üste binmesini önleyen sistem, yakın çiftleri bulmak için XZ düzleminde hücreler kullanıyor. [daf9bd1 ölçüm raporuna](https://github.com/bsezgin3547-coder/sacred-grace/blob/daf9bd1/docs/KALABALIK_SAVAS.md) göre başsız Godot'ta 40 düşmanda yaklaşık 0,1 ms ek maliyet var. 500 düşmanla normal savaşta düşman güncellemesi 19,1–19,7 ms'den 5,3–5,9 ms'ye indi. Yoğun kümenin en kötü karesi 29 ms'den 43–45 ms'ye çıktı. Web ve görsel maliyetler ölçülmedi. 500 birimlik oynanış hedefi henüz doğrulanmadı.


[[Dusman]] · [[Yetenek]]

Bölgesel insan alımı ve orduya katılma seçeneği [[22-Kesif]] içinde.
