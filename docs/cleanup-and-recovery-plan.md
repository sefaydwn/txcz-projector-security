# HY300 Pro / RK3326 cihazı güvenli temizleme planı

Tarih: 2026-12-27  
Hedef cihaz: TXCZ tabanlı HY300 Pro sınıfı projektör, RK3326, Android 12, model özelliği `rk3326_sgo`.

## Amaç ve mevcut risk

İnceleme sırasında `/system/bin/daemon12138` dosyası, onu başlatan init servis tanımı ve GreedyRat örnek IOC listesiyle birebir eşleşen bir örnek MD5'i kaydedildi. Bu, mevcut sistem imajının güvenilir kabul edilmemesi için yeterlidir.

TXCZ APK'larında shell yardımcıları ve uygulama yükleme/kaldırma bileşenlerine ilişkin sınıf izleri bulundu. Bu bulgular tek başına TXCZ uygulamasının GreedyRat ile aynı zararlı bileşen olduğunu kanıtlamaz. Temizlikte yine de bu uygulama ve ilişkili paketler güvenilir kabul edilmemelidir.

**Önemli:** `daemon12138` sistem bölümünde bulunduğu ve init tarafından servis olarak tanımlandığı için yalnızca uygulama kaldırmak veya Android fabrika ayarlarına dönmek kalıcı temizlik garantisi vermez. Güvenilir, doğru cihaza ait tam firmware imajı olmadan kesin temizlik iddia edilemez.

## 0. Önce güvenliği sağla

1. Projektörü geçici olarak internetten ayır. Ethernet kablosu varsa çıkar; Wi-Fi bağlantısını kes.
2. Temizlik tamamlanana kadar bu cihaza kişisel hesap, parola, ödeme bilgisi veya hassas dosya girme.
3. Mevcut kanıtları silme: daemon hash'leri, APK hash'leri, init dosyası içerikleri, logcat çıktıları ve cihaz özellikleri bu depoda saklı kalsın.
4. Temizlik öncesi kullanıcı dosyalarını yedeklemek gerekiyorsa yalnızca fotoğraf/video/belge gibi kişisel dosyaları al. APK, bilinmeyen uygulama yedeği, shell script veya sistem yedeğini temiz cihaza geri yükleme.

## 1. Doğru firmware'i belirle

RK3326 olması tek başına firmware uyumluluğu için yeterli değildir. Aynı SoC'yi kullanan kartlarda DRAM, Wi-Fi/BT modülü, panel/HDMI sürücüsü, GPIO, uzaktan kumanda ve bölüm tablosu farklı olabilir.

Aşağıdaki kimlikler doğrulanmadan firmware yükleme:
- Kart/PCB üzerindeki gerçek kart kodu ve revizyonu.
- Cihazın açılış/bootloader bilgileri ve bölüm tablosu.
- Panel, Wi-Fi/BT yonga seti ve uzaktan kumanda varyantı.
- Üretici veya güvenilir tedarikçiden alınmış tam firmware paketi.
- Paketin SHA-256 özeti ve mümkünse üretici imza/doğrulama bilgisi.

`rk3326_sgo`, `rk30sdk` veya TXCZ ürün özelliği tek başına doğru firmware'i seçmeye yetmez. İnternette bulunan başka HY300/HY300 Pro imajları, özellikle farklı kart veya SoC varyantları, doğrulanmadan kullanılmamalıdır. Üçüncü taraf root/firmware depoları temiz imaj kaynağı olarak kabul edilmemelidir.

**Firmware bulunana kadar dur:** Rastgele imaj denemesi cihazı açılmaz hale getirebilir veya daha fazla güvenlik riski yaratabilir.

## 2. Tercih edilen temizleme yöntemi

En güvenilir yöntem, üretici/tedarikçi tarafından bu tam kart revizyonu için sağlanan doğrulanabilir tam firmware'i, üreticinin önerdiği kurtarma/flash yöntemiyle yeniden yüklemektir.

