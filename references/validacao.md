# Validar uma fila de alertas

## Defina qual pergunta está em teste

Um cenário construído com os elementos necessários a uma regra testa sua execução. Para medir se a fila melhora a seleção de casos, fixe a definição de positivo e faça os casos disputarem posição com as demais contratações elegíveis. Defina o alvo por mecanismo. Uma decisão sobre outro fato no mesmo processo não confirma o sinal específico.

## Execute em três níveis

1. **Lógica.** Congele entradas, versão da regra, esperado e proibido por cenário. Reporte a fração de cenários conformes e quais regras faltaram ou sobraram. Confronte o gabarito do código com o protocolo publicado. Defina o que faz o comando falhar. Registre se um cenário negativo gera sinal fraco ou ultrapassa o limiar de encaminhamento.
2. **Integridade e cobertura.** Refaça a execução pelo ponto de entrada normal. Conte registros brutos, versões únicas, cobertura territorial, fundamento recuperado e cobertura dos campos por família. Exercite duplicatas, ano sem limite, incisos distintos, arredondamento, homônimos e descrições alternativas. Contratos independentes processados no mesmo lote devem conservar suas prioridades individuais. Registre as regras que não podem rodar com as fontes disponíveis.
3. **Desempenho histórico.** Defina a unidade ranqueada, o universo elegível, os municípios, a janela e a data de corte. Monte um conjunto de grupos reais com casos auditados e comparadores. Separe calibração, validação e teste por tempo. Evite repetir o mesmo processo ou grupo econômico entre partições. Não use decisões posteriores ou QSA futuro como atributos. Congele versão, pesos, limiares e desempate antes de abrir o gabarito do teste.

## Avaliação independente

Defina o desfecho operacional, por exemplo “inconsistência documental confirmada no mecanismo indicado”. Registre fonte primária, data, trecho e status processual. Separe alegação, investigação, decisão administrativa, condenação e eventual trânsito. Relate divergências entre revisores e resolva com critério expresso. Uma amostra duplamente anotada permite medir concordância. Dados insuficientes e ausência de notícia pública permanecem indeterminados. Para estimar desempenho em campo, revise também amostra fora dos primeiros colocados e informe o modo de seleção.

| Medida | Cálculo e condições |
|---|---|
| Precisão@K | Positivos confirmados nos K primeiros grupos distintos / K. Fixe K antes de ordenar. Com menos de K elegíveis, informe o K efetivo. Com casos sem desfecho, informe cobertura e, se útil, os limites mínimo e máximo compatíveis com os pendentes. |
| Recuperação no topo | Positivos conhecidos no corte de posição / total de positivos conhecidos elegíveis. Predefina o arredondamento de um corte percentual. Explicite o limite do gabarito. |
| Falsos positivos | Negativos verificados que atingem o limiar / negativos verificados e avaliáveis. Informe separadamente quantos receberam qualquer sinal. A fração de alertas equivocados entre os primeiros tem outro denominador. |
| Cobertura | Unidades avaliáveis / unidades elegíveis, por família, com contagem e motivos de exclusão. |
| Utilidade | Compare com uma fila simples, por exemplo ordenação por materialidade, na mesma população e com o mesmo orçamento de revisão. Informe contagens, incerteza e concentração por ente ou setor. |

O estudo propõe, como metas de pilotagem, precisão@20 ≥ 0,50, recuperação ≥ 0,70 no décimo superior e até 0,20 de falsos positivos entre negativos difíceis. Também propõe quatro de cinco âncoras no décimo superior e três nos primeiros 5%. Trate-os como critérios propostos, sujeitos à capacidade de revisão e à definição de positivo. Para o campo, use os resultados do conjunto reservado. Mantenha as observações sintéticas identificadas em relatório próprio.

## Exemplo de interpretação

Se cinco cenários contêm as características que o motor procura e todos acionam as regras esperadas, reporte “5/5 cenários conformes com o gabarito executável”. Sem uma fila de candidatos independentes, precisão operacional e recuperação histórica ficam em aberto. A repetição de sinais correlacionados e o tamanho do arquivo tampouco justificam elevar a pontuação de uma contratação.
