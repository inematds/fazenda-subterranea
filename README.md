# Fazenda subterrânea

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![Fazenda subterrânea](guia/assets/banner.jpg)](https://inematds.github.io/fazenda-subterranea/guia/)

## O que é

Uma fazenda enterrada que produz comida sem depender do sol: **horta** hidropônica com LED, **peixes** que adubam as plantas (aquaponia), **galinheiro**, **cogumelos** e **minhocário**, tudo ligado num ciclo em que o resíduo de um é o alimento do outro. Este projeto explica como cada módulo funciona, a ordem de construção em 8 passos e os limites sem enfeite, com a fonte de cada número. É para quem tem terreno, quer se preparar para uma crise ou estuda agricultura para o espaço e Marte. O ponto de partida foi um reel de terceiro no Facebook; o projeto não usa o vídeo dele.

## 📖 Guia de uso

Guia completo (página explicativa): **https://inematds.github.io/fazenda-subterranea/guia/**

## Pedido para colar na sua IA

O pedido completo está na seção "Na prática" do guia.

---

## Fontes

- Wheeler et al., *Supplemental Food Production With Plants: A Review of NASA Research*, Frontiers in Astronomy and Space Sciences, 2021.
- FAO, *Small-scale aquaponic food production* (Technical Paper 589), via FarmHub.
- NMSU, *Important Water Quality Parameters in Aquaponics Systems* (CR-680).
- Cornell Small Farms, *Seven Stages of Cultivation* (cogumelos).
- UGA Extension, *Vermicomposting Basics*.
- EPA, *Action Level for Radon*; NIOSH, *Carbon dioxide IDLH*; NASA, *Advanced Plant Habitat*.
- Lista completa de 30 fontes, com o que foi lido e o que veio de resumo de busca: [`pesquisa.md`](pesquisa.md).

## O processo, do início ao fim

1. 🧠 **Fonte**: reel do Facebook baixado e transcrito pelo inemavox (transcrição fica só na máquina local, fora do repo).
2. 🤖 **Pesquisa**: parâmetros reais com fonte em `pesquisa.md`; o que não tem fonte está marcado.
3. 🤖 **Página**: `novo-guia.py` monta `guia/index.html` (PT), `guia/en/` e `guia/es/`; banners e fotos pelo Codex.
4. ⚙️ **Conferência**: `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py .` até PRONTO; revisor independente.
5. 🧠 **Portal e publicação**: card no inema.club (`atualiza-portal`), commit e push.
6. 🤖 **Vídeos** pelo `/explicavideo` no inemaccbot, canal lives10: um explicativo usando os recursos do projeto e um mostrando o projeto.

## Instalação técnica

Não há instalação: é uma página estática (`guia/index.html`, sem build). Pesquisa e fontes: `pesquisa.md`. Estado e próximos passos: `CONTINUAR.md`. Um `PLAYBOOK.md` (construção do zero) ficou de fora: uma obra física não tem comandos para rodar e conferir, e a regra do playbook proíbe inventá-los.
