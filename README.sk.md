<div align="center">

![MacButler banner](docs/images/banner.png)

# MacButler · Mac管家

**Správa systému a ovládanie hardvéru macOS pre Hackintosh a originálne Macy (Intel / Apple Silicon)**

Monitor systému · Ovládanie ventilátorov · Osvetlenie AlienFX · Správca ovládačov · Pripojenie telefónu

![version](https://img.shields.io/badge/version-2.3.483-green)
![macOS](https://img.shields.io/badge/macOS-13.0+-9cf)
![arch](https://img.shields.io/badge/arch-universal%20x86__64%20%2B%20arm64-blue)
![UI](https://img.shields.io/badge/UI-SwiftUI-orange)
![OpenCore](https://img.shields.io/badge/OpenCore-Hackintosh-777)
![License](https://img.shields.io/badge/license-NO%20CLAUDE%20%C2%B7%20All%20Rights%20Reserved-red)

[简体中文](README.md) · [繁體中文（台灣）](README.zh-TW.md) · [繁體中文（香港）](README.zh-HK.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)
[Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Català](README.ca.md) · [Türkçe](README.tr.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Slovenčina](README.sk.md) · [Releases](https://github.com/yimaochem/MacButler/releases) · [Issues](https://github.com/yimaochem/MacButler/issues)

[**⬇️ Stiahnuť 2.3.483 2.3.483**](https://github.com/yimaochem/MacButler/releases/download/v2.3.483/MacButler-2.3.483.dmg) · [Poznámky k vydaniu](https://github.com/yimaochem/MacButler/releases/tag/v2.3.483) · [Zoznam zmien](CHANGELOG.md)

</div>

---

## Prehľad

MacButler (Mac管家) je natívny nástroj pre macOS vo SwiftUI, ktorý na 15 stránkach spája sledovanie v reálnom čase, výkonnostné režimy, ovládanie ventilátorov, osvetlenie AlienFX, aktualizácie ovládačov, diagnostiku, zálohu EFI a pripojenie telefónu. Hodnoty pochádzajú zo skutočných hardvérových kanálov; nedostupné položky sa zobrazia s dôvodom namiesto vymyslených čísel. K dispozícii je 47 profilov modelov.

- **Sledovať**: prehľad systému, krivky za 15 minút, živá sieť, disky a rebríček procesov.
- **Ladiť**: päť režimov výkonu/ventilátorov, ručné ovládanie, osvetlenie, panel ponuky a súkromie.
- **Spravovať**: čistenie vyrovnávacej pamäte, správa aplikácií, ovládače (MacButlerEC / NullMoth / WhateverXe / XeGfx), vetva OCLP a záloha EFI.
- **Systém**: zrkadlenie telefónu cez USB/Wi-Fi, režim pracovnej plochy, pokročilé funkcie a nastavenia.

## Jazyky

Rozhranie podporuje 18 jazykov (slovenčina, angličtina, čínština, japončina, kórejčina, nemčina, francúzština, španielčina, brazílska portugalčina, taliančina, holandčina, katalánčina, turečtina, ruština, ukrajinčina, čeština atď.) a jazyk možno zmeniť priamo v aplikácii.

## Inštalácia

1. Stiahnite najnovší `MacButler-<verzia>.dmg` v sekcii Releases.
2. Otvorte DMG a pretiahnite `Mac管家.app` do priečinka Aplikácie.
3. Ak Gatekeeper zablokuje prvé spustenie: kliknite pravým tlačidlom na aplikáciu → Otvoriť. Zostavenia sú vlastnoručne podpísané a nie sú notarizované.

## Odkazy

- GitHub Releases, Issues a skupina QQ: pozri odkazy vyššie.
- [docs/INDEX.md](docs/INDEX.md) · [README.md](README.md) · [README.en.md](README.en.md)

## Licencia

Toto úložisko a jeho vydania sú **proprietárne diela s uzavretým zdrojovým kódom. Všetky práva vyhradené.** Nie sú open source; úplné podmienky nájdete v [LICENSE](LICENSE) (SPDX: `LicenseRef-MacButler-NoClaude-1.0`).

## Vyhlásenie o zodpovednosti

Nástroj je určený na sledovanie hardvéru a pripájanie zariadení v prostredí Hackintosh a Mac. Nízkoúrovňové zápisy (ventilátory, EC, ovládače) sú na vlastné riziko; autor nezodpovedá za z nich vzniknuté systémové problémy.
