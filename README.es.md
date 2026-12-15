# Granja subterránea

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![Granja subterránea](guia/assets/banner-es.jpg)](https://inematds.github.io/fazenda-subterranea/guia/es/)

## Qué es

Una granja enterrada que produce comida sin depender del sol: **huerto** hidropónico con LED, **peces** que abonan las plantas (acuaponía), **gallinero**, **hongos** y **lombricario**, todo unido en un ciclo en que el residuo de uno es el alimento del otro. Este proyecto explica cómo funciona cada módulo, el orden de construcción en 8 pasos y los límites sin adornos, con la fuente de cada número. Es para quien tiene terreno, quien quiere prepararse para una crisis y quien estudia agricultura para el espacio y Marte. El punto de partida fue un reel de terceros en Facebook; el proyecto no usa su video.

## 📖 Guía de uso

Guía completa (página explicativa): **https://inematds.github.io/fazenda-subterranea/guia/es/**

## Pedido para pegar en tu IA

El pedido completo está en la sección "En la práctica" de la guía.

---

## Fuentes

- Wheeler et al., *Supplemental Food Production With Plants: A Review of NASA Research*, Frontiers in Astronomy and Space Sciences, 2021.
- FAO, *Small-scale aquaponic food production* (Technical Paper 589), via FarmHub.
- NMSU, *Important Water Quality Parameters in Aquaponics Systems* (CR-680).
- Cornell Small Farms, *Seven Stages of Cultivation* (cogumelos).
- UGA Extension, *Vermicomposting Basics*.
- EPA, *Action Level for Radon*; NIOSH, *Carbon dioxide IDLH*; NASA, *Advanced Plant Habitat*.
- Lista completa de 30 fontes, com o que foi lido e o que veio de resumo de busca: [`pesquisa.md`](pesquisa.md).

## El proceso, de principio a fin

1. 🧠 **Fuente**: reel de Facebook descargado y transcrito por inemavox (la transcripción queda solo en la máquina local, fuera del repo).
2. 🤖 **Investigación**: parámetros reales con fuente en `pesquisa.md` (en portugués); lo que no tiene fuente está marcado.
3. 🤖 **Página**: `novo-guia.py` arma `guia/index.html` (PT), `guia/en/` y `guia/es/`; banners y fotos con Codex.
4. ⚙️ **Revisión**: `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py .` hasta LISTO; revisor independiente.
5. 🧠 **Portal y publicación**: tarjeta en inema.club (`atualiza-portal`), commit y push.
6. 🤖 **Videos** con `/explicavideo` en inemaccbot, canal lives10: un explicativo con los recursos del proyecto y otro que muestra el proyecto.

## Instalación técnica

No hay nada que instalar: es una página estática (`guia/index.html`, sin build). Investigación y fuentes: `pesquisa.md`. Estado y próximos pasos: `CONTINUAR.md`. Se dejó fuera un `PLAYBOOK.md` (construcción desde cero): una obra física no tiene comandos que ejecutar y comprobar, y la regla del playbook prohíbe inventarlos.
