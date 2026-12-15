# Fazenda subterrânea integrada: pesquisa técnica

Data da pesquisa: 15/12/2026. Regra aplicada: nenhum número sem fonte; onde não achei, está escrito "sem fonte confiável encontrada".

Aviso de método: alguns PDFs (FAO 589 original, manual MAPA/Embrapa de poedeiras, Embrapa Doc 189) não puderam ser lidos na íntegra pelo meu leitor. Quando um número vem de um resumo de busca e não da leitura do documento, marquei **[resumo de busca]**. Quando vem de página lida diretamente, marquei **[lido]**. Confira os marcados com resumo de busca no original antes de projetar.

---

## 1. Como cada módulo funciona e como se alimentam

### 1.1 Módulos

- **Hortaliças em torres hidropônicas com LED**: plantas crescem em solução nutritiva sem solo, sob luz elétrica. NASA usa LEDs vermelhos e azuis desde os anos 1990 em câmaras de plantas (Veggie e Advanced Plant Habitat na ISS) [lido: Frontiers 2021, Wheeler et al.].
- **Aquaponia**: peixes excretam amônia; bactérias nitrificantes convertem amônia em nitrito e depois em nitrato, que as plantas absorvem. Esse passo exige oxigênio e baixa o pH [lido: NMSU CR-680]. A ração dos peixes é a principal entrada de nutrientes do sistema.
- **Galinheiro**: produz ovos e esterco. Esterco precisa de tratamento antes de entrar em qualquer circuito de plantas ou peixes (ver riscos, seção 4).
- **Cogumelos**: crescem em substrato lignocelulósico (palha, serragem) e consomem O2 e emitem CO2 [lido: Cornell Small Farms]. Substrato esgotado vira alimento para minhocas.
- **Minhocário (vermicompostagem)**: Eisenia fetida consome matéria orgânica e entrega húmus. Também foi estudada em lodo de aquicultura (worms preferiram lodo de aquicultura como alimento) [resumo de busca: Virginia Tech vtechworks, estudo de lodo de bagre].

### 1.2 Fluxos (diagrama em texto)

```
SUPERFÍCIE
 [Painéis solares] --energia--> [Banco/controle] --cabos--> TODOS os módulos
 [Poço] --água--> reservatório subterrâneo
 [Entrada + dutos de ar: insuflamento e exaustão] <--ar--> ambiente enterrado

SUBSOLO
                 ração/grãos (comprada ou produzida)
                         |
   ┌─────────────────────v──────────────────────┐
   │ PEIXES (tilápia) -- água c/ amônia --> BIOFILTRO/leito
   │      ^                                     │ (nitrificação: NH3 -> NO2 -> NO3)
   │      └---- água limpa <---- PLANTAS <------┘ nitrato + nutrientes
   └──────────────────────┬─────────────────────┘
                          │ lodo/sólidos dos peixes
                          v
   [MINHOCÁRIO] <-- restos de horta, cogumelo (substrato usado), esterco tratado
        │  húmus
        v
   adubo/ajuste de nutrientes (torres, canteiros) 
   minhocas ---> alimento para galinhas e peixes (ver nota)

   [GALINHEIRO] --ovos--> pessoas ; --esterco--> minhocário (nunca direto na água)
   [COGUMELOS] <-- palha/serragem ; --substrato gasto--> minhocário/galinheiro
   Pessoas, galinhas, peixes, cogumelos --CO2--> plantas (LED) --O2--> todos
```

Nota: "minhocas como alimento de peixes/aves" é prática comum, mas **não encontrei fonte confiável** com taxas de conversão para este projeto; trate como hipótese a testar.

Nota de equilíbrio: o sistema é regido pela razão ração/área de plantas (seção 2.2). Sem reposição de ração, sais minerais (cálcio, potássio, ferro) e água, não fecha sozinho (seção 4).

---

## 2. Parâmetros técnicos com fonte

### 2.1 Luz e espectro (hortaliças)

