# Gemini oturumunun uzlaştırılması

**Kaynak:** Kullanıcının 18 Aralık 2026 tarihinde yüklediği `text.txt` dosyası (Gemini sohbet aktarımı).  
**Amaç:** Önceki oturumdaki ham terminal gözlemlerini, AI yorumlarından ayırarak ana vaka kaydına eklemek.  
**Önemli:** Bu aktarım; kullanıcı mesajlarını, terminal çıktısını ve Gemini'nin yorumlarını birlikte içerir. Aşağıdaki maddelerde yalnızca görünen terminal çıktıları doğrudan gözlem, açıklamalar ise değerlendirme olarak ele alınmıştır.

## 1. Cihaz ve yazılım profili — bu aktarımda doğrulananlar

| Alan | Görünen değer |
|---|---|
| SoC / ürün ağacı | Rockchip RK3326 / `rk3326_sgo` |
| Board property | `rk30sdk` |
| `ro.txcz.model` | `rk3326-V12_PaoTong-daemon12138` |
| Android | 12 |
| Build | `userdebug`, `ro.debuggable=1` |
| Security patch | `2022-07-05` |
| SELinux | `Permissive` |
| Bellek | `MemTotal: 989700 kB` (~966 MiB) |
| Ekran | 1280×720, 60 Hz, density 240; HDR type listesi boş |
| Ağ ADB | TCP 3268; `persist.internet_adb_enable=1` |
| ADB kimlik doğrulaması | Logda `authentication not required` göründü |

İlk Gemini özetindeki `rk3326-V13 / rk7pro` gibi ürün tanımı, cihazın terminalden okunan `rk3326-V12_PaoTong-daemon12138` ve `rk30sdk` değerleriyle aynı şey değildir. Kartın fiziksel revizyonu henüz fotoğraf/PCB işaretleriyle doğrulanmış değildir. `ro.product.manufacturer=Google` benzeri yazılım özellikleri üretici kanıtı sayılmaz.

## 2. daemon12138 müdahale geçmişi — kesin kronoloji

Bu aktarım, mevcut mode 000 durumunun kökenini açıkça gösteriyor:

1. İlk izin kontrolünde `/system/bin/daemon12138` şu izinlerle görünüyordu: `-rwxr-xr-x` (0755). Yani mode 000 firmware'in ilk/orijinal izin durumu değildi.
2. Root kabuğunda `stop daemon12138` çalıştırıldı; o kontrolde `init.svc.daemon12138=stopped` ve süreç listesinde eşleşme yoktu.
3. `/system/etc/init/vendor.daemon12138.rc` şu tanımı gösterdi:
   ```text
   service daemon12138 /system/bin/daemon12138
       user root
       group root
       seclabel u:r:su:s0

   on property:sys.boot_completed=1
       start daemon12138
   ```
4. `/vendor/etc/init/hw/init.rk30board.rc` içinde ayrıca `persist.daemon12138_switch=1` olduğunda start, `=0` olduğunda stop kuralı görüldü.
5. Önce `/` bölümü `ro` olarak raporlandı. Ardından root kabuğunda `mount -o remount,rw /` komutu uygulandı; devamındaki kopyalama ve chmod işlemleri başarılı çıktı verdi.
6. İkili `/data/local/tmp/daemon12138.bak` yoluna `cp -p` ile yedeklendi. Yedek dosyanın SHA-256 değeri:
   `af1ecf8fc1bf25ad10763c866233e539f907ad3d7218caeddf52a7a340d896fc`
7. Ardından `chmod 0000 /system/bin/daemon12138` çalıştırıldı ve dosya `----------` olarak listelendi. Dolayısıyla mevcut 000 izni kullanıcı/Gemini tarafından uygulanan bir engellemedir.
8. Yedek daha sonra `/sdcard/Download/daemon12138.bak` konumuna kopyalandı; yaklaşık 10 MB olduğu ve SHA-256 değerinin aynı olduğu doğrulandı.
9. 000 izni uygulanmadan önce, standby/uyandırma sonrası yapılan bir kontrolde `persist.daemon12138_switch=0` olmasına rağmen `daemon12138` PID 855, UID root olarak görüldü. `oom_score_adj=-1000` ve RSS yaklaşık 6332 kB idi. ADB shell kullanıcısının `kill 855` denemesi yetki nedeniyle başarısız oldu. Root kabuğuna geçildikten sonra servis `stop daemon12138` ile durduruldu.
10. Mode 000 uygulandıktan sonraki ayrı incelemede init'in çalıştırma denemeleri `Permission denied` / status 127 ile başarısız oldu; son araştırma kaydında `init.svc.daemon12138=restarting` ve eşleşen çalışan süreç bulunmaması raporlandı.

