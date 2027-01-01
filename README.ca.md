<div align="center">

![MacButler banner](docs/images/banner.png)

# MacButler · Mac管家

**Gestió del sistema i control de maquinari de macOS per a Hackintosh i Macs genuïns (Intel / Apple Silicon)**

Monitor del sistema · Control de ventiladors · Il·luminació AlienFX · Gestor de controladors · Connexió amb el telèfon

![version](https://img.shields.io/badge/version-2.3.483-green)
![macOS](https://img.shields.io/badge/macOS-13.0+-9cf)
![arch](https://img.shields.io/badge/arch-universal%20x86__64%20%2B%20arm64-blue)
![UI](https://img.shields.io/badge/UI-SwiftUI-orange)
![OpenCore](https://img.shields.io/badge/OpenCore-Hackintosh-777)
![License](https://img.shields.io/badge/license-NO%20CLAUDE%20%C2%B7%20All%20Rights%20Reserved-red)

[简体中文](README.md) · [繁體中文（台灣）](README.zh-TW.md) · [繁體中文（香港）](README.zh-HK.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)
[Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Català](README.ca.md) · [Türkçe](README.tr.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Slovenčina](README.sk.md) · [Releases](https://github.com/yimaochem/MacButler/releases) · [Issues](https://github.com/yimaochem/MacButler/issues)

[**⬇️ Descarrega 2.3.483 2.3.483**](https://github.com/yimaochem/MacButler/releases/download/v2.3.483/MacButler-2.3.483.dmg) · [Notes de la versió](https://github.com/yimaochem/MacButler/releases/tag/v2.3.483) · [Registre de canvis](CHANGELOG.md)

</div>

---

## Visió general

MacButler (Mac管家) és una eina nativa en SwiftUI per a macOS que reuneix monitoratge en temps real, modes de rendiment, control de ventiladors, il·luminació AlienFX, actualització de controladors, diagnòstic, còpia de seguretat de l’EFI i connexió amb el telèfon en 15 pàgines. Les dades provenen de canals reals del maquinari; el que no està disponible s’indica amb el motiu en lloc de xifres inventades. Inclou 47 perfils de model.

- **Monitorar**: resum del sistema, corbes de 15 minuts, xarxa en directe, discs i rànquing de processos.
- **Ajustar**: cinc modes de rendiment/ventilació, control manual, il·luminació, barra de menús i privadesa.
- **Mantenir**: neteja de memòria cau, gestió d’apps, controladors (MacButlerEC / NullMoth / WhateverXe / XeGfx), branca OCLP i còpia de l’EFI.
- **Sistema**: mirall del telèfon per USB/Wi-Fi, mode escriptori, funcions avançades i configuració.

## Idiomes

La interfície admet 18 idiomes (català, anglès, xinès, japonès, coreà, alemany, francès, espanyol, portuguès del Brasil, italià, neerlandès, turc, rus, ucraïnès, txec, eslovac, etc.) i es pot canviar des de l’aplicació.

## Instal·lació

1. Descarrega l’últim `MacButler-<versió>.dmg` des de Releases.
2. Obre el DMG i arrossega `Mac管家.app` a la carpeta Aplicacions.
3. Si Gatekeeper bloqueja el primer inici: clic dret a l’app → Obrir. Les compilacions són autofirmades i no notaritzades.

## Enllaços

- Releases de GitHub, Issues i grup QQ: consulta els enllaços de dalt.
- [docs/INDEX.md](docs/INDEX.md) · [README.md](README.md) · [README.en.md](README.en.md)

## Llicència

Aquest repositori i les seues versions són **obres propietàries de codi tancat. Tots els drets reservats.** No són de codi obert; consulta [LICENSE](LICENSE) per als termes complets (SPDX: `LicenseRef-MacButler-NoClaude-1.0`).

## Avís legal

L’eina està destinada al monitoratge de maquinari i a la connexió de dispositius en entorns Hackintosh i Mac. Les escriptures de baix nivell (ventiladors, EC, controladors) són responsabilitat de l’usuari; l’autor no es fa responsable dels problemes del sistema que en derivin.
