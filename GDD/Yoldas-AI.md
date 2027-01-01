# 04.2 · Yoldaşların savaş davranışı

[[Dizin]] · Karar defteri 0.21 / satır 70–76

- Yoldaşlar genellikle bağımsız savaşır. F1–F4 basit taktik komutlara ayrılır. Örnekler “Burada dur”, “Beni koru” ve “Şuraya saldır”. Miranda hangi duayı ne zaman okuyacağına kendisi karar verir. Oyuncu belirli bir dua isteyemez.
- Her yoldaşın ayrı can çubuğu vardır. Canı sıfıra düşen yoldaş karşılaşma bitene kadar baygın kalır. Yoldaşlar hikâyedeki gelişmeler ve Marcus’un verdiği ekipmanlarla güçlenir.
- Demeter SS rütbesini korur. Başlangıçta Marcus’un deneyim kazanması için gücünü bilinçli olarak sınırlar. Zaman zaman ekiple daha sonra buluşmak üzere ayrılır ve bazı çatışmalara katılmaz. Beş gün sonra buluşmak örnek bir süredir.
- Bazı boss karşılaşmaları bire bir düellodur. Diğerlerinde yoldaşlar savaşabilir.


[[Iliskiler]] · [[Dusman]]

## Baran kararları · 1 Ocak 2027
- **Miranda'nın iyileştirme yeteneği yoktur.**
- **Dövüş düzeni.** Miranda durup dua eder, Isolde onu korur; Marcus ve Demether önde savaşır. Marcus yoldaşları F1–F4 ile yönlendirir (komut dağılımı [[Acik-Kararlar]]).
- **Marcus → Demether.** Marcus rakipleri yerine mıhlarsa Demether hızla gelip saldırır ve "Aferin evlat" gibi bir replik söyler.
- **Demether → Marcus.** Demether rakipleri havaya fırlatırsa "Sende, evlat!" (Baran'ın yazdığı: "sende evlat"; sıra sende anlamında) gibi bir replik söyler; Marcus havadakilere saldırıp ek hasar verir.
- **Uyarı.** Görünmez düşmanlar saldırırken Miranda arkadan uyarabilir.
- Düşman hedef önceliği [[Dusman]] sayfasındaki gibidir.

## Oyunda · ilk sürüm ([PR 93](https://github.com/bsezgin3547-coder/sacred-grace/pull/93), sayılar geçici)
- **F1** serbest · **F2** imlecin yerinde dur · **F3** beni koru · **F4** imleçteki düşmana ya da yere saldır, bitince serbest. F2'de Demether mıhlananlara koşmaz. F4'te Isolde Miranda'nın yanında kalır.
- **Miranda duası:** susturmayı ve kötü etkileri kaldırır; canı %70 altındakine kalkan; hasara %15; dört ve üstü düşmanı ya da kendisine dalanı 3 sn kör eder (boss hariç). Dövüşmez, iyileştirmez.
- **Uyarılar:** görünmezi açığa çıkarır, arkadan geleni ve boss'un alan darbesini haber verir.
- **Mıhlama:** Demether 14 m içindeyse koşar, mıhlananları biçer. **Havaya fırlatma:** iki ya da daha çok düşman dibindeyse, 9 sn'de bir; Marcus havadakine %50 fazla vurur.
- **Taslak replikler** (onay bekliyor) oyun deposunda `data/barks.json`, "taslak" altında.
- Miranda için fikirler, yapılmadı: kül askerlerinden koruma halkası, mıhlananları beyaz alevle yakan dua, Marcus'la ortak dua.
