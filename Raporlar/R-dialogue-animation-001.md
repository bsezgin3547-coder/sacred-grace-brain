# R-dialogue-animation-001 · Diyalog ve yüz animasyonu

- **Durum:** birleştirildi, [PR #46](https://github.com/bsezgin3547-coder/sacred-grace/pull/46). Oyunun diyalog ekranına bağlı değil.
- **Tamam:** göz kırpma, bakış, baş, altı ifade, Türkçe dudak senkronu, dinleme ve tepki, üç yedek el jesti, deneme sahnesi.
- **Karar:** şekil adları ARKit 52 + 15 `viseme_*`. Rhubarb yerine kendi metin-ses hizalayıcımız: b/p/m kapanışını %90–99 buluyor, Rhubarb %44–64 (üç yapay Türkçe ses).
- **Eksik:** insan sesiyle ve gerçek ekran kartında denenmedi. MakeHuman yüzünde mimik ve göz kırpma yok. El jesti klipleri animasyon kütüphanesinden gelecek.
- **Kural:** yüz, kıyafet ve malzemeden sonra takılır (`FaceAnimator.attach_to`).
- Kullanım: kod deposunda `docs/YUZ_ANIMASYONU.md`. Video: proje dosyaları `dialogue-animation/ornek-konusma.mp4`.
