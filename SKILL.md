---
name: triagem-licitacoes-rj
description: Use ao fiscalizar licitações e contratos públicos no Rio de Janeiro, investigar sinais de fracionamento, interposição, conluio ou sobrepreço, preparar um dossiê de triagem ou validar a qualidade da fila de um observatório de contratações.
---

# Triagem de licitações do Rio de Janeiro

A unidade de trabalho é uma pergunta verificável sobre uma contratação ou um grupo definido de contratações. Uma boa entrega permite a outro analista repetir o cálculo, examinar uma explicação legítima e decidir que documento pedir.

## Escolha a tarefa

- Para analisar compras, reconstruir processos ou cruzar fornecedores, use [regras de triagem e fontes](references/triagem.md).
- Para avaliar um motor, um conjunto de rótulos ou uma alegação de precisão, aplique o [protocolo de validação](references/validacao.md).
- Antes de confirmar qualquer sinal, passe pelas [checagens aprendidas com falsos positivos](references/falsos-positivos-aprendidos.md). Cada falso positivo novo vira item dessa lista no mesmo dia.
- Para entregar uma fila, instruir um pedido de informação ou preparar uma minuta solicitada, use a [ficha de revisão](references/ficha.md).

## Conduza a análise

1. Delimite ente, unidade gestora, exercício, hipótese legal, natureza do objeto e data de corte. Identifique quais decisões e dados estavam disponíveis nessa data. Investigações posteriores podem fornecer o desfecho para avaliação.
2. Rastreie cada registro até a compra e a versão publicada. Retenha o documento original, identificador, URL ou arquivo, data e versão da extração. Informe quantos registros entram em cada teste e o motivo das exclusões. Reserve a classificação **não avaliável** para a regra cujos dados essenciais faltarem.
3. Calcule por unidade de análise. Na dispensa por valor, confirme o inciso, a norma vigente e a comparabilidade no mesmo ramo. Um fornecedor comum pode vender objetos distintos. Fornecedores diferentes podem atender a mesma demanda.
4. Descreva cada sinal com os registros, o cálculo, a explicação legítima mais plausível e a evidência que a resolveria. Faça a atribuição à empresa ou ao ente somente quando os dados sustentarem o vínculo e a data. Preserve a identidade de pessoas físicas quando ela for dispensável.
5. Ordene os grupos pela consistência documental, pela relevância do achado e pelas contraprovas pendentes. Informe como os empates foram tratados. A publicação de nomes e o encaminhamento de uma peça exigem revisão humana e autorização específica para o envio.

## Se o usuário trouxer o estudo ou seu protótipo

No pacote original, o método está em `01-pesquisa`, o protocolo e os casos em `02-dataset`, o executável em `03-motor/engine/run_all.py` e os instrumentos de campo em `04-kit-fiscalizacao`. O comando regrava saídas em `03-motor/data`. Em revisão somente leitura, execute-o em cópia. Compare as regras disparadas com o protocolo escrito, além das expectativas inscritas no código. Valide o score para o mesmo grupo que o analista irá revisar. O roteiro desta skill também funciona com dados fornecidos à parte.
