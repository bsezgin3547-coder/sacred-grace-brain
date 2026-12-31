# R · Gelişmiş karakter materyalleri
31 Aralık 2026 · Birleştirildi · [PR #52](https://github.com/bsezgin3547-coder/sacred-grace/pull/52)

**Karar:** Cilt, göz, saç, kaş/kirpik ve kumaş tek katmandan gelir: `CharacterLook`. Yüz, mesh ve kaynak malzeme değişmez. Malzemeler ada göre eşlenir (`skin_*`, `iris_*`, `sclera_*`, `hair*`, `brow*`, `lash*`). Aynı materyal ikinci kez yazılmasın.

**Tamamlanan:** Cilt saçılması ve gözenek, kornea ve iris kırılması, saç ışığı, saç kartı modu, beş kumaş ön ayarı, yara izi / kir / kan / ıslaklık. Üç kalite; oyun kamerası bir basamak düşük çalışır. Compatibility ve Forward+'ta denendi. Marcus başı ve wolf saçı okunarak denendi, çalışıyor. F8 → Karakter Stüdyo örneği + Gelişmiş materyal; varsayılan kapalı.

**Eksik / bilinen:** Görsel onay bekliyor. Gerçek ekran kartı ve Windows denenmedi. Yazılımsal çizimde yüz kadrajında yüksek kalite Compatibility'de yaklaşık %75, Forward+'ta yaklaşık %27 daha pahalı. Çizici kararı kesinleşince ışık ayarı bir kez daha gerekir. Kan ve kir yerel değil, bütün gövdeye yayılır.

Kullanım: kod deposunda `docs/KARAKTER_MATERYAL.md`.
