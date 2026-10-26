# Protocolo inicial — projeto reiniciado

## Delineamento
Desenvolvimento com apólices de 2021–2023. Embaralhamento aleatório com semente registrada e validação cruzada de cinco folds. O ano de 2024 permanece isolado para avaliação externa depois da seleção e ajuste.

## Uso deste documento
Este protocolo registra as decisões já acordadas e separa decisões ainda dependentes de auditoria da base ou confirmação do orientador. Nenhuma decisão exploratória deve ser aplicada silenciosamente.

## Regras metodológicas vigentes
- Interpretar os estados originais de indenização, distinguindo hífen, zero explícito, valor positivo e pendência.
- A amostra de modelagem conterá somente indenizações positivas. Hífens, zeros explícitos e pendências serão contabilizados e relatados no fluxo da amostra, sem entrar no ajuste dos modelos.
- Identificar duplicidades, ausências, unidades, categorias e disponibilidade temporal dos preditores.
- Documentar inclusões e exclusões com justificativa ligada à pergunta do TCC.
- Preservar modalidade do produto segundo a classificação analítica aprovada; documentar qualquer recodificação e manter o rótulo original.
- Manter 2024 fora de toda seleção, transformação, imputação, perfil de parâmetro e busca de hiperparâmetros.
- Ajustar imputação, codificação, seleção e padronização somente dentro do treino de cada fold.
