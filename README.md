# DersOdak (Kişisel Android Uygulaması)

Ders çalışırken seçtiğin uygulamaların bildirimlerini Pomodoro / çalışma zamanlayıcısına bağlı olarak otomatik susturan kişisel bir Android uygulamasıdır.

## Bilgisayar Olmadan Telefonundan APK Alma (GitHub Actions)

1. Bu `.zip` dosyasını telefonunda **Dosyalar** uygulamasından bir klasöre çıkar.
2. Tarayıcıdan [github.com](https://github.com) adresine girip ücretsiz bir hesap aç (veya giriş yap).
3. **New repository** (Yeni depo) oluştur; adını `DersOdak` yap ve **Public** (veya Private) seçip **Create repository**'ye dokun.
4. Deponun içinde **uploading an existing file** bağlantısına dokun ve `DersOdak` klasörünün **içindeki** tüm dosya/klasörleri (`.github` klasörü dahil) yükleyip **Commit changes** de.
   - Mobil tarayıcı gizli `.github` klasörünü yüklemezse: GitHub'da **Add file → Create new file** seçeneğine dokun, dosya adı kutusuna `.github/workflows/build-apk.yml` yaz ve `build-apk.yml` içeriğini yapıştırıp kaydet.
5. Üst menüden **Actions** sekmesine gir. **DersOdak APK Derle** çalışması yeşil tik (başarılı) olduğunda üzerine dokun.
6. En alttaki **Artifacts** bölümünden **DersOdak-debug-apk** dosyasını indir, zip içinden `app-debug.apk` dosyasını çıkar ve telefonuna kur.

## Telefonda İlk Ayarlar

1. Uygulamayı açıp üstteki uyarı kartından **İzin Ayarlarını Aç**'a dokun ve **DersOdak** için **Bildirim Erişimi** iznini aç.
   - Android 13+ cihazlarda "Kısıtlanmış ayar" uyarısı çıkarsa: *Ayarlar → Uygulamalar → DersOdak → Sağ üstteki üç nokta → Kısıtlanmış ayarlara izin ver* adımını uygula.
2. **Uygulamalar** sekmesinden ders çalışırken bildirimini engellemek istediğin uygulamaları seç.
3. **Zamanlayıcı** sekmesinden süreni seçip **Çalışmayı Başlat**'a dokun.
4. *(Öneri)* Uzun oturumlarda sistemin sayacı kapatmaması için *Ayarlar → Uygulamalar → DersOdak → Pil → Kısıtlamasız* seçeneğini aç.