**Yorum:** Bu kronoloji, daemon'ın 000 engelinden önce en az bir kez kullanıcı alanında root süreç olarak çalıştığını gösteren terminal gözlemi içeriyor. Ancak bu tek başına C2 bağlantısını, proxy trafiğini veya uzaktan görev aldığını ispatlamaz. Mode 000 sonrasındaki init yeniden denemeleri de başarılı çalışma değil, başarısız exec girişimleridir.

## 3. Paket kapatma ve launcher durumu

Projectivy paketi `com.spocky.projengmenu` varsayılan HOME olarak çözümlendi. FLauncher `me.efesser.flauncher` da kurulu paketler arasında görünüyordu; aktarımda kaldırıldığına dair doğrulama yok.

Aşağıdaki 12 paket `pm disable-user --user 0` ile kapatılmış ve daha sonraki `pm list packages -d` çıktısında görünmüştür:

1. `com.aispeech.tvui`
2. `com.android.rockchip.camera2`
3. `com.android.wallpaperpicker`
4. `com.bozee.usbdisplay`
5. `com.oranth.accessibility`
6. `com.rockchip.devicetest`
7. `com.rockchip.itvbox`
8. `com.shzhtxcz.txbox`
9. `com.shzhtxcz.txbox.launcher`
10. `com.shzhtxcz.txcz.test`
11. `com.sszztxr.app`
12. `com.sszztxr.oott`

Bunlar **silinmedi**; kullanıcı 0 için devre dışı bırakıldı. `com.android.vending`, `com.google.android.gms` ve `com.google.android.gsf` açık bırakıldı. Kullanıcı özellikle Play Store ve Google servislerine dokunulmamasını istedi. Play Store için bir `am force-stop` komutu uygulandı; bu paket kaldırma/devre dışı bırakma değildir.

### Öncelikli servis gözlemleri

- `com.aispeech.tvui`: `com.speed.adv.AdService` ve `com.google.android.AdService` servisleri; UID 1000, `PROC_STATE_PERSISTENT`, BOOT_COMPLETED tetikleyicisiyle raporlandı. Paket daha sonra devre dışı bırakıldı ve ilgili `dumpsys activity services` filtresi boş döndü. Bu reklam servisleri güçlü bir OEM/reklam bileşeni bulgusudur; yalnız bu bilgiyle malware etiketi kesinleştirilmemelidir.
- `com.rockchip.itvbox`: `com.google.android.RkService` BOOT_COMPLETED sonrası `PROC_STATE_PERSISTENT` olarak gözlendi; yaklaşık 53 MB RSS raporlandı. Paket devre dışı bırakıldı ve sonraki servis filtresinde RkService görünmedi.
- `com.android.tv.set`: `UserSwitchListenerService` çalışıyordu; kullanıcı değişimi/Bluetooth olayına bağlı olduğu görüldü. Bu aktarımda devre dışı bırakıldığına dair çıktı yok.
- `com.android.tv.settings`: Paket ismi standart görünse de ana aktivite `com.shzhtxcz.txbox.MainActivity` ve BridgeService/çeşitli TXBOX alıcılarıyla ilişkili çıktı. Bu nedenle Android TV ayarları paketini topluca kapatmak güvenli kabul edilmemelidir.
- `com.rockchip.devicetest`: `AgingTestActivity`, `TestService` ve `WatchdogService` isimleri görüldü; paket kapalı bırakıldı. Uzun süreli aging/burn-in testi çalıştırılmadı.

## 4. Ağ, ADB ve DNS bulguları

### ADB

- `service.adb.tcp.port=3268`
- `persist.internet_adb_enable=1`
- `[::]:3268` dinleyicisi görüldü.
- ADB logları `authentication not required` ifadesini içeriyordu.
- Bir socket tablosunda mevcut Bugjaeger istemcisinin LAN adresinden 3268'e bağlı oturumu da görüldü.

