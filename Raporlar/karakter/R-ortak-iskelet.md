# R · Ortak karakter iskeleti
30 Aralık 2026 · Birleştirildi · [PR #28](https://github.com/bsezgin3547-coder/sacred-grace/pull/28)

**Karar:** Oyundaki `sg_humanoid56_v1` tek insansı iskelet standardıdır (Godot SkeletonProfileHumanoid adları ve eksenleri, T dinlenme, A bağlama). CharMorph/Mixamo ve MakeHuman kaynakları girişte buna çevrilir. Karakter Stüdyo değişmedi.

**Tamamlanan:** Stüdyo GLB + sgchar aktarım aracı, modüler kıyafet giydirme, klip retarget, F8 → Karakter Stüdyo örneği. Mevcut karakterlerin pozları değişmedi. Miranda örneği ve Gothic Nun V1 yürüme ve saldırıyla oyunda gösterildi.

**Eksik / bilinen:** LOD yok (örnek yaklaşık 318 bin üçgen). Oyunda koşu ve dash klibi yok; retarget hazır mocap ile denenmedi. Vitruvian ve MakeHuman kıyafetleri birbirinin gövdesine giymez. Windows'ta denenmedi. Stüdyo örneği kalıcı görünüm değildir; ana karakter onayı ayrı.

Kullanım: kod deposunda `docs/ISKELET.md`.