| Parâmetro | Valor | Fonte |
|---|---|---|
| Espectro | Vermelho e azul melhoram a fotossíntese e o crescimento; verde e far-red também têm papel; far-red adicional age como mais PAR | NASA, Wheeler et al. 2021 (Frontiers) [lido] |
| Alface iceberg, vertical hidropônico | PPFD 200 µmol m⁻² s⁻¹, LED branco, razão V:A (R:B) de 2,6; fotoperíodos 12, 16, 20 h = DLI 8,64 / 11,5 / 14,4 mol m⁻² dia⁻¹; DLI ótimo recomendado 11,5 (16 h) | Estudo indiano, PMC10322904 [lido] |
| Faixa de DLI para alface | 12 a 16 mol m⁻² dia⁻¹, varia com cultivar | mesma fonte [resumo de busca] |
| Mesmo DLI, combinações diferentes | Com DLI 10,4, o rendimento foi parecido em várias combinações PPFD x fotoperíodo (inclui 120/16, 150/16, 180/16) | Michigan State (extensão), "Delivery of DLI" [resumo de busca] |
| Eficiência de LED | Acima de 3 µmol/J já alcançada, reduz a energia elétrica necessária | NASA, Kusuma et al. 2020, citado em Frontiers 2021 [lido] |

Lacuna: **sem fonte confiável encontrada** para uma "receita" única de proporção vermelho:azul e 16 h válida para todas as hortaliças. O alvo comum na literatura é o DLI; a proporção depende da cultura. Teste por cultivar.

CO2 e plantas: elevar de ~400 ppm para 1.000-2.000 ppm aumentou crescimento da maioria das culturas; alface e rabanete caíram com 5.000 e 10.000 ppm; couve-chinesa Tokyo Bekana cresceu menos com 900 ppm + LED [lido: Frontiers 2021].

### 2.2 Aquaponia (tilápia)

| Parâmetro | Valor | Fonte |
|---|---|---|
| Razão de ração por área de plantio | 40-50 g/m²/dia (folhosas); 50-80 g/m²/dia (frutos). Ração com 32% de proteína. É guia, não regra exata | FAO Technical Paper 589 (Somerville et al. 2014), via FarmHub/FAO [lido] |
| Obs. sobre conflito | Um resumo de busca do PDF original sugeriu "20-50" para folhosas, mas o texto estava corrompido; a versão lida em FarmHub diz 40-50 | resumo de busca vs. [lido] |
| Taxa de alimentação dos peixes | 1-2% do peso vivo por dia | FAO 589 / FarmHub [lido] |
| Densidade máxima de peixes | 20 kg por 1.000 L; unidades pequenas de ~1.000 L com 10-20 kg. Mais que isso exige aeração e filtração mais complexas; queda de energia pode matar tudo em menos de 1 h em alta densidade | FAO 589 / FarmHub [lido] |
| Densidade de plantio | 20-25 plantas/m² (folhosas); 4-8 plantas/m² (frutos) | FAO 589 / FarmHub [lido] |
| Volume de biofiltro | 1 L por g de ração diária (leito de cascalho/cinza); 0,5 L por g (NFT/DWC com bioballs) | FAO 589 / FarmHub [lido] |
| Nitrato | abaixo de 5 mg/L: aumentar ração aos poucos; acima de 150 mg/L: trocar água | FAO 589 / FarmHub [lido] |
| Oxigênio dissolvido | manter 5 ppm ou mais; tilápia tolera menos mas cresce menos | NMSU CR-680 [lido] |
| Nitrito para tilápia | manter até 1 ppm | NMSU CR-680 [lido] |
| TAN (amônia total) | menos de 1 ppm | NMSU CR-680 [resumo de busca] |
| Temperatura ótima da tilápia | 27-30 °C (sobrevivência, cultivo em tanque-rede) | WorldFish [resumo de busca] |
| pH da tilápia | 6,5-8,5 | WorldFish [resumo de busca] |

Observação importante: a proporção real depende da ração, espécie e planta; a literatura FAO fala em razão de ração por m², não "X peixes por Y plantas". Em português, a Embrapa Tabuleiros Costeiros publica o Documento 189 "Produção Integrada de Peixes e Vegetais em Aquaponia" (2015); **não consegui ler o conteúdo numérico dele**, então não cito números da Embrapa. Um TCC da UFMG com tilápia e alface indicou 6% de biomassa alimentar como adequado [resumo de busca; fonte secundária, TCC].