- Yalnızca OTA güncellemesi veya kullanıcı verisi sıfırlaması, değiştirilmiş sistem bölümünü temizlemeyebilir.
- Tam imajın gerçekten boot, system, vendor, product, odm ve ilgili diğer sistem bölümlerini kapsayıp kapsamadığını paket manifestinden doğrula.
- Bootloader veya recovery güncellemesi gerekiyorsa yalnızca üretici talimatlarını izle.
- Flash işlemi sırasında güç kesilmemeli; uygun güç kaynağı kullanılmalı.
- Firmware kaynağı ve hash doğrulanamıyorsa flash işlemine geçme.

Bu depoda şu an doğrulanmış, bu cihaza uygun temiz firmware paketi bulunduğu iddia edilmiyor.

## 3. İlk açılış ve hesap güvenliği

1. İlk açılışı mümkünse internet bağlantısı olmadan yap.
2. Kurulum ekranında bilinmeyen hesap/uygulama/erişilebilirlik hizmeti veya yönetici profili olup olmadığını kontrol et.
3. Temiz kurulumdan sonra fabrika ayarlarına sıfırlama gerekiyorsa üretici talimatıyla uygula.
4. Eski uygulama yedeklerini veya sistem ayarlarını geri yükleme.
5. Projektörle aynı Wi-Fi ağını kullanan hesaplarda şüpheli oturum görülüyorsa parolaları güvenilir başka bir cihazdan değiştir ve oturumları kapat. Bu, projektörün veri sızdırdığının kanıtı değildir; ihtiyati adımdır.

## 4. Temizlik sonrası doğrulama

Cihaz yeniden kurulduktan sonra, mümkünse root/ADB salt-okunur kontrolleriyle aşağıdakileri kaydet:

- `getprop ro.product.model`, `getprop ro.product.board`, `getprop ro.build.fingerprint`, Android sürümü ve build tarihi.
- `/system/bin/daemon12138` dosyasının bulunup bulunmadığı ve hash'i.
- `/system/etc/init/` ve `/vendor/etc/init/` altında daemon12138 referanslarının bulunup bulunmadığı.
- `getprop init.svc.daemon12138` ve `getprop persist.daemon12138_switch`.
- Paket listesinde TXCZ ve daha önce şüpheli görülen paketlerin bulunup bulunmadığı.
- Başlangıçtan sonra daemon/Redroid/QEMU/şüpheli proxy süreçleri ve olağandışı ağ bağlantıları olup olmadığı.

Bir dosyanın bulunmaması tek başına sistemin temiz olduğunu kanıtlamaz. Doğrulama; firmware kaynağı, bölüm kapsamı, dosya/hash kontrolleri, init yapılandırması, paketler ve ağ davranışının birlikte değerlendirilmesine dayanmalıdır.

## 5. Kaçınılması gereken işlemler

- `chmod 777` ile daemon'ı çalıştırmayı deneme.
- Rastgele `rm` komutlarıyla system/vendor dosyalarını silme.
- Init servis dosyalarını gelişigüzel düzenleme.
- Bilinmeyen Telegram/Drive/YouTube firmware paketlerini flash etme.
- Başka bir HY300 modelinin imajını yalnızca adı benziyor diye kullanma.
- Temizliği yalnızca fabrika ayarlarına sıfırlama olarak değerlendirme.

## 6. Temizliğin tamamlandığını söylemek için gerekenler

Aşağıdaki koşulların tümü sağlanmadan cihazı temiz ilan etme:

- Firmware kaynağı ve kart revizyonu doğrulanmış olmalı.
- Tam sistem imajı güvenilir kaynaktan yüklenmiş olmalı.
- Daemon ikilisi ve init servis tanımları temiz imajda bulunmamalı (veya üretici tarafından doğrulanmış meşru bir bileşen olduğu belgelenmeli).
- Temiz kurulumdan sonra şüpheli paket/süreç/ağ davranışı görülmemeli.
- Kontrol çıktıları ve kullanılan firmware SHA-256 değeri araştırma kaydına eklenmeli.

## Mevcut durum

**Durum: Temizlik planlandı; cihaz henüz temizlenmiş olarak doğrulanmadı.**

Bir sonraki gerekli kanıt, cihazın PCB/kart revizyonunun fotoğrafı ve üretici/tedarikçiden temin edilmiş tam firmware paketinin adı, kaynağı ve SHA-256 değeridir. Bunlar doğrulanmadan flash komutu veya imaj önerisi verilmemelidir.
