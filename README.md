# TCC — Seguro Agrícola (projeto novo)

Reinício do fluxo analítico do zero, usando o notebook de pré-processamento do professor como referência didática e adaptando os procedimentos aos microdados do PSR.

## Escopo

O projeto analisa os microdados do Programa de Subvenção ao Prêmio do Seguro Rural (PSR/SISSER). O notebook do professor usa outra base (MEPS) e serviu apenas como referência didática, não como fonte de dados nem como regra automática para o PSR.

## Plano metodológico vigente

- Desenvolvimento: registros de 2021–2023, com zeros explícitos e indenizações positivas; validação cruzada embaralhada de 5 folds e semente registrada.
- Avaliação externa: 2024, mantido fora da seleção e do ajuste dos modelos e usado uma única vez para avaliação temporal.
- Resposta: zeros explícitos permanecem como zero; indenizações positivas permanecem positivas. Hífens, pendências e valores negativos não entram na amostra de modelagem e não são recodificados como zero.
- Seleção de covariáveis: 17 preditores confirmados pela Boruta em cada um dos cinco folds. Transformações e imputações são ajustadas somente no treino de cada fold.
- Modelo principal: Tweedie com p=1,6043; há análises complementares de sensibilidade de p e de severidade Gamma sobre indenizações positivas, identificadas como análises separadas.
- Microdados, identificadores, previsões por apólice e credenciais não entram no GitHub.

## Estrutura

- [Notebook 01 — exploração e pré-processamento](notebooks/01_exploracao_pre_processamento_psr.ipynb).
- [Notebook 02 — preparo e limpeza da amostra](notebooks/02_preparo_limpeza_desenvolvimento.ipynb).
- [Notebook 03 — resultados descritivos de 2016–2024](notebooks/03_resultados_descritivos_2016_2024.ipynb).
- [Notebook 04 — validação cruzada e desempenho](notebooks/04_validacao_cruzada_desempenho.ipynb).
- [Notebook 06 — diagnóstico de previsões extremas](notebooks/06_diagnostico_extremos_previsoes.ipynb).
- [Notebook 07 — teste temporal externo de 2024](notebooks/07_teste_temporal_externo_2024.ipynb) ([abrir no Colab](https://colab.research.google.com/github/luckdogmorreu-netizen/TCC_Dalpes_Seguro_Agricola_novo/blob/main/notebooks/07_teste_temporal_externo_2024.ipynb)).
- [Notebook 10 — interpretabilidade do LocalGLMnet (Seção 4.4)](notebooks/10_interpretabilidade_localglmnet_secao_4_4.ipynb) ([abrir no Colab](https://colab.research.google.com/github/luckdogmorreu-netizen/TCC_Dalpes_Seguro_Agricola_novo/blob/main/notebooks/10_interpretabilidade_localglmnet_secao_4_4.ipynb)).
- docs/: protocolo metodológico, dicionário de variáveis e decisões.
- src/: funções reutilizáveis.
- results/tables/ e results/figures/: somente agregados e figuras sem informação identificável.

## Como começar

1. Configure o caminho local do CSV bruto na primeira seção do notebook; não copie o CSV para este repositório.
2. Confirme codificação, colunas, tipos, duplicidades e estados da resposta.
3. Registre as decisões antes de aplicar filtros ou transformar variáveis.
4. Salve apenas resultados agregados aprovados.