### 2.3 Cogumelos (ostra, Pleurotus)

| Parâmetro | Valor | Fonte |
|---|---|---|
| Temperatura de frutificação | maioria das espécies na faixa dos 60 °F (~15,5-21 °C); melhor qualidade em ~62-65 °F (~17-18 °C); abaixo de 50-55 °F muitas espécies perdem produtividade; acima de 75 °F ficam finos | Cornell Small Farms [lido] |
| Temperatura para iniciar frutificação (ostra) | ~20 °C (68 °F) | UF/IFAS SS662 [resumo de busca] |
| CO2 | manter abaixo de 1.000 ppm; ostra mais sensível, abaixo de 800 ppm; CO2 alto gera hastes longas e chapéus pequenos | Cornell Small Farms [lido] |
| Troca de ar | regra geral: trocar todo o ar da sala a cada 5-10 minutos | Cornell Small Farms [lido] |
| Umidade relativa | 85-95% (corpo de frutificação) e 95-100% (primórdios) | apostila de fornecedor (FruitingBlockBooklet) [resumo de busca; fonte comercial, confirmar] |
| Incubação (ostra) | em palha 14-28 dias; em serragem 10-20 dias | Cornell Small Farms [lido] |

Cornell destaca que fruticar em porão/ambiente enterrado mantém 50-65 °F com pouco aquecimento ou resfriamento. Isso é um ponto a favor do subsolo para cogumelos.

### 2.4 Minhocário

| Parâmetro | Valor | Fonte |
|---|---|---|
| Espécie principal | Eisenia fetida (vermelha da Califórnia); outras: Perionyx excavatus, Eudrilus eugeniae, Eisenia andrei | UGA Extension [lido] |
| Temperatura | 55-77 °F (~13-25 °C) | UGA Extension [lido] |
| Umidade do leito | 70-85% (UGA); faixa mais larga 60-90% (Michigan State, Biernbaum) | UGA [lido]; MSU [resumo de busca] |
| Relação C:N | ~50:1 | UGA Extension [lido] |
| pH | ~7 | UGA Extension [lido] |
| Consumo | pode comer o próprio peso em matéria orgânica por dia, reproduz a cada 7-10 dias em condição ótima | UGA Extension [lido]; Idaho fala em cerca de metade do peso/dia [resumo de busca] |
| Tamanho da caixa | 1 pé² (~0,09 m²) de superfície por libra (~0,45 kg) de resíduo semanal | UGA Extension [lido] |
| Não colocar | carne, laticínios, óleos, cítricos, alho, cebola, esterco (orientação Idaho) | Univ. Idaho [resumo de busca] |

### 2.5 Aves (galinheiro)

| Parâmetro | Valor | Fonte |
|---|---|---|
| Piso com cama | cerca de 6-8 aves/m²; 5-6 aves/m² em nível único com cama + ripado | Embrapa/ESALQ, instalações para poedeiras [resumo de busca; tabela truncada, confirmar] |
| Livre de gaiola (caipira/colonial) | 7 aves/m² no aviário e 2 aves/m² na área externa | Manual de Boas Práticas, Embrapa Suínos e Aves/MAPA 2020 [resumo de busca; não consegui ler o PDF] |
| Piso, estudo | acima de 5 aves/m² traz efeitos negativos no desempenho; a 10 aves/m² a umidade da cama e a amônia/CO2 subiram | Kang et al. 2016 [resumo de busca] |
| Pé-direito | no mínimo 3 m para ventilação e dispersão de amônia | Embrapa/ESALQ [resumo de busca] |
| Amônia | não há limite legal no Brasil para exposição das aves; exportadores usam máx. 20 ppm (dado ligado a frango de corte) | Embrapa [resumo de busca] |

Atenção: a densidade acima é para galinheiros acima do solo. **Sem fonte confiável encontrada** para densidade, iluminação e ventilação de galinhas em ambiente totalmente enterrado e sem luz natural. Aves precisam de regime de luz e ventilação que, no subsolo, viram carga elétrica e de ar real.

### 2.6 Ventilação, CO2, umidade e radônio no subsolo

