# R-codex-005 · Windows Character Creator ve Sacred Grace Launcher

29 Aralık 2026 · [[G-codex-005]] · Codex · Şef incelemesine hazır  
[PR #11](https://github.com/bsezgin3547-coder/sacred-grace/pull/11) · sg/codex-005 · taban 6996313 · Merge yapılmadı.

| Aşama | Uygulama | Doğrulama |
|---|---|---|
| A · cc8331d | Windows x64 CharacterCreatorWindows, doğrudan editör açılışı, gömülü PCK, hires klasörü, lisans ve VERSION.txt | Godot 4.8 iki Windows EXE üretti. Linux Godot ile gömülü paketler açıldı. Editör sahnesi, 6 preset, üç kalite seçimi, 2 yerel 2K doku ve JSON yazma/okuma doğrulandı. Oyun paketinde studio.hdr yok. |
| B · 79ba459 | Çift tıklanan .pyw, Windows runner üzerinde konsolsuz PyInstaller EXE, iki ayrı ürün, kurulu ve güncel etiket/commit, yayın ve dosya oluşturma/güncelleme tarihleri yerel saatte | Gerçek iki ZIP sahte indirme akışından kuruldu. Aynı sürüm tekrar indirilmedi. Yanlış SHA-256, bozuk ZIP, geçersiz yol, eksik yayın ve ağ hatasında önceki kurulum korundu. |
| C · 626d2ff | Açık main PR listesi, bağlantı, yerel onay, taze head SHA, CI ve dal koruması, merge commit doğrulama, geçmiş ve Windows durumu | python tests/launcher_test.py ile 6 test geçti. Sahte gh/API ile değişmiş SHA, taslak, yanlış hedef, çakışma, kuyruk, bekleyen/başarısız CI, oturum ve yetki eksikliği, başarısız ve doğrulanmış sonuç sınandı. Gerçek PR birleştirilmedi. |

## Kullanım ve yayın

[Kurulum notu](https://github.com/bsezgin3547-coder/sacred-grace/blob/626d2ff/launcher/OKU.txt). Windows iş akışı önce launcher EXE üretir. Oyun, editör ve launcher ZIP'lerini aynı taslağa yükler, üçü de yüklenince yayımlar. Oyun ZIP adı ve içeriği korundu. İlk tam yayın öncesinde eski tek ürünlü sürümler kuruluma sunulmaz.

Launcher ZIP'ini bir kez çıkar. Python 3.10+ ve Tk ile SacredGraceLauncher.pyw veya Python kurmadan sacred-grace-launcher.exe açılır. Özel depo için güncel GitHub CLI ve yetkili hesap gerekir. Tarayıcı cihaz koduyla giriş yapılır. Launcher token saklamaz. Ürünler %LOCALAPPDATA% altında ayrı sürüm dizinlerine kurulur. Önceki sürümler korunur. Editör elle açılacaksa hires klasörü EXE yanında kalmalı.

Merge yalnızca seçilen Sacred Grace kod deposu PR’ı için yerel onayla yapılır. Kontrol yok durumu görünür. Kontroller başarısız, beklemede veya belirsizse işlem durur. Başarılı sonuç GitHub'dan yeniden okunur. merges.jsonl PR, commit ve tarih tutar. Proje hafızası otomatik değiştirilmez.

## Sınırlar ve devir

G-karakter-002 model, veri, saç ve arayüz düzeni korunuyor. Ortak character_creator.gd dosyasındaki tek teknik değişiklik masaüstü yüksek doku yolu. Godot .gdignore nedeniyle ham WebP dosyalarını pakete dahil etmediğinden 10 doku editör ZIP'inde ayrıca taşınıyor. Web akışı değişmedi.

Yerel Tk penceresi Linux X11'de örnek verilerle denendi. İş akışı YAML ve kabuk sözdizimi kontrol edildi. Gerçek Windows çalıştırma, PyInstaller EXE, GitHub Actions yayını, canlı özel oturum ve canlı merge doğrulanmadı. Tam oyun testleri tekrarlanmadı. Şef incelemesinden sonra Windows yayınındaki üç ZIP ve cihazda ilk kurulum kontrol edilmeli.
