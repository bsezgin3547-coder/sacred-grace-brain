# R-dialogue-animation-001 · Diyalog ve yüz animasyonu

- **Durum:** birleştirildi, [PR #46](https://github.com/bsezgin3547-coder/sacred-grace/pull/46). Oyunun diyalog ekranına bağlı değil.
- **Tamam:** göz kırpma, bakış, baş, altı ifade, Türkçe dudak senkronu, dinleme ve tepki, deneme sahnesi. El jestleri ve tepkiler ortak animasyon kütüphanesinden ([PR #50](https://github.com/bsezgin3547-coder/sacred-grace/pull/50)).
- **Karar:** şekil adları ARKit 52 + 15 `viseme_*`. Rhubarb yerine kendi metin-ses hizalayıcımız: b/p/m kapanışını %90–99 buluyor, Rhubarb %44–64 (üç yapay Türkçe ses).
- **Eksik:** insan sesiyle ve gerçek ekran kartında denenmedi. MakeHuman yüzünde mimik ve göz kırpma yok.
- **Kural:** yüz, kıyafet ve malzemeden sonra takılır (`FaceAnimator.attach_to`).
- Kullanım: kod deposunda `docs/YUZ_ANIMASYONU.md`. Video: proje dosyaları `dialogue-animation/ornek-konusma-v2.mp4`.
