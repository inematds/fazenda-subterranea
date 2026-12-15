# CONTINUAR: Fazenda subterrânea (15/12/2026 ~13:50)

## Pedido do Nei (Telegram, job #210488)
"crie um vídeo e um projeto. preparando para sobreviver no futuro seja na terra no espaço ou em Marte". "Quero que me faça esse projeto **ensinando como fazer essa estrutura toda**, cria **um vídeo usando esses recursos** e também **um vídeo mostrando esse projeto**, publica no **Live 10 (eventos extremos)** e **publique no portal**."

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

## Publicado (15/12/2026 ~18:15, com OK do Nei para repo público)
- Repo público: https://github.com/inematds/fazenda-subterranea (branch `main`, autor inematds).
- Pages por GitHub Actions (`.github/workflows/pages.yml`, serve a raiz da main; run verde): https://inematds.github.io/fazenda-subterranea/guia/ · `/guia/en/` · `/guia/es/` = HTTP 200.
- `pronto-para-revisar.py` = PRONTO (os links do próprio repo agora respondem). Rolagem horizontal em 360 e 390 px (Playwright, PT/EN/ES, publicado): nenhuma.
- **Material do reel de terceiro fora do repo:** `fonte/` (transcrição e quadros do reel) está no `.gitignore` e foi tirada do histórico antes do 1º push (git filter-repo; o link do reel também saiu do histórico). Continua no disco em `fonte/`. Histórico original guardado localmente: branch `backup-historia-original-com-fonte` (nunca dar push) e `~/projetos/output/fazenda-subterranea-backup/historia-original-20261215.bundle`.

## Falta
1. Card no portal (`atualiza-portal`): outra etapa vai fazer. Título sugerido: "fazenda-subterranea — fazenda enterrada que produz comida sem sol: módulos, ordem de construção e fontes".
2. Vídeos pelo `/explicavideo` no inemaccbot, canal lives10: (a) explicativo usando os recursos do projeto, (b) vídeo mostrando o projeto/página (comandos em `videos.md`). Depois, embed na `#video` (3 idiomas) e linha "🎬 Vídeo:" no README.
3. Confirmar com o Nei: PLAYBOOK.md fica de fora (obra física, sem comando para conferir)? E a menção "ponto de partida foi um reel de terceiro no Facebook" (README e FAQ do guia, sem link nem autor) fica, ou sai pela regra "projeto sem fonte"?

## Travas
- Nenhum número técnico sem fonte. Reel do Facebook é de terceiro: não republicar o vídeo dele (nem transcrição/quadros no repo).
- Nada de API paga. Imagens pelo Codex (assinatura).
