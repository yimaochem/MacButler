<div align="center">

![MacButler banner](docs/images/banner.png)

# MacButler · Mac管家

**Hackintosh ve orijinal Mac’ler (Intel / Apple Silicon) için macOS sistem yönetimi ve donanım kontrolü**

Sistem izleyici · Fan kontrolü · AlienFX aydınlatma · Sürücü yönetimi · Telefon bağlantısı

![version](https://img.shields.io/badge/version-2.3.483-green)
![macOS](https://img.shields.io/badge/macOS-13.0+-9cf)
![arch](https://img.shields.io/badge/arch-universal%20x86__64%20%2B%20arm64-blue)
![UI](https://img.shields.io/badge/UI-SwiftUI-orange)
![OpenCore](https://img.shields.io/badge/OpenCore-Hackintosh-777)
![License](https://img.shields.io/badge/license-NO%20CLAUDE%20%C2%B7%20All%20Rights%20Reserved-red)

[简体中文](README.md) · [繁體中文（台灣）](README.zh-TW.md) · [繁體中文（香港）](README.zh-HK.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)
[Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Català](README.ca.md) · [Türkçe](README.tr.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Slovenčina](README.sk.md) · [Releases](https://github.com/yimaochem/MacButler/releases) · [Issues](https://github.com/yimaochem/MacButler/issues)

[**⬇️ 2.3.483 indir 2.3.483**](https://github.com/yimaochem/MacButler/releases/download/v2.3.483/MacButler-2.3.483.dmg) · [Sürüm notları](https://github.com/yimaochem/MacButler/releases/tag/v2.3.483) · [Değişiklik günlüğü](CHANGELOG.md)

</div>

---

## Genel bakış

MacButler (Mac管家), macOS için yerel SwiftUI tabanlı bir araçtır; gerçek zamanlı izleme, performans modları, fan kontrolü, AlienFX aydınlatma, sürücü güncelleme, tanılama, EFI yedeği ve telefon bağlantısını 15 sayfada birleştirir. Değerler gerçek donanım kanallarından gelir; kullanılamayan öğeler uydurma sayılar yerine nedeniyle gösterilir. 47 model profili desteklenir.

- **İzle**: sistem özeti, 15 dakikalık eğriler, canlı ağ, diskler ve işlem sıralaması.
- **Ayarla**: beş performans/fan modu, manuel kontrol, aydınlatma, menü çubuğu ve gizlilik.
- **Bakım**: önbellek temizleme, uygulama yönetimi, sürücüler (MacButlerEC / NullMoth / WhateverXe / XeGfx), OCLP dalı ve EFI yedeği.
- **Sistem**: USB/Wi-Fi ile telefon yansıtma, masaüstü modu, gelişmiş özellikler ve ayarlar.

## Diller

Arayüz 18 dili destekler (Türkçe, İngilizce, Çince, Japonca, Korece, Almanca, Fransızca, İspanyolca, Brezilya Portekizcesi, İtalyanca, Hollandaca, Katalanca, Rusça, Ukraynaca, Çekçe, Slovakça vb.) ve dil uygulama içinden değiştirilebilir.

## Kurulum

1. En son `MacButler-<sürüm>.dmg` dosyasını Releases sayfasından indirin.
2. DMG’yi açın ve `Mac管家.app` dosyasını Uygulamalar klasörüne sürükleyin.
3. Gatekeeper ilk açılışı engellerse: uygulamaya sağ tıklayın → Aç. Derlemeler kendinden imzalıdır ve noter onaylı değildir.

## Bağlantılar

- GitHub Releases, Issues ve QQ grubu: yukarıdaki bağlantılara bakın.
- [docs/INDEX.md](docs/INDEX.md) · [README.md](README.md) · [README.en.md](README.en.md)

## Lisans

Bu depo ve sürümleri **tescilli, kapalı kaynaklı eserlerdir. Tüm hakları saklıdır.** Açık kaynak değildir; tam şartlar için [LICENSE](LICENSE) dosyasına bakın (SPDX: `LicenseRef-MacButler-NoClaude-1.0`).

## Yasal uyarı

Bu araç Hackintosh ve Mac ortamlarında donanım izleme ve cihaz bağlantısı içindir. Düşük seviyeli yazma işlemleri (fan, EC, sürücü) kullanıcı sorumluluğundadır; yazar bundan doğacak sistem sorunlarından sorumlu değildir.
