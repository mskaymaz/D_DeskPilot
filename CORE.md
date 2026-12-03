# DeskPilot ürün çekirdeği

DeskPilot, Windows masaüstünde saat, tarih ve pil bilgisinden görev, hatırlatıcı ve alarm işlemlerine erişim sağlayan yerel öncelikli bir uygulamadır. Etkin çalışma dalı `main`, uygulama giriş noktası `lib/main.dart` dosyasıdır. Ürün davranışının tam tanımı [ürün şartnamesinde](DESKPILOT_PRODUCT_SPEC.md), teknik tasarım [mimari belgede](ARCHITECTURE.md), teslim sırası [görev listesinde](TASK.md) bulunur.

## Çalışan temel ve hedef mimari

| Sorumluluk | Mevcut karşılık | Geliştirme ilkesi |
|---|---|---|
| Süreç ve pencere ömrü | Gizli kontrolcü, `desktop_multi_window`, modül başına Flutter motoru | Açık pencereyi kimliğiyle bul. Göster/gizle sırasında servis ve zamanlayıcı çoğaltma. |
| Sunum | `lib/presentation`, tasarım belirteçleri, TR/EN kaynakları | Eylemler uygulama katmanına gider. Ortak ölçek, yerel biçimler ve RTL her yüzeyde çalışmalı. |
| Uygulama durumu | Riverpod sağlayıcıları ve modül bildirimleri | Motorlar arası durum paylaşımını açıkça tanımla. Her aboneliğin tek sahibi ve kapanış yolu olsun. |
| Alan ve platform | Saat, tarih ve pil servis sözleşmeleri, Windows WMI uygulaması | Zaman ve cihaz okumasını enjekte et. Bildirim politikası ve sıralama saf Dart ile sınanabilmeli. |
| Kalıcılık hedefi | Görev ve hatırlatıcı için sürümlü SQLite deposu, tercihler için sürümlü ayarlar | Yazma yetkisini merkezileştir. Bir motorun eski ayar kopyası diğer penceredeki yeni ayarı ezmemeli. |

## Davranış ve kabul senaryoları

| Alan | Kabul örneği |
|---|---|
| Yerleşim | Grup taşındığında göreli modül konumları korunur. Serbest düzende her modül kendi konumuna döner. Mod değişimi diğer düzenin kayıtlarını ezmez. Çıkarılan monitördeki pencere erişilebilir çalışma alanına alınır. |
| Hızlı eylemler | İşaretçi modülden eylem şeridine geçerken aradaki boşluk paneli kapatmaz. 250 ms gizleme gecikmesi geri dönüşte iptal edilir. Sürükleme sırasında panel açılmaz. |
| Saat ve tarih | Saniye gizliyken saat düzeni sıçramaz. Miladi/Hicri sıralama, hafta numarası ve biçim tercihi korunur. Gün, dil veya ayar değişimi tarih hesabını yeniler. Yıl sınırında ISO hafta numarası doğrulanır. |
| Pil | Pil yok, veri geçici olarak okunamıyor, pilde, şarj oluyor ve dolu durumları ayrılır. Yavaş sorgular üst üste binmez. Geçici hata sonrasında veri yeniden okunabilir. Eşik, tekrar aralığı ve sessiz mod aynı bildirim politikasından geçer. |
| Görevler | Önceliğin kalıcı anahtarı, görünen adı ve rengi ayrıdır. Bilinmeyen anahtar güvenli gösterilir. Eşit tarih ve öncelikte sıralama kararlıdır. Tamamlama, iptal, çöpe taşıma, geri yükleme ve kalıcı silme ayrı geçişlerdir. |
| Hatırlatıcı | Tek seferlik olay bir kez bildirilir. Günlük/haftalık olay bir sonraki geçerli zamana ilerler. Uyku veya yeniden başlatma sonrası kaçırılan olay ele alınır. 5/10/60 dakika erteleme, kapatma ve toplu işlemler ikinci bildirim üretmemelidir. |
| Alarm ve bildirim | Alarm sesi önizlenebilir ve durdurulabilir. Ses, görsel uyarı ve çevrimdışı TTS ayrı kanallardır. Sessiz mod sesi ve konuşmayı bastırır. TTS kullanılamazsa görsel uyarı çalışır. |
| Ayarlar ve kurtarma | Tip ve sınırlar doğrulanır. Gelecekteki şema sürümü üzerine yazılmaz. Bozuk dosya korunur ve son sağlam yedekten dönülür. Veri göçü tekrar çalıştırıldığında kayıt çoğalmaz. |
| Tepsi ve yaşam döngüsü | Pencereyi kapatma, tepsiye gizleme ve uygulamadan çıkış ayrı eylemlerdir. Görünüm değişirken hatırlatıcılar çalışır. Gerçek çıkışta zamanlayıcılar, pencereler ve kaynaklar serbest bırakılır. |

