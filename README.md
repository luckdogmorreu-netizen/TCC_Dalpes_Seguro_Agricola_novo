# TCC — Seguro Agrícola (projeto novo)

Reinício do fluxo analítico do zero, usando o notebook de pré-processamento do professor como referência didática e adaptando os procedimentos aos microdados do PSR.

## Escopo inicial

Este repositório começa pela análise exploratória e pela documentação das decisões de preparação. Nenhum resultado, tabela, pré-processamento ou modelo do projeto anterior foi reaproveitado. O notebook do professor usa outra base (MEPS); aqui ele serve apenas como referência de etapas, não como fonte de dados nem como regra automática para o PSR.

## Plano metodológico vigente

- Desenvolvimento: apólices de 2021–2023, embaralhadas com semente registrada e validação cruzada de 5 folds.
- Avaliação externa: 2024, isolado até a escolha e ajuste dos modelos.
- Resposta: indenização positiva. Hífens, zeros explícitos e pendências serão contabilizados e descritos na análise exploratória, mas não entrarão na amostra de modelagem, conforme decisão metodológica já acordada.
- Seleção de covariáveis: análise exploratória e justificativa substantiva; Boruta e busca de hiperparâmetros apenas dentro dos folds de desenvolvimento quando a etapa de modelagem for autorizada.
- Transformações e imputações serão ajustadas dentro do treino de cada fold e aplicadas à validação correspondente.
- Microdados, identificadores, previsões por apólice e credenciais não entram no GitHub.

## Estrutura

- notebooks/01_exploracao_pre_processamento_psr.ipynb: início da análise adaptada ao PSR.
- [Notebook 10 — interpretabilidade do LocalGLMnet (Seção 4.4)](notebooks/10_interpretabilidade_localglmnet_secao_4_4.ipynb) ([abrir no Colab](https://colab.research.google.com/github/luckdogmorreu-netizen/TCC_Dalpes_Seguro_Agricola_novo/blob/main/notebooks/10_interpretabilidade_localglmnet_secao_4_4.ipynb)).
- docs/: protocolo metodológico, dicionário de variáveis e decisões.
- src/: funções reutilizáveis.
- results/tables/ e results/figures/: somente agregados e figuras sem informação identificável.

## Como começar

1. Configure o caminho local do CSV bruto na primeira seção do notebook; não copie o CSV para este repositório.
2. Confirme codificação, colunas, tipos, duplicidades e estados da resposta.
3. Registre as decisões antes de aplicar filtros ou transformar variáveis.
4. Salve apenas resultados agregados aprovados.
