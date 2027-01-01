<div align="center">

![MacButler banner](docs/images/banner.png)

# MacButler · Mac管家

**Gestión del sistema y control de hardware de macOS para Hackintosh y Mac genuinos (Intel / Apple Silicon)**

Monitor del sistema · Control de ventiladores · Iluminación AlienFX · Gestión de controladores · Conexión con el teléfono

![version](https://img.shields.io/badge/version-2.3.483-green)
![macOS](https://img.shields.io/badge/macOS-13.0+-9cf)
![arch](https://img.shields.io/badge/arch-universal%20x86__64%20%2B%20arm64-blue)
![UI](https://img.shields.io/badge/UI-SwiftUI-orange)
![OpenCore](https://img.shields.io/badge/OpenCore-Hackintosh-777)
![License](https://img.shields.io/badge/license-NO%20CLAUDE%20%C2%B7%20All%20Rights%20Reserved-red)

[简体中文](README.md) · [繁體中文（台灣）](README.zh-TW.md) · [繁體中文（香港）](README.zh-HK.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md)
[Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [Italiano](README.it.md) · [Nederlands](README.nl.md) · [Català](README.ca.md) · [Türkçe](README.tr.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Čeština](README.cs.md) · [Slovenčina](README.sk.md) · [Releases](https://github.com/yimaochem/MacButler/releases) · [Issues](https://github.com/yimaochem/MacButler/issues)

[**⬇️ Descargar 2.3.483 2.3.483**](https://github.com/yimaochem/MacButler/releases/download/v2.3.483/MacButler-2.3.483.dmg) · [Notas de la versión](https://github.com/yimaochem/MacButler/releases/tag/v2.3.483) · [Registro de cambios](CHANGELOG.md)

</div>

---

## Descripción general

MacButler (Mac管家) es una herramienta nativa en SwiftUI para macOS que reúne monitorización en tiempo real, modos de rendimiento, control de ventiladores, iluminación AlienFX, actualización de controladores, diagnóstico, copia de EFI y conexión con el teléfono en 15 páginas. Los datos proceden de canales reales del hardware; lo no disponible se indica con su motivo en lugar de mostrar cifras inventadas. Incluye 47 perfiles de modelo.

- **Monitorizar**: resumen del sistema, curvas de 15 minutos, red en vivo, discos y ranking de procesos.
- **Ajustar**: cinco modos de rendimiento/ventilación, control manual, iluminación, barra de menús y privacidad.
- **Mantener**: limpieza de caché, gestión de apps, controladores (MacButlerEC / NullMoth / WhateverXe / XeGfx), rama OCLP y copia de EFI.
- **Sistema**: reflejo del teléfono por USB/Wi-Fi, modo escritorio, funciones avanzadas y ajustes.

## Idiomas

La interfaz admite 18 idiomas (español, inglés, chino, japonés, coreano, alemán, francés, portugués de Brasil, italiano, neerlandés, catalán, turco, ruso, ucraniano, checo, eslovaco, etc.) y se puede cambiar desde la app.

## Instalación

1. Descarga el último `MacButler-<versión>.dmg` desde Releases.
2. Abre el DMG y arrastra `Mac管家.app` a la carpeta Aplicaciones.
3. Si Gatekeeper bloquea el primer inicio: clic derecho en la app → Abrir. Las compilaciones están auto-firmadas y no notarizadas.

## Enlaces

- Releases de GitHub, Issues y grupo QQ: consulta los enlaces de arriba.
- [docs/INDEX.md](docs/INDEX.md) · [README.md](README.md) · [README.en.md](README.en.md)

## Licencia

Este repositorio y sus versiones son **obras propietarias de código cerrado. Todos los derechos reservados.** No son de código abierto; consulta [LICENSE](LICENSE) para los términos completos (SPDX: `LicenseRef-MacButler-NoClaude-1.0`).

## Aviso legal

Esta herramienta está destinada a la monitorización de hardware y conexión de dispositivos en entornos Hackintosh y Mac. Las escrituras de bajo nivel (ventiladores, EC, controladores) son responsabilidad del usuario; el autor no se hace responsable de los problemas del sistema derivados.
