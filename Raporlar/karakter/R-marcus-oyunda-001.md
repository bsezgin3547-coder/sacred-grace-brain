# R-marcus-oyunda-001 · Marcus oyunda
[[Durum]] · 31 Aralık 2026

**Teslim:** [PR #66](https://github.com/bsezgin3547-coder/sacred-grace/pull/66). Oynanan Marcus onaylı yüz ve saçı, aynı kimlikten üretilen gövdeyi ve sivil kıyafetleri kullanır. Eski Marcus modeli köylü olarak kaldı.

**Hareket durumu**

| Hareket | Durum |
|---|---|
| Bekleme, sekiz yönlü yürüme ve koşu, depar, atılma | Oyunda |
| Üç balta vuruşu, çekiç, uzak saldırı; elin silahı tutması | Oyunda |
| Darbe alma, düşme, ölüm | Oyunda (önceden bağlıydı) |
| Konuşma jestleri ve yüz mimiği | Oyunda, diyalog ekranında ([PR #67](https://github.com/bsezgin3547-coder/sacred-grace/pull/67)) |

**Eksik veya zayıf klipler**
- `idle_combat_loop`: ayaklar fazla açık; oyunda normal beklemeyle karıştırılarak kullanılıyor.
- `throw_object`: atıştan sonra gövde öne çökük kalıyor; uzak saldırıda ağır tek el vuruşu kullanıldı. Gerçek bir "ileri fırlatma/uzaktan vuruş" klibi yok.
- Kılıç ve kalkan eldeyken koşu yok; koşular boş ellidir.
- Mob koşusu yok: kütüphanedeki koşuların tamamı normal insan. Eksikler: ağır/iri düşman koşusu, topallayan yürüyüş, dört ayak veya çömelik koşu, saldırarak koşma, yaratık bekleme ve pençe saldırısı.
- Düşmanlar henüz kutu ya da 3B asker olduğu için bu klipler onlara bağlı değil; önce iskeletli düşman modeli gerekir.

**Kararlar:** Boy 1,81 m kaldı. Kuşanılan kılıç sırtta kınında durur, çünkü vuruşları kutsal silahlar yapar. Üst katman kıyafet yalnız derinlikte öne alınır.

**Ölçüm (demo rotası, yazılımsal çizim):** üçgen 77 bin → 93 bin, görünüm güncellemesi 0,20 → 0,41 ms.

**Denendi:** 12 ilgili test ve oyun içi görüntüler. **Denenmedi:** Windows ve gerçek ekran kartı.

**Bilinen:** Köylü ve yoldaş başlarında mimik şekli yok; konuşurken yalnız çene, göz, baş ve elleri oynar. Çok yakında koltuk altı kıvrımı köşeli. Saç CC BY 4.0; yayında yapımcı (zHairezt) künyede anılmalı, oyunda henüz künye ekranı yok. Sakal ve yeni saç ertelendi. Kıyafet paketi görsel onay bekliyor.

**Konuşma sahnesi (PR #67):** Konuşan jest ve mimikle söyler, dinleyen tepki verir, kamera konuşana döner. Sürdüren seçenekte Marcus cümlesini söyler, tıklama geçer. İfade ve jestler `data/dialogues.json` satırlarında. Yelekten çıkan gömlek düzeltildi.
