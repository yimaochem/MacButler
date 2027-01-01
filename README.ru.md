<div align="center">

![MacButler banner](docs/images/banner.png)

# MacButler · Mac管家

**Управление системой и аппаратное управление macOS для Hackintosh и настоящих Mac (Intel / Apple Silicon)**

Монитор системы · Управление вентиляторами · Подсветка AlienFX · Менеджер драйверов · Подключение телефона

![version](https://img.shields.io/badge/version-2.3.483-green)
![macOS](https://img.shields.io/badge/macOS-13.0+-9cf)
![arch](https://img.shields.io/badge/arch-universal%20x86__64%20%2B%20arm64-blue)
![UI](https://img.shields.io/badge/UI-SwiftUI-orange)
![OpenCore](https://img.shields.io/badge/OpenCore-Hackintosh-777)
![License](https://img.shields.io/badge/license-NO%20CLAUDE%20%C2%B7%20All%20Rights%20Reserved-red)

[简体中文](README.md) · [繁體中文（台灣）](README.zh-TW.md) · [繁體中文（香港）](README.zh-HK.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)
[Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Català](README.ca.md) · [Türkçe](README.tr.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Slovenčina](README.sk.md) · [Releases](https://github.com/yimaochem/MacButler/releases) · [Issues](https://github.com/yimaochem/MacButler/issues)

[**⬇️ Скачать 2.3.483 2.3.483**](https://github.com/yimaochem/MacButler/releases/download/v2.3.483/MacButler-2.3.483.dmg) · [Примечания к выпуску](https://github.com/yimaochem/MacButler/releases/tag/v2.3.483) · [Журнал изменений](CHANGELOG.md)

</div>

---

## Обзор

MacButler (Mac管家) — нативный инструмент для macOS на SwiftUI, объединяющий мониторинг в реальном времени, режимы производительности, управление вентиляторами, подсветку AlienFX, обновление драйверов, диагностику, резервную копию EFI и подключение телефона на 15 страницах. Данные берутся из реальных аппаратных каналов; недоступные параметры показываются с причиной, а не с выдуманными числами. Поддерживается 47 профилей моделей.

- **Мониторинг**: сводка системы, графики за 15 минут, сеть в реальном времени, диски и рейтинг процессов.
- **Настройка**: пять режимов производительности/вентиляторов, ручное управление, подсветка, строка меню и приватность.
- **Обслуживание**: очистка кэша, управление приложениями, драйверы (MacButlerEC / NullMoth / WhateverXe / XeGfx), ветка OCLP и резервная копия EFI.
- **Система**: трансляция телефона по USB/Wi-Fi, режим рабочего стола, расширенные функции и настройки.

## Языки

Интерфейс поддерживает 18 языков (русский, английский, китайский, японский, корейский, немецкий, французский, испанский, бразильский португальский, итальянский, нидерландский, каталанский, турецкий, украинский, чешский, словацкий и др.); язык переключается в приложении.

## Установка

1. Скачайте последний `MacButler-<версия>.dmg` в разделе Releases.
2. Откройте DMG и перетащите `Mac管家.app` в папку «Программы».
3. Если Gatekeeper блокирует первый запуск: правый клик по приложению → «Открыть». Сборки самоподписанные и не нотаризованы.

## Ссылки

- GitHub Releases, Issues и группа QQ: см. ссылки выше.
- [docs/INDEX.md](docs/INDEX.md) · [README.md](README.md) · [README.en.md](README.en.md)

## Лицензия

Этот репозиторий и его выпуски — **проприетарные работы с закрытым исходным кодом. Все права защищены.** Они не являются открытым исходным кодом; полные условия см. в [LICENSE](LICENSE) (SPDX: `LicenseRef-MacButler-NoClaude-1.0`).

## Отказ от ответственности

Инструмент предназначен для мониторинга оборудования и подключения устройств в средах Hackintosh и Mac. Операции низкого уровня (вентиляторы, EC, драйверы) выполняются на ваш риск; автор не несёт ответственности за возникшие проблемы системы.
