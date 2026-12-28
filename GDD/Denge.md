# 08 · Savaş dengesi ve çark kombinasyonları

[[Dizin]] · Karar defteri 0.21 / satır 113–164

### Hedef statlar

- Saldırı gücü ve hızı, kritik şansı ve hasarı, alan büyüklüğü, zırh delme, element hasarı.
- Maksimum HP, zırh, büyü direnci, hasar azaltma, can yenilenmesi, can çalma, element dirençleri.
- Hareket hızı, maksimum stamina, stamina yenilenmesi, adrenalin kazanımı, dash yenilenmesi, şans, ruh kazanımı.

### Hasar

| Rütbe geçişi | Önceki kademeye göre artış | Çarpan |
|---|---:|---:|
| B− → B ve B → B+ | her adımda %10 | ×1,10 |
| B+ → A− | %35 | ×1,35 |
| A− → A ve A → A+ | her adımda %10 | ×1,10 |
| A+ → S | %75 | ×1,75 |
| S → SS | %150 | ×2,50 |
| SS → SSS | %250 | ×3,50 |
| SSS → X | %500 | ×6,00 |

İlk denge değerleri. Rütbe çarpanını yalnızca bir kez uygula. Örneğin A− → A+ geçişi ×1,21 verir. Kritik şansı %5 başlar ve %100 ile sınırlıdır. Başlangıç kritik isabeti normal vuruşun %150’sidir. Ekipmanla toplam %400–500 hedeflenebilir. Kesin kritik hasar tavanı açık.

### Kaynaklar ve HUD

Büyük küre HP, uzun bar stamina, üç baklava dash, beş yuvarlak yuva adrenalin küreleri, kavisli bar dönüşüm ve Üçüncü Göz içindir. Yetenekler 1 veya 2 küre harcayabilir. Ejderha ultisi için başlangıç önerisi 4 küredir. Normal saldırı az stamina harcar. Yenilenme, harcama durduktan çok kısa süre sonra başlar. Ana iyileşme kaynağı can iksiri, pasif yenilenme düşüktür.

### Çark kombinasyonları

Yalnız pozitif çark yuvaları sayılır. Kilitli pozitifler dahildir. Ekipman ve negatif yuvalar sayılmaz. Aynı etkinin daha güçlü sürümü öncekinin yerini alır. Farklı etkiler birlikte çalışır. İlk deneme için stamina kombinasyonu maksimum stamina üzerinden sayılacak.

| Stat | 3 kopya | 5 kopya |
|---|---|---|
| Can çalma | Öldürmede maksimum HP’nin %2’si | %5’i, toplam %7 olmaz |
| Maksimum stamina | Normal saldırı ücretsiz | Ayrıca yetenek stamina maliyeti %20 azalır |
| Kritik şansı | Her 5. saldırı garantili kritik | Her 3. saldırı garantili kritik |
| Saldırı hızı | Her 6. saldırıda ek vuruş | Her 4. saldırıda ek vuruş |
| Hasar | Elitlere %15 ek hasar | Ayrıca bosslara %20 ek hasar |
| Maksimum HP | Düşük canda geçici bariyer | Güçlü bariyer |
| Zırh | Darbe alınca geçici savunma | Ayrıca yakın düşmanlara hasar yansıtma |
| Hareket hızı | Dash sonrası kısa hızlanma | Ayrıca dash sırasında savaşmayan illüzyon |
| Adrenalin kazanımı | Kritikler ek adrenalin verir | Ayrıca öldürmeler ek adrenalin verir |
| Şans | Ek ganimet ihtimali | Ayrıca yüksek nadirlik ihtimali artar |
| Ruh kazanımı | Elitlerden ek ruh | Ayrıca bosslardan iki kat ruh |

### Boss süresi

Denk güçte 1–2 dakikada biten boss hedeflenmiyor. Önemli bosslar 10 dakikadan uzun sürmeli. Can değerleri milyarlara çıkmamalı. Dengeyi kukladaki tek kombo yerine gerçek çatışmada yoldaşlar dahil sürdürülen hasarla ölç. Denk güçte hedef süreler mini boss 3–5, normal 5–8, ana hikâye 8–12, efsanevi 12–18, final 15–20 dakikadır. Önemli ana hikâye bossları 10 dakikayı aşar. Süreler test hedefidir.

### Prototiple farklar · 28 Aralık 2026

[Stat havuzu](https://github.com/bsezgin3547-coder/sacred-grace/blob/main/data/balance.json) hasar, HP, hareket hızı, saldırı hızı, menzil, zırh, kritik şansı, can çalma, XP ve altın kazanımı içeriyor. Menzil ile alan büyüklüğü ayrı. Klasik XP hâlâ etkin. XP yerine ruh kazanımı kararı eski kayıtlar ve küpe ana statı gözetilerek ele alınmalı. Ekipman rastgele özelliklerini çark havuzundan çekiyor. Statları hangi kaynağın verebileceğini ayrı tanımlamak ve tüm statları savaş hesabına bağlamak gerekiyor. Normal saldırı kritik çarpanı ×2, başlangıç kritik şansı bonuslara bağlı. Stamina her güncellemede yenileniyor. 5 küre ve 3 dash tanımlı. Dönüşüm süre ile çalışıyor. Ortak Üçüncü Göz tüketimi ayrıca doğrulanmalı.


[[Yetenek]] · [[Arayuz]]
