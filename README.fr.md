<div align="center">

![MacButler banner](docs/images/banner.png)

# MacButler · Mac管家

**Gestion système et contrôle matériel macOS pour Hackintosh et Mac authentiques (Intel / Apple Silicon)**

Moniteur système · Contrôle des ventilateurs · Éclairage AlienFX · Gestion des pilotes · Connexion téléphone

![version](https://img.shields.io/badge/version-2.3.483-green)
![macOS](https://img.shields.io/badge/macOS-13.0+-9cf)
![arch](https://img.shields.io/badge/arch-universal%20x86__64%20%2B%20arm64-blue)
![UI](https://img.shields.io/badge/UI-SwiftUI-orange)
![OpenCore](https://img.shields.io/badge/OpenCore-Hackintosh-777)
![License](https://img.shields.io/badge/license-NO%20CLAUDE%20%C2%B7%20All%20Rights%20Reserved-red)

[简体中文](README.md) · [繁體中文（台灣）](README.zh-TW.md) · [繁體中文（香港）](README.zh-HK.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)
[Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Català](README.ca.md) · [Türkçe](README.tr.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Slovenčina](README.sk.md) · [Releases](https://github.com/yimaochem/MacButler/releases) · [Issues](https://github.com/yimaochem/MacButler/issues)

[**⬇️ Télécharger 2.3.483 2.3.483**](https://github.com/yimaochem/MacButler/releases/download/v2.3.483/MacButler-2.3.483.dmg) · [Notes de version](https://github.com/yimaochem/MacButler/releases/tag/v2.3.483) · [Journal des modifications](CHANGELOG.md)

</div>

---

## Présentation

MacButler (Mac管家) est un outil SwiftUI natif pour macOS qui réunit surveillance système, modes de performance, contrôle des ventilateurs, éclairage AlienFX, mises à jour de pilotes, diagnostic, sauvegarde EFI et connexion téléphone dans 15 pages. Les valeurs proviennent de vrais canaux matériels ; les éléments indisponibles sont signalés avec leur raison plutôt que par des chiffres inventés. 47 profils de modèles sont pris en charge.

- **Surveiller** : vue d’ensemble, courbes sur 15 minutes, réseau en direct, disques et classement des processus.
- **Régler** : cinq modes de performance/ventilation, contrôle manuel, éclairages, barre de menus et protection de la vie privée.
- **Entretenir** : nettoyage des caches, gestion des apps, pilotes (MacButlerEC / NullMoth / WhateverXe / XeGfx), branche OCLP et sauvegarde EFI.
- **Système** : miroir du téléphone en USB/Wi-Fi, mode bureau, fonctions avancées et réglages.

## Langues

L’interface prend en charge 18 langues (français, anglais, chinois, japonais, coréen, allemand, espagnol, portugais du Brésil, italien, néerlandais, catalan, turc, russe, ukrainien, tchèque, slovaque, etc.) ; la langue se change dans l’application.

## Installation

1. Téléchargez le dernier `MacButler-<version>.dmg` depuis les Releases.
2. Ouvrez le DMG et glissez `Mac管家.app` dans le dossier Applications.
3. Si Gatekeeper bloque le premier lancement : clic droit sur l’app → Ouvrir. Les versions sont auto-signées et non notariées.

## Liens

- Releases GitHub, Issues et groupe QQ : voir les liens ci-dessus.
- [docs/INDEX.md](docs/INDEX.md) · [README.md](README.md) · [README.en.md](README.en.md)

## Licence

Ce dépôt et ses versions sont des **œuvres propriétaires à code fermé. Tous droits réservés.** Ils ne sont pas open source ; voir [LICENSE](LICENSE) pour les conditions complètes (SPDX : `LicenseRef-MacButler-NoClaude-1.0`).

## Avertissement

Cet outil est destiné à la surveillance matérielle et à la connexion d’appareils sous Hackintosh et Mac. Les écritures bas niveau (ventilateurs, EC, pilotes) se font à vos risques ; l’auteur n’est pas responsable des problèmes système qui en résultent.
