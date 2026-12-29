# Sacred Grace · Durum
[[Basla]] · [[Dizin]] · [[Acik-Kararlar]] · [[15-Rota]]

**29 Aralık 2026 · Ortak motor ve ileri savaş birleşik görev**  
Altyapı ve demo hazırlığı. [[24-Demo]] ilk kapsamı belirlendi. Ekip içi prototipte önce arena, ardından küçük köy, orman ve zindan. Taşınan eski işler yeni görev istatistiğine dahil edilmedi.

| Sorumlu | Son bilinen durum |
|---|---|
| [[Rol-sef|Şef GPT]] | [[25-Devir]] hazır. [[24-Demo]] arena kapsamı ve F8 onaylandı; ilk altyapı işi kabul edildi. Kullanıcı denemesi alındı; [[G-codex-002]] atandı (ortak motor + ileri savaş). |
| [[Rol-level|Bölge tasarımı]] | Alanlar belirlendi. Yerleşim açık. |
| [[Rol-karakter|Karakter tasarımı]] | Beklemede. MakeHuman temel modeli MPFB2 verileriyle çalışıyor. Önce mevcut yüz ve cilt çalışmasının raporunu bekle. CharMorph ve yükleme optimizasyonu henüz atanmadı. |
| [[Rol-dusman|Boss ve mob]] | Altı düşman rolü ve bir boss onaylandı. Model ve rig kontrolleri bekliyor. |
| [[Rol-vfx|VFX]] | [[G-vfx-001]] atandı: Holy Axe ve Warhammer, yalnız VFX Lab. |
| [[Rol-hikaye|Hikâye]] | [[15-Rota]] sonrası ayrıntılar ertelendi. |
| [[Rol-motor|Motor]] | Prototip mevcut. Codex ortak altyapı üzerinde çalışacak; motor rolü beklemede. |
| [[Rol-arge|Ar-Ge]] | Atama yok. Gemini veya erişimi olan başka bir sohbet üstlenebilir. |
| [[Rol-codex|Codex]] | [[G-codex-001]] kabul edildi, [[G-codex-002]] atandı. |

## Görev panosu
| Kimlik | Durum | Görev | Rapor | Sonraki adım |
|---|---|---|---|---|
| G-codex-001 | Kabul · birleştirildi | [[G-codex-001]] | [[R-codex-001]] | Windows denendi; geri bildirim G-codex-002 |
| G-codex-002 | Çalışıyor | [[G-codex-002]] | `Raporlar/codex/R-codex-002.md` (bekleniyor) | Codex çalışıyor; iki teknik aşama, tek PR |
| G-vfx-001 | Atandı | [[G-vfx-001]] | `Raporlar/vfx/R-vfx-001.md` (bekleniyor) | Claude başlatılacak; yalnız VFX Lab |

## Kanıt ve sınırlar
- [Oyun](https://sacred-grace.pages.dev/) · [Karakter editörü](https://sacred-grace.pages.dev/character-creator/) · [VFX Lab](https://sacred-grace.pages.dev/vfx-lab/)
- [Kodun kontrol edilen sürümü](https://github.com/bsezgin3547-coder/sacred-grace/tree/bde43844af3ba832f3a68b507d060ce2f68c5b27). Kılıçlar için ekran görüntüleri var. 2–13 FPS ölçüm ortamı belirsiz. Kendi cihazında doğrulanmış performans olarak aktarma.
- [Editör belgesi](https://github.com/bsezgin3547-coder/sacred-grace/blob/main/docs/CHARACTER_CREATOR.md) · [VFX kodu](https://github.com/bsezgin3547-coder/sacred-grace/tree/main/vfx-lab)
- İlk teknik inceleme: [feccc2c](https://github.com/bsezgin3547-coder/sacred-grace/commit/feccc2c517186bc3445177d789d8e574c7010f8b) · [Web CI](https://github.com/bsezgin3547-coder/sacred-grace/actions/runs/52408118752) başarılı, 0 başarısız test; karakter editörü tarayıcı smoke testi geçti. Kişisel cihazda oynanış/FPS doğrulanmadı.
- [PR #4](https://github.com/bsezgin3547-coder/sacred-grace/pull/4) main merge: [17dc4ea](https://github.com/bsezgin3547-coder/sacred-grace/commit/17dc4ea13b2a61267c5ccc99ff4a1ea9c5aae7bf). 221 kontrol ve iki arena testi Codex tarafından geçmiş olarak raporlandı; Şef kaynak/test kodunu inceledi, yeniden çalıştırmadı. Windows kullanıcı denemesi alındı; web ve kontrollü grafik ölçümü bekliyor. Kullanıcı kotası bildirimi yaklaşık haftalık %4, 5 saatlik %15.
- Windows kullanıcı gözlemi: yaklaşık 250 FPS sakin, 85 birimde yaklaşık yarısı, 185 düşmanda 60 FPS, 220 civarında 30–40 FPS; görüntüde 219 düşman/220 birim ve 40 FPS. Kutularla ölçüm, donanım/ayar bilinmiyor. Algılama kısa, kalabalık yığılması ve 'Yanıt vermiyor' durumu araştırılacak.
- Durum tarihli bir özettir. Güncel rapor için [[Protokol]] adımlarını uygula.
