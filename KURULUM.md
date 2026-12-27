# SMS Onay Scripti kurulumu (cPanel)

Bu belge, [SMS onay scripti](https://hazirsiteler.com/scriptler/sms-onay-scripti) paketini kendi hostinginize nasıl kuracağınızı anlatır. Uğraşmak istemezseniz hosting bilgilerinizi iletin, [kurulumu ücretsiz yapalım](https://hazirsiteler.com/ucretsiz-kurulum).

## Gerekenler

- PHP 8.2, 8.3 ve 8.4
- MySQL veya MariaDB
- Alan adınızın hostinge yönlendirilmiş olması
- SSL sertifikası
- Zamanlanmış görev (cron): Dakikada bir cron gerekir
- Tedarikçi hesabı: HeroSMS API

## Adımlar

1. **PHP sürümü:** cPanel'de MultiPHP Yöneticisi ekranından alan adınız için uygun PHP sürümünü seçin.
2. **Veritabanı:** MySQL Veritabanı Sihirbazı ile veritabanı ve kullanıcı açın, kullanıcıya tüm yetkileri verin.
3. **Dosyalar:** ZIP dosyasını `public_html` içine yükleyip orada çıkarın. Dosyalar alt klasörde kalmasın.
4. **Sihirbaz:** Tarayıcıda `alanadiniz.com/install` adresini açın, veritabanı bilgilerini ve yönetici hesabını girin.
5. **Temizlik:** Kurulum bitince `install` klasörünü silin.
6. **E-posta:** Panelde SMTP bilgilerini girip deneme e-postası gönderin.
7. **Cron:** cPanel'de Cron Jobs ekranından panelde yazan komutu ekleyin. Dakikada bir cron gerekir.

## İlk ayarlar

- HeroSMS hesabınızı açıp bağlantı testini çalıştırın.
- Kur ve kâr kurallarını belirleyin.
- Servis ve ülke listesini sadeleştirin.
- Kullanım koşullarını ve iade kuralını yazın.

## Sık görülen hatalar

| Belirti | Olası neden |
| --- | --- |
| 500 hatası | PHP sürümü eski ya da `.htaccess` yüklenmemiş |
| Veritabanına bağlanılamadı | Kullanıcı veritabanına eklenmemiş veya şifre yanlış |
| Sayfalar 404 veriyor | `.htaccess` eksik ya da mod_rewrite kapalı |
| E-posta gelmiyor | SMTP bilgileri girilmemiş |

[SMS Onay Scripti sayfasına dön ve satın al](https://hazirsiteler.com/scriptler/sms-onay-scripti)