| Parâmetro | Valor | Fonte |
|---|---|---|
| CO2 - limite ocupacional | NIOSH REL 5.000 ppm (média 10 h); limite de curta duração 30.000 ppm; OSHA PEL 5.000 ppm (8 h); IDLH (perigo imediato) 40.000 ppm | NIOSH/CDC [resumo de busca; página IDLH indexada] |
| CO2 - plantas | ver 2.1 | Frontiers 2021 [lido] |
| CO2 - cogumelo | abaixo de 800-1.000 ppm | Cornell [lido] |
| Umidade em estruturas enterradas | umidade frequentemente acima de 80%; desumidificação mecânica normalmente necessária; temperatura interna estável | revisão IIETA (abrigos subterrâneos) [resumo de busca] |
| Condensação | umidade pode subir no verão e condensar nas paredes internas; exige projeto cuidadoso | US DOE, casas semienterradas [resumo de busca] |
| Radônio - EPA | corrigir se 4 pCi/L (150 Bq/m³) ou mais; considerar corrigir entre 2 e 4 pCi/L (75-150 Bq/m³); não existe nível seguro conhecido; média de casas nos EUA 1,3 pCi/L (50 Bq/m³) | EPA [lido] |
| Radônio - OMS | nível de referência 100 Bq/m³ (2,7 pCi/L) se possível; até 300 Bq/m³ onde não for viável | OMS 2009, via EPA [resumo de busca] |
| Radônio - Brasil | **sem fonte confiável encontrada** de um nível de referência específico da CNEN para ambientes internos. O IRD/CNEN publicou a tradução do manual da OMS sobre radônio em ambientes internos | gov.br/ird [resumo de busca] |
| Taxa de renovação de ar em ambiente enterrado, em trocas/hora | **sem fonte confiável encontrada** para este tipo de projeto | - |

Radônio: o gás vem do solo e se acumula em espaços fechados abaixo do nível do terreno. Medir antes de ocupar e continuamente é o procedimento padrão. O sensor de CO2 é de baixo custo e obrigatório pelo risco acima.

### 2.7 Energia por módulo

| Módulo | Valor | Fonte |
|---|---|---|
| Hortaliça em fazenda vertical com LED (alface) | cerca de 8-12 kWh por kg (0,08-0,13 kg/kWh); estimativas mais amplas 3,2-20 kWh/kg | Revisão Bolonha/Wageningen (Pennisi et al. 2025) e arXiv 2507.18419 [resumo de busca; conversão para kWh/kg é cálculo meu a partir de kg/kWh] |
| Aquaponia pequena (EUA, Baltimore) | 56 kWh por kg de hortaliça (sistema raft, 2 anos) | Johns Hopkins CLF [resumo de busca] |
| Aquaponia pequena (UK, Southampton) | 84,5 kWh por kg de hortaliça (DWC) e 96,2 kWh por kg de tilápia | Univ. Southampton [resumo de busca] |
| Piloto indoor belga | ~63.000 kWh/ano em bombeamento + LED e ~15.000 kWh/ano em aquecimento, para 700 kg de peixe e 4.000 kg de plantas | CIRP LCA [resumo de busca] |
| Galinheiro, cogumelos, minhocário, ventilação, desumidificação | **sem fonte confiável encontrada** em kWh | - |

Esses valores variam muito conforme clima, aquecimento e iluminação; usar como ordem de grandeza, nunca para dimensionar painel sem projeto elétrico.

---

## 3. Ordem de construção (do terreno ao primeiro prato)

Esta ordem é uma sequência lógica derivada das dependências entre módulos e dos riscos achados na pesquisa. **Não encontrei uma fonte única que descreva o passo a passo de uma fazenda subterrânea integrada**; é síntese minha, não citação.

