# Firefox Beta OLED  

[English](../../README.md) ∙ [Türkçe](README_TR.md) ∙ [简体中文](README_ZH.md)

[![Durum: Arşivlendi](https://img.shields.io/badge/durum-arşivlendi-red.svg)](https://github.com/kerimdemirkaynak/Firefox-Beta-OLED)
[![Arch: arm64-v8a](https://img.shields.io/badge/arch-arm64__v8a-blue.svg)](https://en.wikipedia.org/wiki/AArch64)
[![Arch: armeabi-v7a](https://img.shields.io/badge/arch-armeabi__v7a-green.svg)](https://en.wikipedia.org/wiki/ARM_architecture)
[![Arch: x86_64](https://img.shields.io/badge/arch-x86__64-orange.svg)](https://en.wikipedia.org/wiki/X86-64)

🌐 **[Resmi Web Sitesi](https://kerimdemirkaynak.github.io/Firefox-Beta-OLED)**

> [!IMPORTANT]
> **Depo Arşivlendi — Firefox Beta'ya Resmi OLED Desteği Eklendi**
>
> Mozilla, Android için [Mozilla Firefox Beta](https://play.google.com/store/apps/details?id=org.mozilla.firefox_beta) tarayıcısına doğrudan yerel OLED (**Simsiyah**) tema desteğini ekledi. Resmi destek artık tarayıcının içinde yer aldığı için otomatik APK derlemeleri durdurulmuş ve bu depo arşivlenmiştir.

### Resmi Sürüme Geçiş ve OLED Temasını Etkinleştirme
Yamalı APK dosyası Mozilla'nın resmi sürümünden farklı bir imza anahtarı kullandığı için, kurulum sırasında imza çakışması yaşanmaması adına önce yamalı sürümü kaldırmanız gerekir:

1. *(İsteğe bağlı)* Yer imlerinizi, sekmelerinizi ve ayarlarınızı **Mozilla Hesabı eşitlemesi** ile yedekleyin; ardından **yamalı Firefox Beta uygulamasını cihazınızdan kaldırın**.
2. Google Play Store üzerinden resmi **[Mozilla Firefox Beta](https://play.google.com/store/apps/details?id=org.mozilla.firefox_beta)** uygulamasını yükleyin.
3. **Ayarlar > Firefox Beta hakkında** bölümüne girin ve *"Hata ayıklama menüsü etkinleştirildi"* mesajı görünene kadar Firefox Beta logosuna **5 kez** dokunun.
4. **Ayarlar** menüsüne geri dönün, **Gizli Ayarlar (Secret Settings)** bölümünü açın ve **Show OLED Theme option** seçeneğini etkinleştirin.
5. **Ayarlar > Özelleştir > Tema** yolunu izleyin ve **Simsiyah** seçeneğini işaretleyin.

---

### Proje Hakkında (Arşiv)
Mozilla'nın resmi desteğinden önce bu proje, resmi tarayıcıdaki tam siyah karanlık mod eksikliğini gidermek amacıyla Android için Mozilla Firefox Beta uygulamasına gerçek bir AMOLED karanlık tema (`#000000`) uyguluyordu. [Ironfox-OLEDDark](https://github.com/ArtikusHG/Ironfox-OLEDDark) projesinden ilham alan bu depo, tarayıcının otomatik olarak güncellenen yamalı bir sürümünü sunmaktaydı.

#### Eski Özellikler
- **Tam Otomatik Güncellemeler:** Mozilla'nın resmi FTP sunucularından en güncel Firefox Beta sürümlerini çeker ve GitHub Actions aracılığıyla her 5 günde bir yamalı yeni APK yayınlardı.
- **Çoklu Mimari Desteği:** `arm64-v8a` (çoğu modern cihaz), `armeabi-v7a` (eski cihazlar) ve `x86_64` (emülatörler/tabletler) için ayrı APK dosyaları sunardı.
- **Kuruluma Hazır (İmzalı APK):** Yayınlanan APK dosyaları derleme sürecinde otomatik olarak imzalandığı için ek bir işlem gerektirmeden doğrudan kurulabilirdi.
- **Gerçek Siyah Tema:** AMOLED ekranlarda pil tüketimini önemli ölçüde azaltmak ve düşük ışıklı ortamlarda göz konforunu artırmak için OLED uyumlu `#000000` renk paleti uygulardı.

#### Eski Sürümlerin Kurulumu
1. Eski yamalı sürümlere hâlâ ihtiyacınız varsa arşivlenmiş [Sürümler](https://github.com/kerimdemirkaynak/Firefox-Beta-OLED/releases) sayfasını ziyaret edin.
2. Cihazınızın mimarisine uygun `.apk` dosyasını indirin (ör. `fenix-oled-<sürüm>-arm64-v8a.apk`).
3. APK dosyasını Android cihazınıza kurun (cihaz ayarlarından *"Bilinmeyen kaynaklardan uygulama yükleme"* iznini vermeniz gerekebilir).

---

*Not: Güvenlik yamalarını ve tarayıcı güncellemelerini almaya devam etmek için mevcut kullanıcıların resmi Google Play Firefox Beta sürümüne geçmeleri önemle tavsiye edilir.*
