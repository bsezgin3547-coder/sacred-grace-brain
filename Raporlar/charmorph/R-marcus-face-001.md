# R-marcus-face-001 · Marcus yüzü ve saçı V2
- Tarih: 31 Aralık 2026. Durum: **Baran bu hâliyle onayladı, [PR #39](https://github.com/bsezgin3547-coder/sacred-grace/pull/39) birleşti (559c40d).** Baş ve saç Asset Store'da (`marcus-head`, `marcus-hair-wolf`, sürüm 2.2). Oyunda oynanan Marcus modeli değişmedi.
- V1 reddedildi (yaşlı, kare çene, büyük burun, paspas saç); V2 yüz referans portreden sıfırdan uyduruldu.
- İçerik: 4K PBR cilt, göz, kaş, kirpik, yara izleri; 52 ARKit ve 15 viseme şekli; LOD0 42 bin, LOD1 14,5 bin üçgen; ayrı wolf saç (yaklaşık 12 bin üçgen, 6 kemik).
- Dosyalar: kod `tools/character/marcus_face/v2/`, belge `docs/character/marcus-face-001/README.md`; `.blend`, 4K dokular, `Marcus_Identity.npz` ve renderlar proje klasöründe `marcus-face-001/v2/`.
- Kararlar: taban Vitruvian (CC0), kemik adları `sg_humanoid56_v1`, çene `jawOpen` ile açılır. Saçın oyun GLB'si Godot'ta doğru ton için 1,55 kat açık albedo kullanır.
- Lisans: saç CC BY 4.0, zHairezt. Atıf oyunun emeği geçenler ekranına eklenmeli.
- Denenen: Godot 4.8 içe aktarma ve yüz şekilleri (Linux, yazılım çizimi). Denenmeyen: Windows ve gerçek ekran kartında V2, oyun gövdesine takma, saç hareketi.

## Sonraya bırakılanlar (Baran, 31 Aralık 2026; istemeden başlanmaz)
1. Bıyık dışında, çene ve yanakta biraz daha sakal. Bıyık görünmeze yakın kalsın. Yer: `v2/tex.py` sakal maskesi.
2. Sıfırdan yeni saç: şimdiki kalıp gibi ve çok kabarık duruyor. Daha az hacimli, katmanlı olsun. Saç ayrı GLB olduğu için yüze dokunmadan değişir.
3. Gövdeyi `Marcus_Identity.npz` şeklinden üretip başı bağlamak. Bu Claude'un önerisi, Baran istemedi.