1. **Estudo do terreno**: nível do lençol freático, tipo de solo, drenagem, medição de radônio no solo/local (seção 2.6), consulta à prefeitura e órgão ambiental (seção 4).
2. **Poço e água**: perfurar/licenciar, testar potabilidade e dureza. O poço é a base de todo o resto.
3. **Estrutura enterrada**: escavação, contenção, impermeabilização, drenagem. Umidade e condensação são risco principal (seção 2.6).
4. **Ventilação e ar**: dutos de insuflamento e exaustão, medidores de CO2 e de radônio, desumidificação. Antes de entrar gente ou animais.
5. **Energia**: painéis na superfície, cabeamento, bateria/gerador reserva. Aquaponia e LED dependem de eletricidade contínua; queda de energia em alta densidade de peixes pode matar os peixes em menos de uma hora (FAO 589).
6. **Minhocário e cogumelos primeiro**: baixo custo, baixa energia, aprendem-se rápido. Cogumelo de ostra em palha incuba em 14-28 dias (Cornell).
7. **Hortaliças hidropônicas com LED**: aprender o ciclo de nutrientes antes de ligar peixes.
8. **Aquaponia**: montar, ciclar o biofiltro (nitrificação) antes de pôr muitos peixes; começar com poucos peixes e aumentar a ração aos poucos (FAO 589).
9. **Galinheiro**: por último, pois exige ventilação mais robusta e carga de amônia/CO2.
10. **Primeiro prato**: prazos reais variam; só tenho fonte para cogumelo (incubação de 10-28 dias, Cornell). Para alface, peixe e ovos **sem fonte confiável encontrada** neste levantamento para tempos de ciclo.

### Custo (só com fonte)

- Unidade pequena de aquaponia montada pela Ohio State University Extension: cerca de US$ 3.000 em 2018, e cerca de US$ 4.800 em 2022 para o mesmo projeto, sem impostos, frete e mão de obra, e **sem iluminação artificial** [resumo de busca; Ohioline ANR-0105]. Para ambiente sem luz solar, o custo sobe.
- Fazenda aquapônica comercial representativa: investimento total de US$ 217.078 (estudo ligado à Univ. do Havaí) [resumo de busca].
- Custo da escavação, estrutura enterrada, painéis solares, poço, galinheiro e ventilação: **sem fonte confiável encontrada**.

---

## 4. Limites e riscos honestos

**O que não funciona sozinho**
- O sistema não é fechado. Aquaponia depende de ração (entrada externa), e a razão ração/área de plantas é o que mantém o equilíbrio [FAO 589]. Faltam, tipicamente, cálcio, potássio e ferro, que precisam de suplementação [FAO 589, FarmHub].
- Os melhores sistemas fechados do mundo ainda são de pesquisa: o Lunar Palace 1 (Beihang, China) alcançou 98,2% de fechamento de material em 370 dias, mas é uma instalação de 160 m² com equipe de engenharia [preprint bioRxiv 2021, resumo de busca]. A NASA estima 40-50 m² de cultivo por pessoa só para calorias, ou 35-40 m² com insetos [Frontiers 2021, lido]. Uma "horta de torre" não alimenta uma família por conta própria.
- Dependência total de eletricidade: LED, bombas, aeração, ventilação, desumidificação. Falha de energia derruba peixes e ar.

**O que exige conhecimento**
- Ciclagem do biofiltro, medição de amônia, nitrito, nitrato, pH, OD (NMSU, FAO).
- Tilápia e plantas têm preferências de temperatura/pH diferentes; a operação é um compromisso (FAO 589; **valores exatos desse compromisso não os li diretamente**).
- Controle de CO2, umidade e radônio no subsolo (seção 2.6). CO2 acima de 40.000 ppm é perigo imediato à vida (NIOSH).
- Ventilação adequada para galinhas e cogumelos ao mesmo tempo é conflito real: aves emitem amônia/CO2; cogumelos exigem CO2 abaixo de 800-1.000 ppm.

**Sanitário**
- Uso de esterco de galinha em sistema de plantas/peixes: **não encontrei fonte** sobre segurança alimentar (Salmonella, etc.) no uso de vermicomposto de esterco aviário em aquaponia. Não recomendo ligar o galinheiro diretamente à água dos peixes sem orientação técnica.
- Umidade acima de 80% em estruturas enterradas favorece mofo (IIETA); isso é risco para pessoas e cogumelos de outras espécies.

