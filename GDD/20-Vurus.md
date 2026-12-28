# 20 · Savaş hissi, animasyonlar ve vuruş tepkileri
[[Dizin]] · [[Kamera]] · [[Savas]] · [[Dusman]] · [[17-Etkiler]]

## Vuruş ve kontrol
- Vuruş anında kısa duraksama (hit stop) var. İlk deneme süreleri normal saldırıda 0–20 ms, tokmakta 50 ms, dev elde 80 ms, ultide 100 ms. Nihai değerleri oynayarak ayarla.
- Saldırı animasyonları kısa tutulur. Dash normal saldırıyı kesebilir. Seçili ağır saldırıların ve ultinin yalnızca kısa bir bölümünde iptal engellenebilir. Dash hasar bağışıklığı vermez.
- İmlece doğru saldırı, yakındaki düşmana hafif otomatik yönelme, isteğe bağlı hedef kilidi ve boss kilidi desteklenir.
- Tepkiyi saldırı ve efektif güç farkı belirler. S rütbesinde Marcus’un tokmağı için örnekler aşağıda. Bunlar kesin eşik değildir.

| Hedef | Örnek tepki |
|---|---|
| D | Metrelerce savrulma |
| B | Yere düşme |
| A | Geri sendeleme |
| S | Hafif sarsılma |
| SS | Görünür tepki vermeyebilir |

Görsel sarsıntı kendi başına saldırıyı kesmez. Boss kontrolü ve gizli denge kuralları [[17-Etkiler]] içinde.

## Ortak hareketler ve ölüm
Motor, öldüren saldırıya ve yaratığın desteklediği hareketlere göre normal ölüm, fiziksel savrulma, kutsal parçalanma, Beyaz Alev ile küle dönüşme, uzuv kopması, ikiye ayrılma veya duvara çarparak ölümü seçer. Kan yoğunluğu orta-yüksek. Yerde kan birikintileri ve çevreye sıçrama var. Parçalanma uygun darbelerde kullanılır.

Önce ortak sistem hazırlanır. Her yaratığa tüm hareketleri ayrı ayrı üretme. Telekineziyle havada kalma, sürüklenme, fırlatılma ve düşüş pozlarını uyumlu iskeletler paylaşır. Farklı anatomiler için hareket ailesi tanımlanır. Parçalanma için modelin ayrılabilir bölgeleri ve kesit yüzeyleri hazırlanmalı. Desteklemeyen modelde uygun bir ortak ölüm kullan.

## Cesetler · prototip önerisi
Sabit izometrik açıdan yararlan. Ölüm bitene ve gövde yere oturana kadar 3D göster. Ardından düz zemindeki sıradan düşmanı aynı silüete yakın, önceden hazırlanmış görüntüyle değiştir. Aktif fizik, yapay zekâ ve iskelet güncellemelerini durdur. Görüntüyü atlas üzerinden paylaş. Ölü başına yeni kamera veya sürekli render kullanma. Kan izini ve toplanabilir eşyayı bağımsız tut.

Eğim, merdiven ve iri bosslarda düşük detaylı sabit model seçeneğini dene. Ceset sayısı ve kalıcılığı henüz belirlenmedi.

## İlk ölçüm
Aynı kamera ve aynı 40 ölümle üç sahneyi karşılaştır. Hareketsiz 3D, sadeleştirilmiş 3D ve atlas görseli. Normal açı ve maksimum yakınlaştırmada geçişi, üst üste binmeyi ve zemine oturmayı kontrol et. CPU ve GPU kare süreleri ile çizim çağrılarını kaydet. Performans kazancı henüz ölçülmedi.

**Öneri.** Alan saldırısında hedef başına duraksama biriktirme. Her vuruş anında en güçlü tek tepkiyi kullan.
