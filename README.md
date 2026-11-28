# TCC — Seguro agrícola brasileiro

Este repositório reúne os notebooks executados e os códigos de apoio ao Trabalho de Conclusão de Curso sobre previsão de indenizações por apólice no seguro agrícola brasileiro, com microdados do Programa de Subvenção ao Prêmio do Seguro Rural (PSR).

## Delineamento reproduzido

- Período descritivo: 2016–2024.
- Desenvolvimento dos modelos: apólices elegíveis de 2021–2023.
- Avaliação externa: teste temporal de 2024.
- Validação interna: cinco folds aleatórios no conjunto de desenvolvimento.
- Modelos: MLG Tweedie, XGBoost e LocalGLMnet.
- Especificação principal Tweedie: potência *p* = 1,6043, selecionada por perfil de log-verossimilhança de modelo sem covariáveis.

## Notebooks

- [01 — Exploração e pré-processamento](notebooks/01_exploracao_pre_processamento_psr.ipynb): notebook executado, com saídas, usado na caracterização inicial da resposta e na preparação dos dados.

Os demais notebooks serão publicados após conferência individual de correspondência com as tabelas e figuras da versão final do TCC.

## Dados e execução

Os microdados do PSR não são distribuídos neste repositório. Para executar os notebooks, disponibilize a base de origem no ambiente autorizado e ajuste o caminho de leitura indicado no próprio notebook. Não envie microdados, identificadores de apólices, previsões individuais ou credenciais ao GitHub.

A pasta `docs/` contém materiais de apoio. O arquivo `protocolo_metodologico_inicial.md` registra decisões de uma etapa anterior e não substitui a metodologia final descrita no TCC.
