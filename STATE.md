# DESKPILOTF STATE

## Güncel durum · 3 Aralık 2026

DeskPilot sıfırdan geliştirilecek. Tüm uygulama fazları bekliyor. İlk iş Faz 0 kapsamında Flutter/Dart proje temelini ve Windows giriş noktasını oluşturmak. Görevler [TASK.md](TASK.md) içinde izlenir.

## Önceki uygulamadan referans gözlemleri

- `lib/main.dart` gizli kontrolcüden saat, tarih ve pil pencerelerini açar. Başlangıç konumları sabittir. Sürükleme işletim sistemine iletilir.
- Saat, tarih ve pil için servis arayüzleri, platform uygulamaları ve Riverpod sağlayıcıları vardır. Renk seçimleri bellek içi sağlayıcılardadır.
- TR/EN kaynakları vardır. Uygulama dili giriş noktasında Türkçeye sabitlenmiştir. Arapça ve RTL kabulü açıktır.
- Mevcut bağımlılıklar `pubspec.yaml` içindedir. SQLite/drift, tepsi, kalıcı tercihler, ses ve TTS planlanan entegrasyonlardır.
- Önceki Windows oturumunda `INSTALL.vcxproj` hatası ve elle varlık kopyalama gereksinimi kaydedilmiştir. Temiz kurulum doğrulaması açıktır.
- Eski dalların ürün davranışları, kabul örnekleri ve sabit kaynak bağlantıları [CORE.md](CORE.md) içinde birleştirildi.

## AI Agent Continuation Instruction
Before modifying this repository, read in this order:
1. `AGENTS.md`
2. `STATE.md`
3. `TASK.md`
4. `ROADMAP.md`
5. `DESKPILOT_PRODUCT_SPEC.md`
6. `PRODUCT_ARCHITECTURE_PRINCIPLES_AI_EN.md`
7. `ARCHITECTURE.md`

Continue from the current state. Do not restart architectural interpretation unless a real conflict or new requirement requires a decision.

Communicate with the user in Turkish unless explicitly requested otherwise.

## Önceki uygulamada gözlenen pencere sorunları (18 Eylül 2026)
1. Renk seçim diyaloğu küçük modül pencerelerine sığmıyor: diyalog 260px, modül pencereleri 280-440px olduğu için renkler kırpılıyor. Çözüm adayı: diyalogu ayrı pencere olarak açmak veya modül penceresini geçici büyütmek.
2. Modül metinlerinin altında sarı çizgi artefaktı: kodda sarı çizgi çizen widget yok (grep ile doğrulandı), çoklu örnek ihtimali elendi (tek process ile test edildi). Nedeni bilinmiyor, evde incelenecek.
3. Modül pencerelerinde ince kenarlık/gölge kalıyor: `setAsFrameless` + `setHasShadow(false)` + `setResizable(false)` etkisiz.
4. `window_manager` boyutlandırma çağrıları (`setSize`, `maximize`) etkisiz: pencere Flutter varsayılanı 1280x720'de takılı kalıyor. Bu yüzden tek-pencereli düzenden vazgeçilip `desktop_multi_window` mimarisine geçildi (her modül kendi çerçevesiz penceresi + gizli kontrolcü pencere).
5. Sağ tık menüsüne "Uygulamadan çık" (`exit_app`) eklendi.

## Önceki kaynak incelemesinden kabul notları
- Pil servisi saniyede bir PowerShell başlatıyor. Yavaş sorgular çakışabiliyor. İlk zaman aşımı veya istisna sonraki okumaları devre dışı bırakıyor.
- Pil sağlayıcısı kurucuda ve başlangıçta iki kez abone oluyor. Kapanışta yalnızca son aboneliğe erişiliyor.
- Tarih servisi her saniye yeni varsayılan ayar oluşturuyor. ISO hafta hesabı yıl sınırında doğrulanmalı.
- Windows çalışma zamanı, pil donanımı ve çoklu monitör kabulü bu belge birleştirmesinde çalıştırılmadı.

## IST-001 Denetim Hatırlatıcısı (27.11.2026)
> Yeni oturumda çalışmaya başlandığında önce aşağıdaki eksikler `IST-001` (`D:\Code\mskaymaz\istisare\istisareler\001-uygulama-anayasasi-ve-repo-mimarisi.md`) doğrultusunda ele alınır:
- [ ] Kodda `Eco-SDK` (`eco_device_id` + 7 günlük `/api/v1/telemetry/heartbeat`) entegrasyonu yapılacak.
- [ ] Eksik SSOT belgeleri tamamlanacak: `CHANGELOG.md` (`TASK.md` -> `tasks.md` hizalaması) ve `docs/kullanim_kilavuzu/{tr,en,ar}`.
- [ ] `test/widget_test.dart` (`DeskPilotApp` referans hatası) ve `flutter analyze` uyarıları temizlenecek.