**Licença e legislação (Brasil)**
- Aquicultura: a Resolução CONAMA 413/2009 trata do licenciamento ambiental da aquicultura (nove classes). Foi alterada pela 459/2013. Notícias indicam revisão mais recente voltada a pequenos produtores com ritos simplificados, mas **não consegui confirmar o texto final nem a vigência**. Estados têm normas próprias (ex.: SP, Decreto 62.243/2016) [resumo de busca]. Verifique no órgão ambiental estadual.
- Outorga de uso da água do poço, registro de aquicultor, vigilância sanitária para venda de ovos e cogumelos, e norma de construção/segurança para espaço confinado enterrado: **sem fonte confiável encontrada** neste levantamento. Precisam ser consultados localmente.
- Radônio: sem nível de referência brasileiro específico encontrado (ver 2.6).

---

## 5. Ligação com agricultura em ambiente controlado para espaço e Marte

- **NASA**: pesquisa em BLSS (suporte à vida bioregenerativo) há 60 anos; estimativas de 40-50 m² de cultivo por pessoa para calorias, ~35-40 m² com insetos para degradar biomassa e dar proteína. Missões iniciais teriam <5 m², então plantas entram como alimento fresco suplementar [Frontiers 2021, lido].
- **Veggie e Advanced Plant Habitat (ISS)**: APH é descrita pela NASA como a maior instalação automatizada de pesquisa de plantas na ISS; usa LED, substrato de argila porosa e fertilizante de liberação controlada para água, nutrientes e oxigênio nas raízes; foi usada com rabanetes (Plant Habitat-02) e pimenta Hatch (Plant Habitat-04) [lido: NASA Science].
- **Ohalo III**: câmara tamanho rack, atmosfera fechada para reciclar a umidade transpirada, prevista para a ISS já em 2024 [Frontiers 2021, lido]. Não verifiquei se foi lançada.
- **Luz**: LEDs com mais de 3 µmol/J podem reduzir a necessidade de energia elétrica de um BLSS [Frontiers 2021, lido].
- **CO2**: na ISS, ~3.000 ppm; a maioria das culturas testadas cresce bem nesse nível, com exceções [Frontiers 2021, lido].
- **ESA MELiSSA**: loop fechado em compartimentos: degradação de resíduos orgânicos, remoção de carbono, nitrificação (amônia em nitrato), compartimento fototrófico (cianobactéria Arthrospira e plantas superiores) que remove CO2, gera biomassa comestível, recupera água e regenera oxigênio. Há planta piloto em Barcelona [ESA, resumo de busca]. A semelhança com o desenho desta fazenda (resíduo, nitrificação, plantas) é conceitual, não equivalência.
- **Lunar Palace 1**: ver seção 4.
- **Marte**: perclorato no regolito (até ~2% em peso em alguns locais) é o obstáculo para cultivo em solo; túneis de lava e estufas pressurizadas são propostos; hidroponia é o caminho de curto prazo. As fontes são notícias e universidades (ASU), não documentos NASA [resumo de busca]. **Sem fonte confiável encontrada** para dados de luz e radiação para plantas em Marte neste levantamento.
- **Diferença-chave**: na Terra, a fazenda subterrânea pode contar com poço, rede elétrica ou solar e reposição de insumos. No espaço/Marte, massa, energia e tempo de tripulação são o limite [Frontiers 2021, lido].

---

## 6. Fontes (acesso em 15/12/2026)

Lidas diretamente (indexadas):
1. Wheeler et al., "Supplemental Food Production With Plants: A Review of NASA Research", Front. Astron. Space Sci., 10/11/2021. https://www.frontiersin.org/articles/10.3389/fspas.2021.734343/full
2. FAO, Small-scale aquaponic food production (Technical Paper 589), via FarmHub, cap. 8 "Component calculations and ratios". https://learn.farmhub.ag/resources/small-scale-aquaponic-food-production/8-management-and-troubleshooting/component-calculations-and-ratios/
3. NMSU, "Important Water Quality Parameters in Aquaponics Systems" (CR-680). https://pubs.nmsu.edu/_circulars/CR680/
4. Cornell Small Farms, "Seven Stages of Cultivation" (cogumelos). https://smallfarms.cornell.edu/guide/seven-stages-of-cultivation-4-7/
5. UGA Extension, "Vermicomposting Basics for Gardens, Landscapes, and Farms". https://fieldreport.caes.uga.edu/publications/B1596-01/vermicomposting-basics-for-gardens-landscapes-farms/
6. EPA, "What is EPA's Action Level for Radon". https://epa.gov/radon/what-epas-action-level-radon-and-what-does-it-mean
7. NASA Science, Advanced Plant Habitat. https://science.nasa.gov/mission/advanced-plant-habitat
8. Estudo DLI alface iceberg, PMC10322904. https://pmc.ncbi.nlm.nih.gov/articles/PMC10322904
9. NIOSH, Carbon dioxide IDLH. https://www.cdc.gov/niosh/idlh/124389.html

