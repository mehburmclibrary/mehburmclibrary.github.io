# Değişiklik Günlüğü

Biçim [Keep a Changelog](https://keepachangelog.com/tr/1.1.0/) temellidir; sürümler
[SemVer](https://semver.org/lang/tr/) izler.

## [Unreleased]

## [1.1.0] - 2026-12-31

### Değişti

- Yeni MehburMC logosu: site simgeleri ve bağlantı paylaşılınca çıkan önizleme görseli yenilendi.
- Telefonda kütüphane sayfasının filtreleri sadeleşti: loader, sürüm ve sıralama "Daha fazla filtre"
  düğmesinin arkasında; böylece ilk ekranda içerikler de görünüyor.

### Eklendi

- Ana sayfada MehburMC Launcher sitesine giden bir tanıtım kartı.
- İçerik sayfasında "Launcher'da aç" düğmesi: içerik MehburMC Launcher'ın Kütüphane sekmesinde açılır.
  Launcher açılmazsa indirme sayfası önerilir.
- Arama motorları için site haritası (sitemap.xml) ve her içerik sayfası için kalıcı adres.
- Bağlantı Discord, WhatsApp gibi yerlerde paylaşılınca görünen önizleme görseli.

### Düzeltildi

- Açık temada bazı yazılar zeminle yeterince ayrışmıyordu (erişilebilirlik); renk koyulaştırıldı.
- İçerik sayfası yüklenirken alt bilgi aşağı zıplıyordu.
- Telefonda küçük kalan düğme ve bağlantılar ("Şifremi unuttum", "Kayıt ol", "Şikâyet et" gibi)
  parmakla rahat basılacak büyüklüğe getirildi.

## [1.0.0] - 2026-11-18

### Eklendi

- Siteden içerik yükleme: tür seç, dosyayı sürükle-bırak; dosya MehburMC Launcher'daki kurallarla
  otomatik kontrol edilir, sonra yöneticilerin onayına düşer.
- "Yüklediklerim" sayfası: yüklemelerin onay durumu, yönetici notları ve geri çekme.
- İçerik sayfasında "Şikâyet et".
- Hesap sayfası: MehburMC Launcher'daki hesapla giriş, kayıt (e-postaya gelen 6 haneli kodla),
  şifre sıfırlama ve Google ile giriş. Banlı hesaplar ban süresini ve sebebini görüyor.
- Hesap sayfasında hesap adları listeleniyor ve yeni ad eklenebiliyor.
- Üst menüde "Giriş yap" / "Hesabım" bağlantısı.

## [0.2.0] - 2026-11-18

### Eklendi

- Kütüphane sayfası: onaylı modlar, modpack'ler, resource pack'ler ve shader'lar giriş yapmadan
  aranıp tür, loader ve Minecraft sürümüne göre filtrelenebiliyor; arama bağlantı olarak
  paylaşılabiliyor.
- İçerik sayfası: bilgiler, kurulum ipucu ve SHA-1 ile birlikte giriş yapmadan indirme.
- Ana sayfada son eklenen içerikler gösteriliyor; "çok yakında" kutusu kalktı.

## [0.1.0] - 2026-11-18

### Eklendi

- Sitenin iskeleti kuruldu: MehburMC Launcher sitesiyle aynı görünümde üst menü, alt bilgi,
  tanıtım sayfası ve 404 sayfası.
- Açık/koyu tema ve Türkçe/İngilizce dil anahtarı eklendi; seçimler tarayıcıda hatırlanıyor.
- Her değişiklikte testler GitHub'da otomatik çalışıyor, geçerse site kendiliğinden yayınlanıyor.

[Unreleased]: https://github.com/mehburmclibrary/mehburmclibrary.github.io/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/mehburmclibrary/mehburmclibrary.github.io/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/mehburmclibrary/mehburmclibrary.github.io/compare/v0.2.0...v1.0.0
[0.2.0]: https://github.com/mehburmclibrary/mehburmclibrary.github.io/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/mehburmclibrary/mehburmclibrary.github.io/releases/tag/v0.1.0
