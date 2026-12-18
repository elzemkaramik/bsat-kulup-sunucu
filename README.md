# BSAT Dönem Ödevi: Kulüp Sunucusu

**Ad Soyad:** Elzem Karamık  
**Port:** 8013

## Yapılan Adımlar

* **Adım 1 (Makineyi Tanıma):** Sunucunun bellek, disk, işlemci çekirdeği sayısı ve IP adresi bilgileri `free`, `df`, `nproc` ve `ip` komutlarıyla `kanitlar/1-makine.txt` dosyasına kaydedildi.
* **Adım 2 (Kulüp Klasörü):** `kulup` grubu oluşturulup kullanıcı gruba eklendi. `/srv/kulup` klasörünün sahibi kullanıcı:kulup olarak ayarlandı ve izinleri `drwxrwxr-x` (`775`) yapıldı.
* **Adım 3 (Web Sunucusu):** Nginx kuruldu, varsayılan ayar dosyasında port `8013` ve kök dizin `/srv/kulup` olarak güncellendi. WSL ortamında `systemd` kapalı olduğu için servis `service` komutuyla yönetildi.
* **Adım 4 (Duyuru Betiği ve Cron):** `duyurular.txt` dosyasından `/srv/kulup/index.html` üreten `duyuru.sh` betiği tamamlandı, çalıştırma izni verildi ve her 5 dakikada bir çalışacak şekilde `cron`a eklendi.
* **Adım 5 (Ağdan Kontrol):** `ss` ile `8013` portunun dinlendiği ve `curl -I` ile `HTTP/1.1 200 OK` yanıtı alındığı doğrulandı.
* **Adım 6 (Günlükler):** `journalctl` çıktısı ve `/var/log/nginx/access.log` dosyasının son 5 satırı `kanitlar/6-gunluk.txt` dosyasına kaydedildi.
* **Adım 7 (Yedekleme):** `/srv/kulup` klasörü `tar` ile `~/yedek` dizinine tarihli `.tar.gz` arşivi olarak yedeklendi ve içeriği kontrol edildi.

## Yapay Zekâ Kullanımı

Bu ödevde komutların kullanımını doğrulamak, WSL ortamındaki `systemd` kaynaklı hataları çözmek ve adımları yönergeye uygun şekilde kontrol etmek amacıyla yapay zekâdan yararlanılmıştır. Tüm komutlar terminalde bizzat çalıştırılmış ve çıktıları kontrol edilmiştir.
