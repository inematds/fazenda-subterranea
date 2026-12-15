# Underground farm

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![Underground farm](guia/assets/banner-en.jpg)](https://inematds.github.io/fazenda-subterranea/guia/en/)

## What it is

A buried farm that produces food without relying on the sun: a hydroponic **garden** under LED light, **fish** that feed the plants (aquaponics), a **chicken coop**, **mushrooms** and a **worm bin**, all linked in a cycle where one module's waste is another's food. This project explains how each module works, the build order in 8 steps and the limits with no sugar-coating, with a source for every number. It is for people with land, people preparing for a crisis, and people studying agriculture for space and Mars. The starting point was a third-party Facebook reel; the project does not use his video.

## 📖 User guide

Full guide (explainer page): **https://inematds.github.io/fazenda-subterranea/guia/en/**

## Prompt to paste into your AI

The full prompt is in the "In practice" section of the guide.

---

## Sources

- Wheeler et al., *Supplemental Food Production With Plants: A Review of NASA Research*, Frontiers in Astronomy and Space Sciences, 2021.
- FAO, *Small-scale aquaponic food production* (Technical Paper 589), via FarmHub.
- NMSU, *Important Water Quality Parameters in Aquaponics Systems* (CR-680).
- Cornell Small Farms, *Seven Stages of Cultivation* (cogumelos).
- UGA Extension, *Vermicomposting Basics*.
- EPA, *Action Level for Radon*; NIOSH, *Carbon dioxide IDLH*; NASA, *Advanced Plant Habitat*.
- Lista completa de 30 fontes, com o que foi lido e o que veio de resumo de busca: [`pesquisa.md`](pesquisa.md).

## The process, start to finish

1. 🧠 **Source**: Facebook reel downloaded and transcribed by inemavox (the transcript stays on the local machine, outside the repo).
2. 🤖 **Research**: real parameters with sources in `pesquisa.md` (in Portuguese); what has no source is marked.
3. 🤖 **Page**: `novo-guia.py` builds `guia/index.html` (PT), `guia/en/` and `guia/es/`; banners and photos via Codex.
4. ⚙️ **Check**: `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py .` until READY; independent reviewer.
5. 🧠 **Portal and publishing**: card on inema.club (`atualiza-portal`), commit and push.
6. 🤖 **Videos** through `/explicavideo` in inemaccbot, channel lives10: one explainer using the project's resources and one showing the project.

## Technical setup

Nothing to install: it is a static page (`guia/index.html`, no build). Research and sources: `pesquisa.md`. State and next steps: `CONTINUAR.md`. A `PLAYBOOK.md` (build from scratch) was left out: a physical build has no commands to run and check, and the playbook rule forbids inventing them.
