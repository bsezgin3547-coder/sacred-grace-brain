# R-combat-reactions-001 · Hasar tepkileri, ölüm ve kan
- Görev ve tarih — Proje sahibinin doğrudan görevi (Dalga 2, Görev 7), 30 Aralık 2026.
- Sonuç — Tamamlandı, main'e birleştirildi: [PR #40](https://github.com/bsezgin3547-coder/sacred-grace/pull/40).
- Kapsam — Yönlü hafif/ağır darbe, sendeleme, sersemleme, düşme, kalkma, savrulma; devrilme, dizüstü çökme, savrulma ve ragdoll ile ölüm; ceset ömrü; kan damlası ve zemin lekesi. Kutu, 3B asker, toplu çizilen asker ve ortak iskeletli gövdede çalışır.
- Kurallar — Hasar, süre ve kontrol değişmedi; `demo_bench` iz değerleri önce/sonra aynı. Görünüm yalnız yeni `World.struck` sinyalini dinler.
- Teknik karar — Oyunda fizik gövdesi yok; ragdoll 15 noktalı kendi benzetimimiz, zemini ve duvarı `Nav`'dan okur, durunca hesap yapmaz. Compatibility çizicide Decal düğümü olmadığı için lekeler tek MultiMesh.
- Sınırlar (düşük/orta/yüksek) — ceset 8/16/28, aynı anda ragdoll ya da savrulma 2/4/6, damla 96/224/384, leke 40/90/150. Hepsi `data/reactions.json` içinde.
- Ölçüm — Görünüm adımı, ekransız Linux, yüksek kalite: 40 düşman ve 60 vuruş/sn 0,41 → 0,70 ms; 76 düşman ve 120 vuruş/sn 0,64 → 1,11 ms. `tools/bench/reaction_bench.gd`
- Yer tutucular — Tepki klipleri ve kan atlası. Animasyon kütüphanesi `res://assets/animations/reactions.res` dosyasını aynı klip adlarıyla verince otomatik kullanılır; atlas yolu `reactions.json` "blood.atlas".
- Test edilmeyenler — Gerçek Windows cihazında FPS ve görünüm. Oyuncunun kendi ölümü bu işin dışında: oyun ölünce bölümü hemen yeniden yüklüyor.
