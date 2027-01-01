<div align="center">

![MacButler banner](docs/images/banner.png)

# MacButler · Mac管家

**Керування системою та апаратне керування macOS для Hackintosh і справжніх Mac (Intel / Apple Silicon)**

Монітор системи · Керування вентиляторами · Підсвітка AlienFX · Менеджер драйверів · Підключення телефона

![version](https://img.shields.io/badge/version-2.3.483-green)
![macOS](https://img.shields.io/badge/macOS-13.0+-9cf)
![arch](https://img.shields.io/badge/arch-universal%20x86__64%20%2B%20arm64-blue)
![UI](https://img.shields.io/badge/UI-SwiftUI-orange)
![OpenCore](https://img.shields.io/badge/OpenCore-Hackintosh-777)
![License](https://img.shields.io/badge/license-NO%20CLAUDE%20%C2%B7%20All%20Rights%20Reserved-red)

[简体中文](README.md) · [繁體中文（台灣）](README.zh-TW.md) · [繁體中文（香港）](README.zh-HK.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)
[Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Català](README.ca.md) · [Türkçe](README.tr.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Slovenčina](README.sk.md) · [Releases](https://github.com/yimaochem/MacButler/releases) · [Issues](https://github.com/yimaochem/MacButler/issues)

[**⬇️ Завантажити 2.3.483 2.3.483**](https://github.com/yimaochem/MacButler/releases/download/v2.3.483/MacButler-2.3.483.dmg) · [Примітки до випуску](https://github.com/yimaochem/MacButler/releases/tag/v2.3.483) · [Журнал змін](CHANGELOG.md)

</div>

---

## Огляд

MacButler (Mac管家) — нативний інструмент для macOS на SwiftUI, що поєднує моніторинг у реальному часі, режими продуктивності, керування вентиляторами, підсвітку AlienFX, оновлення драйверів, діагностику, резервну копію EFI та підключення телефона на 15 сторінках. Дані надходять із реальних апаратних каналів; недоступні параметри показуються з причиною, а не вигаданими числами. Підтримується 47 профілів моделей.

- **Моніторинг**: зведення системи, графіки за 15 хвилин, мережа в реальному часі, диски та рейтинг процесів.
- **Налаштування**: п’ять режимів продуктивності/вентиляторів, ручне керування, підсвітка, рядок меню та приватність.
- **Обслуговування**: очищення кешу, керування застосунками, драйвери (MacButlerEC / NullMoth / WhateverXe / XeGfx), гілка OCLP і резервна копія EFI.
- **Система**: трансляція телефона через USB/Wi-Fi, режим робочого столу, розширені функції та налаштування.

## Мови

Інтерфейс підтримує 18 мов (українська, англійська, китайська, японська, корейська, німецька, французька, іспанська, бразильська португальська, італійська, нідерландська, каталанська, турецька, російська, чеська, словацька тощо); мову можна змінити в застосунку.

## Встановлення

1. Завантажте останній `MacButler-<версія>.dmg` у розділі Releases.
2. Відкрийте DMG і перетягніть `Mac管家.app` до папки «Програми».
3. Якщо Gatekeeper блокує перший запуск: правий клік на застосунку → «Відкрити». Збірки самопідписані та не нотарізовані.

## Посилання

- GitHub Releases, Issues і група QQ: див. посилання вище.
- [docs/INDEX.md](docs/INDEX.md) · [README.md](README.md) · [README.en.md](README.en.md)

## Ліцензія

Цей репозиторій і його випуски — **власницькі роботи із закритим кодом. Усі права захищені.** Вони не є відкритим кодом; повні умови див. у [LICENSE](LICENSE) (SPDX: `LicenseRef-MacButler-NoClaude-1.0`).

## Відмова від відповідальності

Інструмент призначено для моніторингу обладнання та підключення пристроїв у середовищах Hackintosh і Mac. Операції низького рівня (вентилятори, EC, драйвери) виконуються на ваш ризик; автор не відповідає за спричинені проблеми системи.
