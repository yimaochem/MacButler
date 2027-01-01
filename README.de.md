<div align="center">

![MacButler banner](docs/images/banner.png)

# MacButler · Mac管家

**macOS-Systemverwaltung und Hardwaresteuerung für Hackintosh und echte Macs (Intel / Apple Silicon)**

Systemmonitor · Lüftersteuerung · AlienFX-Beleuchtung · Treiberverwaltung · Handyverbindung

![version](https://img.shields.io/badge/version-2.3.483-green)
![macOS](https://img.shields.io/badge/macOS-13.0+-9cf)
![arch](https://img.shields.io/badge/arch-universal%20x86__64%20%2B%20arm64-blue)
![UI](https://img.shields.io/badge/UI-SwiftUI-orange)
![OpenCore](https://img.shields.io/badge/OpenCore-Hackintosh-777)
![License](https://img.shields.io/badge/license-NO%20CLAUDE%20%C2%B7%20All%20Rights%20Reserved-red)

[简体中文](README.md) · [繁體中文（台灣）](README.zh-TW.md) · [繁體中文（香港）](README.zh-HK.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)
[Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Català](README.ca.md) · [Türkçe](README.tr.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Slovenčina](README.sk.md) · [Releases](https://github.com/yimaochem/MacButler/releases) · [Issues](https://github.com/yimaochem/MacButler/issues)

[**⬇️ 2.3.483 herunterladen 2.3.483**](https://github.com/yimaochem/MacButler/releases/download/v2.3.483/MacButler-2.3.483.dmg) · [Versionshinweise](https://github.com/yimaochem/MacButler/releases/tag/v2.3.483) · [Änderungsprotokoll](CHANGELOG.md)

</div>

---

## Überblick

MacButler (Mac管家) ist ein natives SwiftUI-Werkzeug für macOS, das Systemüberwachung, Leistungsmodi, Lüftersteuerung, AlienFX-Beleuchtung, Treiberaktualisierung, Diagnose, EFI-Backup und Handyverbindung in 15 Seiten vereint. Werte stammen aus echten Hardwarekanälen; nicht verfügbare Kanäle werden mit Begründung gekennzeichnet statt mit erfundenen Zahlen. Derzeit sind 47 Modellprofile abgedeckt.

- **Überwachen**: Systemübersicht, 15-Minuten-Kurven, Live-Netzwerk, Laufwerke und Prozessrangliste.
- **Anpassen**: fünf Lüfter-/Leistungsmodi, manuelle Lüftersteuerung, Beleuchtung, Menüleiste und Datenschutz.
- **Warten**: Cache-Reinigung, App-Verwaltung, Treiber (MacButlerEC / NullMoth / WhateverXe / XeGfx), OCLP-Branch und EFI-Backup.
- **System**: Handy-Spiegelung per USB/WLAN, desktopähnlicher Modus, erweiterte Funktionen und Einstellungen.

## Sprachen

Die Oberfläche unterstützt 18 Sprachen (Deutsch, Englisch, Chinesisch, Japanisch, Koreanisch, Französisch, Spanisch, Portugiesisch (Brasilien), Italienisch, Niederländisch, Katalanisch, Türkisch, Russisch, Ukrainisch, Tschechisch, Slowakisch und weitere); die Sprache lässt sich in der App wechseln.

## Installation

1. Laden Sie die aktuelle `MacButler-<Version>.dmg` von den Releases herunter.
2. Öffnen Sie die DMG und ziehen Sie `Mac管家.app` in den Programme-Ordner.
3. Falls Gatekeeper den ersten Start blockiert: Rechtsklick auf die App → Öffnen. Die Builds sind selbstsigniert und nicht notarisiert.

## Links

- GitHub Releases, Issues und QQ-Gruppe: siehe die Links oben.
- [docs/INDEX.md](docs/INDEX.md) · [README.md](README.md) · [README.en.md](README.en.md)

## Lizenz

Dieses Repository und die Releases sind **proprietäre Werke mit geschlossenem Quellcode. Alle Rechte vorbehalten.** Sie sind nicht quelloffen; die vollständigen Bedingungen stehen in [LICENSE](LICENSE) (SPDX: `LicenseRef-MacButler-NoClaude-1.0`).

## Haftungsausschluss

Das Werkzeug dient der Hardwareüberwachung und Geräteverbindung in Hackintosh- und Mac-Umgebungen. Schreibzugriffe auf Lüfter, EC oder Treiber erfolgen auf eigenes Risiko; der Autor haftet nicht für daraus entstehende Systemprobleme.
