# TCC — Seguro agrícola brasileiro

Este repositório reúne os notebooks de análise e os códigos de apoio ao Trabalho de Conclusão de Curso sobre previsão de indenizações por apólice no seguro agrícola brasileiro, com dados do Programa de Subvenção ao Prêmio do Seguro Rural (PSR).

## Protocolo reproduzido

- Período da análise descritiva: 2016–2024.
- Desenvolvimento dos modelos: apólices elegíveis de 2021–2023.
- Avaliação externa: teste temporal de 2024.
- Validação interna: cinco folds aleatórios no conjunto de desenvolvimento.
- Modelos: MLG Tweedie, XGBoost e LocalGLMnet.
- Especificação Tweedie principal: potência *p* = 1,6043, selecionada por perfil de log-verossimilhança de um modelo sem covariáveis.
- Os resultados de 2021–2023 por ano são diagnósticos OOF de folds aleatórios; não constituem validação temporal por ano.

## Notebooks da versão final

Os notebooks abaixo correspondem às análises usadas na versão final do TCC. Os links do Colab pressupõem que o repositório esteja público.

1. [Exploração e pré-processamento](https://github.com/luckdogmorreu-netizen/TCC_Dalpes_Seguro_Agricola_novo/blob/main/notebooks/%2001_exploracao_pre_processamento_psr_revisado.ipynb) · [Abrir no Colab](https://colab.research.google.com/github/luckdogmorreu-netizen/TCC_Dalpes_Seguro_Agricola_novo/blob/main/notebooks/%2001_exploracao_pre_processamento_psr_revisado.ipynb)
2. [Preparo, limpeza e desenvolvimento](https://github.com/luckdogmorreu-netizen/TCC_Dalpes_Seguro_Agricola_novo/blob/main/notebooks/02_preparo_limpeza_desenvolvimento_revisado.ipynb) · [Abrir no Colab](https://colab.research.google.com/github/luckdogmorreu-netizen/TCC_Dalpes_Seguro_Agricola_novo/blob/main/notebooks/02_preparo_limpeza_desenvolvimento_revisado.ipynb)
3. [Resultados descritivos de 2016–2024](https://github.com/luckdogmorreu-netizen/TCC_Dalpes_Seguro_Agricola_novo/blob/main/notebooks/03_resultados_descritivos_2016_2024_revisado.ipynb) · [Abrir no Colab](https://colab.research.google.com/github/luckdogmorreu-netizen/TCC_Dalpes_Seguro_Agricola_novo/blob/main/notebooks/03_resultados_descritivos_2016_2024_revisado.ipynb)
4. [Validação cruzada estável v2](https://github.com/luckdogmorreu-netizen/TCC_Dalpes_Seguro_Agricola_novo/blob/main/notebooks/04_validacao_cruzada_estavel_v2.ipynb) · [Abrir no Colab](https://colab.research.google.com/github/luckdogmorreu-netizen/TCC_Dalpes_Seguro_Agricola_novo/blob/main/notebooks/04_validacao_cruzada_estavel_v2.ipynb)
5. [Teste temporal externo de 2024](https://github.com/luckdogmorreu-netizen/TCC_Dalpes_Seguro_Agricola_novo/blob/main/notebooks/07_teste_temporal_externo_2024_v2_estavel.ipynb) · [Abrir no Colab](https://colab.research.google.com/github/luckdogmorreu-netizen/TCC_Dalpes_Seguro_Agricola_novo/blob/main/notebooks/07_teste_temporal_externo_2024_v2_estavel.ipynb)
6. [Teste de Wald do MLG](https://github.com/luckdogmorreu-netizen/TCC_Dalpes_Seguro_Agricola_novo/blob/main/notebooks/08_wald_mlg_estavel_v2_local.ipynb) · execução local em VS Code/Anaconda.
7. [Erros segmentados, 2021–2024](https://github.com/luckdogmorreu-netizen/TCC_Dalpes_Seguro_Agricola_novo/blob/main/notebooks/09_erros_segmentados_2021_2024_estavel_v2.ipynb) · [Abrir no Colab](https://colab.research.google.com/github/luckdogmorreu-netizen/TCC_Dalpes_Seguro_Agricola_novo/blob/main/notebooks/09_erros_segmentados_2021_2024_estavel_v2.ipynb)
8. [Interpretabilidade do LocalGLMnet](https://github.com/luckdogmorreu-netizen/TCC_Dalpes_Seguro_Agricola_novo/blob/main/notebooks/10_interpretabilidade_localglmnet_estavel_v2.ipynb) · [Abrir no Colab](https://colab.research.google.com/github/luckdogmorreu-netizen/TCC_Dalpes_Seguro_Agricola_novo/blob/main/notebooks/10_interpretabilidade_localglmnet_estavel_v2.ipynb)
9. [Implicações atuariais](https://github.com/luckdogmorreu-netizen/TCC_Dalpes_Seguro_Agricola_novo/blob/main/notebooks/11_implicacoes_atuariais_estavel_v2_escala_comum.ipynb) · [Abrir no Colab](https://colab.research.google.com/github/luckdogmorreu-netizen/TCC_Dalpes_Seguro_Agricola_novo/blob/main/notebooks/11_implicacoes_atuariais_estavel_v2_escala_comum.ipynb)

Os arquivos exploratórios 05 e 06 não integram esta sequência final: as cópias disponíveis não têm saídas salvas e dependem de configurações anteriores à especificação estável v2. A análise de sensibilidade de *p* apresentada no TCC está no Notebook 11; a avaliação externa e os diagnósticos segmentados estão nos Notebooks 07 e 09.

## Dados e execução

Os microdados do PSR não são distribuídos neste repositório. Para executar os notebooks, disponibilize a base de origem no ambiente autorizado e ajuste o caminho de leitura indicado no próprio notebook. Não envie microdados, identificadores de apólices, previsões individuais ou credenciais ao GitHub.

A pasta `docs/` contém materiais de apoio. O arquivo `protocolo_metodologico_inicial.md` registra decisões de uma etapa anterior e não substitui a metodologia final descrita no TCC.
