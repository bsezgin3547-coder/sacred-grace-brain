# R-atmosphere-lab-001 · Atmosfer, hava ve aydınlatma
- 31 Aralık 2026 · Proje sahibinin paralel üretim dalgası 2, görev 5. [PR #44](https://github.com/bsezgin3547-coder/sacred-grace/pull/44) main ile birleştirildi (`caeb028`). Oyuna bağlı değil.
- **Tamamlanan:** gün döngüsü, yedi hava, dört mekân ışığı, üç kalite, ateş ve pencere huzmesi, kayıt durumu, Atmosphere Lab. Kullanım ve ölçüm `tests/labs/atmosphere/README.md`.
- **Teknik karar:** tek güneş/ay ışığı, GPU'da sarılan yağış, ıslaklık ve kar ortak `env_state.gd` üzerinden. Hava yalnız görüntüdür (GDD/Dunya).
- **Bilinen sorun:** yağmur, fırtına ve gün batımı hedef parlaklığın biraz altında; şapelde eski taş dokusu gürültülü. `Presentation._apply` düşük ve orta ayarda gölgeyi kapatır, bağlanırken değişmeli.
- **Bekleyen:** Windows ekran kartında ölçüm (laboratuvarda B tuşu), hareket hissi, Forward+ ayarı, gök gürültüsü sesi, oyuna bağlama.