## Eski kararların kapsamı

- Açılış sırası için önce yollar ve günlük, ardından depo, şema ve doğrulanmış ayarlar hazırlanır. Servisler hazır olunca masaüstü veya tepsi yüzeyi açılır. Bozuk ayar kurtarma ve kaçırılan hatırlatıcı taraması tek bir kontrolcüye aittir.
- Ayarlar penceresi bölüm koordinatörü olarak kalır. Canlı önizleme, yardım ve dinamik öncelik düzenleyicisi ayrı bileşenlerdir. Önizlemede iptal eski değere döner. Yeniden açılış yalnızca kaydedilmiş ayarı yükler.
- Tarihsel C++ testindeki örnekte iki dakika gecikmiş tek seferlik olay bir kez bildirilir ve kaçırılma zamanı kaydedilir. Haftalık olay yedi gün ilerler, art arda iki taramada tek bildirim üretir. Dart kabulünde saat ve depo enjekte edilerek aynı geçişler doğrulanır.
- Python dalındaki CI ve başlangıç ölçümü, temiz geçici kullanıcı verisiyle tekrarlanabilir sınama fikrini sağlar. Windows pencere ve donanım kabulü, saf alan testlerinden ayrı yürütülür.

- İlk taslaktaki 500 bildirim / 300 tamamlanmış görev sınırı tarihsel bir öneridir. Güncel hedef ayarlanabilir saklama süresi ve geri alınabilir silmedir. Göç sırasında bu sayılara göre kullanıcı verisi silinmez.
- Tek seferlik, günlük ve haftalık tekrar V1 çekirdeğidir. Hafta içi, seçili günler, aylık/yıllık tekrar ve takvim istisnaları için ayrı kabul örnekleri gerekir.
- V1 sonrası adaylar arasında günlük özetler, pano ve klavye kısayolları, Kanban, zaman çizelgesi, Pomodoro, görev süresi ve öncelik önerileri, koşula bağlı hatırlatıcılar ve cihaz destekliyorsa pil sağlığı vardır.
- İlk hafif otomasyon önerisi en çok on bağımsız kural içerir. Pil eşiği, şarjdan çıkarma veya saat tetikleyicisi bildirim üretir, susturur ya da sıklığını azaltır. Zincirleme ve betik çalıştırma kapsam dışıdır.
- İsteğe bağlı senkronizasyonda görev kimliği ve hatırlatıcı durumu taşınabilir. Pencere koordinatları ve cihaz ses yolları yereldir. Web istemcisinin teknolojisi kendi fazında değerlendirilir.

## Kaynakların izlenebilirliği

Dal adları tarihsel adlardır. Sabit commit bağlantıları kaynak ağaçlarını, belgelerin özgün dilini, testleri ve önceki revizyonları korur.

| Eski dal | Başlıca belgeler ve kod kanıtı | Etkin karşılık |
|---|---|---|
| [archive/old-python](https://github.com/mskaymaz/D_DeskPilot/tree/9c71a5e022087d236d6e2f63f17a3222d5b0b726) | `Bismillah.md`, `new.md`, `tasks.md`, başlangıç, JSON yedekleme, saklama ve otomasyon tasarımı | AGENTS çalışma protokolü, kurtarma ve kapsam kararları |
| [archive/python-v1](https://github.com/mskaymaz/D_DeskPilot/tree/6d1cbbc7b4b612159114fdddb373ad0eb61f2af4) | `AAA_Ceklist.md`, `MyTask*`, `Task.md`, `CORE.md`, `STATE.md`, `docs/` servis enjeksiyonu, pencere sözleşmeleri ve ayar bölme planı, `legacy/digitalsaat/` fonksiyon envanteri | Ürün şartnamesi, modül kabul senaryoları, V1 sonrası adaylar |
| [archive/flutter-main](https://github.com/mskaymaz/D_DeskPilot/tree/1d615bd5e06a24024e39302146cc755eb91d35c9) | QML grup/serbest yerleşimleri, Quick Actions, giriş bölgesi, ayrı ayar dosyaları | Faz 5 konum saklama, etkileşim ve pencere kabulü |
| [archive/cpp-qml](https://github.com/mskaymaz/D_DeskPilot/tree/f3f8ad646f4bf9d20b3c41e2e12d00a1c15890ab) | Ürün ve mimari belgeleri, Todo deposu, hatırlatıcı zamanlayıcısı, ayar şeması, Windows pil testleri ve telemetri rehberi | Faz 6–14 veri bütünlüğü, zamanlama, kalite ve dağıtım ölçütleri |

Asıl dosyayı yerelde okumak için `git show <commit>:<dosya>`, o dosyanın eski sürümlerini bulmak için `git log <commit> -- <dosya>` kullanılır. Arşivdeki tamamlanma işaretleri ilgili eski uygulamaya aittir.
