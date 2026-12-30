# R-oyuna-baglama-001 · Yürüme ızgarası ve bölge paketleri oyunda (U8)
[[Durum]] · 30 Aralık 2026 · Birleştirildi, Windows denemesi bekliyor

**Teslim:** [PR #38](https://github.com/bsezgin3547-coder/sacred-grace/pull/38). Bölüm verisine `paket` yolu yazılan bölge ızgarası, işaretleri ve görünümüyle oyunda açılır. Kullanım: `regions/README.md`, biçim: `tools/region/bake/BICIM.md`.

**Kapsam:** Mermi ızgaradaki engelde durur ve rampayı izler. `gorsel.scn` toplu çizimi. Arka planda yükleme. Sabit kamera, zoom 10–18 (F8 oturumunda serbest). Windows paketine yalnız bölgelerin kullandığı assetler girer. Kamp kurulma uzaklığı yarıçap + 34 m. PR 37'nin duvar kesmesi paketli bölgelere bağlı.

**Ölçüm (bulut makinesi):** 20 geçiş, görüntüsüz: en uzun kare 26 ms, bellek sabit. Yazılım çizicisiyle 61–269 ms, sakin kare 36 ms. 80 birimde ortalama adım 2,4–2,5 ms. 19 test ve yerel Windows dışa aktarma geçti.

**Eksik:** Gerçek ekran kartında 50 ms ölçütü ölçülmedi (`tests/labs/loading`, T tuşu). Okçular siper arkasındaki hedefe ateşi sürdürür, yer değiştirmez. Terrain3D'li bölge paketi denenmedi.