Bu, 3268'in araştırma sırasında kullanılan ağ ADB portu olduğunu destekler. Router'da port yönlendirme olduğu gösterilmedi; bu yüzden internetten doğrudan erişilebilir olduğu iddia edilmemelidir. Ancak aynı yerel ağdaki erişim yüzeyidir. Kullanıcı araştırma sürerken Bugjaeger bağlantısını korumak istedi; bağlantı kapatma komutu uygulanmış olarak kaydedilmedi.

### Dinleyiciler ve dış bağlantılar

İlk socket anlık görüntüsünde:
- `[::]:3268` dinliyordu.
- `[::]:12101` de dinliyordu.
- `127.0.0.1:10121` loopback üzerinde dinliyordu.
- Daha sonraki bir kontrolde yalnızca `[::]:3268` LISTEN satırı kaldı.

İlk ağ anlık görüntüsünde `103.62.54.*:14101`, `47.242.193.*:8700`, `162.221.192.2:80`, `64.205.204.*:10002/10003` ve `128.14.121.*:10005` gibi uzak uçlarla bağlantılar raporlandı. O çıktıda PID/süreç eşlemesi yoktu; bu nedenle bunları doğrudan GreedyRat C2 veya daemon trafiği olarak sınıflandırmak mümkün değildir. Bazı Google/CDN ve diğer normal uygulama bağlantıları da aynı tabloda bulunuyordu.

### DNS

Şu ayarlar yazıldı ve okundu:
- `private_dns_mode=hostname`
- `private_dns_specifier=dns.adguard-dns.com`

İlk ağ tablosunda AdGuard DNS sunucularına TCP/853 bağlantıları görüldü; aynı tabloda UDP/53 üzerinden `8.8.8.8` soketleri de vardı. PID/UID eşlemesi ve sorgu yakalaması bulunmadığından bu tek başına kanıtlanmış DNS sızıntısı değildir; takip edilmesi gereken bir tutarsızlıktır.

## 5. Performans ve görüntü gözlemleri

- RAM: `MemTotal=989700 kB`; farklı zamanlarda `MemAvailable` yaklaşık 310 MB ile 442 MB arasında ölçüldü. Ölçümler farklı uygulama/önbellek durumlarında alındığından doğrudan optimizasyon kazancı gibi yorumlanmamalıdır.
- `background_process_limit=2` ayarı yazıldı. Bu, uygulamaların arka planda daha agresif öldürülmesine neden olabilir; YouTube/Netflix/Projectivy yeniden yükleniyorsa varsayılana dönülmesi düşünülmeli. Bu ayarın performansı iyileştirdiği kontrollü A/B testiyle gösterilmedi.
- Üç animasyon ölçeği 0 yapıldı.
- CPU/GPU termal bölge anlık değeri yaklaşık 46.3 °C raporlandı; tek ölçüm uzun dönem termal sağlık kanıtı değildir.
- Wi-Fi `wlan0` sayaçlarında o an errors/dropped 0 görünüyordu.
- Ekran 1280×720 @ 60 Hz; HDR tür listesi boştu.
- `/vendor/etc/display_settings.xml` yalnızca density/ekran tanımı içeriyordu; görünür PQ/kontrast/gamma kalibrasyon parametreleri bulunmadı.
- `testgamma` ile white-balance, contrast ve gamma parametreleri denendi. Çıktı LUT boyutu 256 ve kontrast değerinin işlendiğini gösterdi; gerçek görüntü kalitesi farkı ölçümlü veya fotoğraflı olarak belgelenmedi. Bu nedenle değerler fabrika ayarı olarak kabul edilmemelidir.

## 6. Doğrulanmamış veya düzeltilmesi gereken önceki AI yorumları

Aşağıdakiler ham çıktının kanıtladığından daha ileri yorumlardır:

