<div align="center">

![MacButler banner](docs/images/banner.png)

# MacButler · Mac管家

**Gestione di sistema e controllo hardware per macOS su Hackintosh e Mac originali (Intel / Apple Silicon)**

Monitor di sistema · Controllo ventole · Illuminazione AlienFX · Gestione driver · Connessione telefono

![version](https://img.shields.io/badge/version-2.3.483-green)
![macOS](https://img.shields.io/badge/macOS-13.0+-9cf)
![arch](https://img.shields.io/badge/arch-universal%20x86__64%20%2B%20arm64-blue)
![UI](https://img.shields.io/badge/UI-SwiftUI-orange)
![OpenCore](https://img.shields.io/badge/OpenCore-Hackintosh-777)
![License](https://img.shields.io/badge/license-NO%20CLAUDE%20%C2%B7%20All%20Rights%20Reserved-red)

[简体中文](README.md) · [繁體中文（台灣）](README.zh-TW.md) · [繁體中文（香港）](README.zh-HK.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)
[Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Català](README.ca.md) · [Türkçe](README.tr.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Slovenčina](README.sk.md) · [Releases](https://github.com/yimaochem/MacButler/releases) · [Issues](https://github.com/yimaochem/MacButler/issues)

[**⬇️ Scarica 2.3.483 2.3.483**](https://github.com/yimaochem/MacButler/releases/download/v2.3.483/MacButler-2.3.483.dmg) · [Note di rilascio](https://github.com/yimaochem/MacButler/releases/tag/v2.3.483) · [Registro modifiche](CHANGELOG.md)

</div>

---

## Panoramica

MacButler (Mac管家) è uno strumento nativo in SwiftUI per macOS che riunisce monitoraggio in tempo reale, modalità prestazioni, controllo ventole, illuminazione AlienFX, aggiornamento driver, diagnostica, backup EFI e connessione telefono in 15 pagine. I valori provengono da canali hardware reali; ciò che non è disponibile viene indicato con il motivo invece di numeri inventati. Sono inclusi 47 profili di modello.

- **Monitora**: panoramica di sistema, curve di 15 minuti, rete in tempo reale, dischi e classifica processi.
- **Regola**: cinque modalità prestazioni/ventole, controllo manuale, illuminazione, barra dei menu e privacy.
- **Mantieni**: pulizia cache, gestione app, driver (MacButlerEC / NullMoth / WhateverXe / XeGfx), ramo OCLP e backup EFI.
- **Sistema**: mirror del telefono via USB/Wi-Fi, modalità desktop, funzioni avanzate e impostazioni.

## Lingue

L’interfaccia supporta 18 lingue (italiano, inglese, cinese, giapponese, coreano, tedesco, francese, spagnolo, portoghese brasiliano, olandese, catalano, turco, russo, ucraino, ceco, slovacco ecc.) e la lingua si cambia dall’app.

## Installazione

1. Scarica l’ultimo `MacButler-<versione>.dmg` da Releases.
2. Apri il DMG e trascina `Mac管家.app` nella cartella Applicazioni.
3. Se Gatekeeper blocca il primo avvio: clic destro sull’app → Apri. Le build sono autofirmate e non notarizzate.

## Link

- Release GitHub, Issues e gruppo QQ: vedi i link in alto.
- [docs/INDEX.md](docs/INDEX.md) · [README.md](README.md) · [README.en.md](README.en.md)

## Licenza

Questo repository e le sue release sono **opere proprietarie a codice chiuso. Tutti i diritti riservati.** Non sono open source; consulta [LICENSE](LICENSE) per i termini completi (SPDX: `LicenseRef-MacButler-NoClaude-1.0`).

## Esclusione di responsabilità

Lo strumento è destinato al monitoraggio hardware e alla connessione di dispositivi in ambienti Hackintosh e Mac. Le scritture di basso livello (ventole, EC, driver) sono a rischio dell’utente; l’autore non è responsabile dei problemi di sistema derivanti.
