# CONTINUAR: Fazenda subterrânea (15/12/2026 ~13:50)

## Pedido do Nei (Telegram, job #210488)
"crie um vídeo e um projeto. preparando para sobreviver no futuro seja na terra no espaço ou em Marte" (reel (link do reel omitido)). "Quero que me faça esse projeto **ensinando como fazer essa estrutura toda**, cria **um vídeo usando esses recursos** e também **um vídeo mostrando esse projeto**, publica no **Live 10 (eventos extremos)** e **publique no portal**."

## Feito
- Reel baixado e transcrito (inemavox). Conteúdo: fazenda enterrada com horta hidropônica LED, aquaponia, galinheiro, cogumelos, minhocário; na superfície só painéis solares, ventilação, poço e porta.
- Pesquisa com fontes pedida a um agente: `~/projetos/output/sobreviver-futuro/pesquisa.md` (copiar para o repo quando pronta).

## Atualização 14:25
- `pesquisa.md` pronta (30 fontes, lacunas marcadas). Guia montado em `guia/index.html`, `guia/en/`, `guia/es/` a partir de `~/projetos/output/fazenda-subterranea-guia/corpo.pt.html` (5 módulos com animação própria, 8 passos de construção, números só com fonte).
- Imagens PT geradas pelo Codex em segundo plano por `~/projetos/output/fazenda-subterranea-guia/imagens.sh` (hero, banner, banner-grade, quem-produtor/familia/estudante). Faltam: banners en/es (rodar como em `~/projetos/output/desbloqueio-do-terminal-guia/banners-idiomas.sh`, trocando título/sub/linha/tiles).
- Ainda sem: README en/es, PLAYBOOK.md, `pronto-para-revisar.py`, prints, revisor, publicação, vídeos.

## Atualização 14:30 (guia pronto, falta publicar)
- Guia PT/EN/ES, banners (arte do Codex), 3 READMEs e `videos.md` prontos e commitados. Revisor independente: 1ª rodada aprovado 7 (3 defeitos corrigidos), conferência PT/EN/ES aprovado 8,5, sem defeito aberto. `pronto-para-revisar.py`: só falham links do próprio repo (só respondem após publicar).
- PLAYBOOK.md ficou de fora de propósito: obra física não tem comando para rodar e conferir; a skill proíbe inventar. O guia não linka playbook. Decisão a confirmar com o Nei.
- Falta: OK do Nei para criar o repo público `inematds/fazenda-subterranea` e publicar (Pages via Actions); card no portal (`atualiza-portal`); 2 vídeos no lives10 pelo `/explicavideo` (comandos em `videos.md`); embed na `#video`.

## Falta (nesta ordem)
1. Ler `pesquisa.md`; separar o que tem fonte do que não tem.
2. Guia pelo padrão v2: `python3 ~/.claude/skills/projetos-landing-guia/assets/novo-guia.py fazenda-subterranea` (ver o fluxo no `CONTINUAR.md` de `~/projetos/desbloqueio-do-terminal`, que é o mesmo). Banners e fotos pelo Codex; revisor independente; `pronto-para-revisar.py`.
3. `PLAYBOOK.md` pela skill `playbook-implementacao` (o projeto tem construção a repetir).
4. Publicar o repo (confirmar visibilidade com o Nei) e o card no portal (`atualiza-portal`).
5. Vídeos pelo `/explicavideo` no inemaccbot, canal lives10: (a) explicativo usando os recursos do projeto, (b) vídeo mostrando o projeto/página. Sem CLI de terminal.

## Travas
- Nenhum número técnico sem fonte. Reel do Facebook é de terceiro: não republicar o vídeo dele; usar só como ponto de partida e citar.
- Nada de API paga. Imagens pelo Codex (assinatura). Repo público só com OK do Nei.