- Bootloop'un kesin nedeninin ani fiş çekme veya 1 GB RAM olduğu kanıtlanmadı. Recovery'ye düşme için boot log, filesystem ve güç kaynağı kontrolleri gerekir.
- Kırmızı LED ve ADB'nin erişilebilir kalması, cihazın tam kapanmak yerine standby'da olduğunu düşündürür. `sys.boot_completed=1` ve paket listesinin korunması soğuk yeniden başlatma kanıtı değildir.
- Kumandaya üç kez basma gereksinimi için IR, MCU veya güç kartı arızası kanıtı yoktur; yalnızca kullanıcı gözlemidir.
- `com.android.rockchip.camera2` paketinin bulunması fiziksel kameranın kesinlikle olmadığını kanıtlamaz. AIDA64'teki kamera profili de tek başına fiziksel lens var/yok sonucunu vermez.
- AdGuard Private DNS ayarının yazılmış olması, tüm uygulama trafiğinin bu DNS'i kullandığını ispatlamaz.
- `com.aispeech.tvui` servislerinin isimleri reklam bileşeni olduğunu destekler; ancak bu tek başına uzaktan kod çalıştırma veya botnet faaliyeti kanıtı değildir.
- `com.sszztxr.oott` OTA bileşeninin ayrıcalıklı izinleri, bir sistem güncelleyicide beklenebilir; aktarımda kötü amaçlı OTA davranışı gösterilmedi.
- Kampanya genelinde raporlanan GreedyRat işlevleri, bu cihazın hepsini fiilen kullandığını göstermez.

## 7. Açık kalan işler — öncelik sırası

1. **Müdahale envanteri:** Kullanıcının daha önce sildiğini söylediği dosyaların tam yolları ve tarihleri bu aktarımda tam belirlenemedi. `/data/local/tmp/daemon12138.bak` ve `/sdcard/Download/daemon12138.bak` yedeğinin mevcut olup olmadığı hash ile doğrulanmalı; yedek silinmemeli.
2. **Güncel daemon durumu:** Mode 000 sonrası `ps`, `init.svc.daemon12138`, init logları ve dosya hash'i yeniden salt okunur kontrol edilmeli. Beklenen durum başarısız init denemeleri olabilir; çalışan PID bulunursa saat ve izin durumu not edilmeli.
3. **Kalıcılık noktaları:** Root kabuğuyla `/data/adb`, `/data/adb/prebuilt`, `/data/adb/config`, init betikleri ve vendor/system init tanımları yeniden envanterlenmeli. Yalnızca okumalı; dosya silinmemeli.
4. **Ağ portu sahipliği:** 12101/10121 portları yeniden görülürse socket inode/PID eşlemesiyle sahibi belirlenmeli. Önceki uzak uçlar PID olmadan atfedilemez.
5. **Sistem paketleri:** Devre dışı 12 paket ile açık sistem paketlerinin tam listesi ayrı ayrı alınmalı; yalnız `pm list packages -s -e` çıktısına bakmak devre dışı sistem paketlerini kapsamaz.
6. **Google hesap oturumu:** Kullanıcının kişisel Google hesabını cihazda açtığı belirtilmişti; hesabın cihazdan kaldırıldığı ve Google hesap güvenlik panelinde oturumun sonlandırıldığı bu aktarımda doğrulanmıyor.
7. **Recovery sorunu:** Bir sonraki açılışta tarih/saatli boot log, depolama durumu, güç adaptörü/ısı ve recovery hata mesajı toplanmalı. Yalnız güç-kapatma alışkanlığıyla sebep çözüldü denmemeli.
8. **Firmware:** Doğru kart revizyonu ve doğrulanabilir imzalı firmware bulunmadan flash veya reset önerilmemeli.

## 8. Güvenlik ve devam ilkeleri

- `daemon12138` çalıştırılmayacak; mode 000 ve mevcut yedek delil olarak korunacak.
- `/system` yeniden yazılabilir yapılmayacak, init dosyaları düzenlenmeyecek, dosya silinmeyecek.
- Google Play Store/GMS/GSF kullanıcı isteği olmadan kapatılmayacak.
- Bugjaeger bağlantısı araştırma sürerken kullanıcı istemeden sonlandırılmayacak; fakat 3268 unauthenticated ADB olduğu için cihaz birincil ev ağından izole tutulmalı.
- Komutlar önce salt okunur; tek seferde tek değişiklik ve geri alma yolu.
- Kullanıcının yaptığı her değişiklik ve önceki durum açıkça kaydedilmeli.