Citadas só por resumo de busca (confirmar no original):
10. FAO TP 589 PDF. https://openknowledge.fao.org/server/api/core/bitstreams/2ca21047-390f-42cd-bd1d-0c2ebc9c1df2/content
11. Embrapa Doc 189, Aquaponia (não li o conteúdo). https://www.infoteca.cnptia.embrapa.br/infoteca/bitstream/doc/1025991/1/Doc189.pdf
12. UF/IFAS SS662, cogumelo-ostra. https://edis.ifas.ufl.edu/publication/SS662
13. WorldFish, tilápia. https://digitalarchive.worldfishcenter.org/bitstream/handle/20.500.12348/5471/97996e83be62f70ef25ae7af4e00f572.pdf
14. Michigan State, Delivery of DLI. https://www.canr.msu.edu/floriculture/uploads/files/Delivery of DLI.pdf
15. Univ. Idaho, Vermicomposting at Home. https://uidaho.edu/extension/publications/bul/bul982
16. Manual de Boas Práticas poedeiras livres de gaiola (Embrapa/MAPA 2020). https://www.gov.br/agricultura/pt-br/assuntos/producao-animal/arquivos-publicacoes-bem-estar-animal/manualpoedeiras_defeso.pdf
17. Embrapa/ESALQ, instalações para poedeiras. https://www.infoteca.cnptia.embrapa.br/infoteca/bitstream/doc/1133408/1/final9667.pdf
18. Review energia fazendas verticais (Bologna/Wageningen). https://cris.unibo.it/retrieve/920146e0-8500-4c53-a465-98bb62c27d86/Pennisi%20et%20al%202025.pdf
19. Univ. Southampton, aquaponia PAFF Box. https://eprints.soton.ac.uk/437010
20. Johns Hopkins CLF, energia e água em aquaponia raft. https://clf.jhsph.edu/publications/energy-and-water-use-small-scale-raft-aquaponics-system-baltimore-maryland-united
21. Ohio State Extension, custo aquaponia. https://ohioline.osu.edu/factsheet/anr-0105
22. Oklahoma State, Economics of Aquaponics. https://extension.okstate.edu/fact-sheets/economics-of-aquaponics
23. CONAMA 413/2009. https://assiste.icmbio.gov.br/cepsul/images/stories/legislacao/Resolucao/2009/RES_CONAMA_N413_2009.pdf
24. IRD/CNEN, manual OMS sobre radônio. https://www.gov.br/ird/pt-br/central-de-conteudo/publicacoes/ManualdaOMSsobreradonioemambientesinternos.pdf
25. ESA, MELiSSA. https://www.esa.int/Enabling_Support/Space_Engineering_Technology/Melissa/Closed_Loop_Compartments
26. Lunar Palace 365, preprint bioRxiv. https://www.biorxiv.org/content/10.1101/2021.01.12.426282.full.pdf
27. IIETA, ventilação em abrigos subterrâneos. https://iieta.org/node/22720
28. US DOE, casas semienterradas. https://www.energy.gov/energysaver/efficient-earth-sheltered-homes
29. ASU, alimento em Marte. https://engineering.asu.edu/news/what-will-it-take-to-grow-food-on-mars/
30. Virginia Tech, lodo de peixe e vermicompostagem. https://vtechworks.lib.vt.edu/handle/10919/35402

## Lacunas principais
Taxa de renovação de ar no subsolo; densidade/iluminação de aves sem luz natural; energia de galinheiro, cogumelo e ventilação; custo de escavação e solar; segurança sanitária do esterco; nível brasileiro de radônio; legislação de poço, vigilância sanitária e espaço confinado; dados de plantas em Marte (luz/radiação); tempos de ciclo de alface, tilápia e ovos.
