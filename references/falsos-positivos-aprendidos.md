# Checagens aprendidas com falsos positivos

Cada item nasceu de um sinal que disparou errado. Antes de dar um sinal como
confirmado, passe pelas checagens do tema dele. A origem aponta a linha do
registro `docs/falsos-positivos.md` do Portal DOERJ / Lupa Legal, quando houver.

## Identidade da empresa (CNPJ)

- [ ] O CNPJ é o da **contratada**, não o do órgão contratante que aparece primeiro nas partes. (FP 1)
- [ ] Casamento por razão social exige palavra distintiva; nome genérico casa com qualquer empresa. (FP 2)
- [ ] O CNPJ publicado no Diário pode estar errado: confira contra SIGA e Receita antes de usar. Dia sem SIGA não confirma nada. (FP 3, 20)
- [ ] Divergência de nome entre SIGA e Receita pode ser mudança de razão social; confira o histórico de nomes. (FP 4)
- [ ] Vínculo antigo não vale se a fonte nova deixou o nome ambíguo. (FP 21)
- [ ] Raiz de CNPJ igual a outra entidade com nome parecido (homônimo) não é a mesma empresa: confira a raiz de 8 dígitos e o endereço. (caso IDEAS, 08/12/2026)
- [ ] Empresa aberta na Receita **depois** da 1ª publicação do nome num instrumento do Diário não pode ser a contratada daquele ato: o vínculo por nome está errado (a Iabas de 2019 ligada a uma empresa de 2021). Exceção: consórcio nasce para o contrato. Conte só publicações de instrumento, não de sanção ou menção. (FP 33)
- [ ] Sigla na frente num nome e no fim no outro ("IABAS - INSTITUTO DE ATENÇÃO BÁSICA..." e "Instituto de Atenção Básica à Saúde - IABAS") é a mesma entidade: confira se a sigla bate com as iniciais do outro nome, mesmo que o Diário tenha cortado uma palavra. Uma palavra comum dentro do outro nome ("medicamentos", "tecnologia") não basta. (caso Iabas, 08/12/2026)

## Sanções

- [ ] Leia a **abrangência** e a fundamentação no CEIS/CNEP: impedimento de prefeitura ou de outro estado vale só para quem sancionou (Lei 14.133, art. 156, §§ 4º e 5º); "todas as esferas" vale para o Estado. (FP 7)
- [ ] Sanção sem data final no SIGA pode já ter decorrido; confira o prazo no ato. (FP 8)
- [ ] Sanção de sócio só se estende se ele tem poder de administração (art. 160). (FP 17)
- [ ] Mostre a sanção mais antiga **e** a mais grave (cautelar penal, inidoneidade), não só a primeira da lista; sanção sem data de publicação ordena pela de início e pode sumir atrás de uma mais nova. (FP 30, caso IDEAS)
- [ ] Não conte a mesma sanção duas vezes (na empresa e de novo no contrato). (FP 26, 27)
- [ ] "Sancionada na assinatura" exige a data do **contrato**, não a do termo de rescisão. Rescindir com empresa sancionada é o que a lei pede. Se só a rescisão foi lida, não há data de assinatura. (FP 31, caso IDEAS)

## Datas e valores do contrato

- [ ] Data de fim lida do texto é imprecisa: "aditivo depois do fim" pede o extrato do aditivo. (FP 9, 23)
- [ ] "Aditivo depois do fim" só vale contra o instrumento imediatamente anterior com fim lido; se o anterior não tem fim, ele pode ter prorrogado. (FP 32)
- [ ] Pagar acima do valor original é normal com prorrogações; some os aditivos antes de acusar. (FP 10)
- [ ] Sufixos A/B/C no mesmo processo do SIGA costumam ser períodos ou rubricas distintos, não cópias: some, mas confira registros do mesmo dia e mesmo valor (podem ser duplicata ou duas unidades). Não afirme dupla contagem sem abrir o processo. (caso IDEAS; a primeira leitura, "sufixo duplica", estava errada)
- [ ] Vigência longa é lícita na 14.133 (até 10 anos, arts. 106-107); 60 meses é regra da 8.666. (FP 14)
- [ ] Data inconsistente tira o item do alerta, não só da contagem. (FP 24)
- [ ] Aditivos sem o contrato original no Diário podem virar "contratos" separados: o mesmo pagamento do SIGA aparece várias vezes e a série de prorrogações some. Agrupe pelo número do contrato citado no título ("ao Contrato de Gestão nº 003/2021") antes de contar. (caso IDEAS, 08/12/2026)
- [ ] Nome do Diário com o título "Organização Social de Saúde" na frente não casa com a razão social: tire o título antes de procurar o CNPJ. (caso IDEAS, 08/12/2026)
- [ ] Registros do SIGA com mesma empresa, processo, data e valor quase nunca são cópia: o sufixo do processo (A, B, C) é lote ou unidade. Antes de dizer "valor duplicado", confira objeto, vigência, unidade e pagamento de cada um; antes de somar para um total, confira o sufixo. (dúvida IDEAS, 08/12/2026)
- [ ] Valor homologado da compra no PNCP não é o preço: ele soma os resultados de cada item, e item com dois resultados (vencedor e depois o segundo colocado convocado pelo mesmo preço) conta duas vezes. Antes de dizer "acima do estimado" ou "desconto zero", confira item a item em `/itens/{n}/resultados`. (frentes, 08/12/2026)

## Padrões entre contratos

- [ ] "Escalada" entre contratos do mesmo dia e mesmo processo é item do mesmo processo, não escalada. (FP 11)
- [ ] Ramo de atividade por radical casa no meio da palavra ("obra" em "mão de obra"); use palavra inteira. (FP 12)
- [ ] Variedade de objeto só significa algo com volume (≥ 20 processos, OCP Cardinal R048). (FP 16)
- [ ] Consórcio tem as consorciadas como sócias por construção; não é "mesmos donos". (FP 6)
- [ ] Diretor ou conselheiro em comum não é dono em comum. (FP 5)

## Fracionamento e dispensa

- [ ] A soma é por **mesmo ramo** e valores **inferiores** ao limite (14.133, art. 75, § 1º); use o limite do ano da contratação, não o de hoje. (FP 25)
- [ ] Valor exatamente no teto ou com centavos repetidos é sinal fraco sozinho; exija série no mesmo ramo e unidade.
- [ ] Emergencial é lícita; o vício é recontratar a mesma empresa e passar do prazo (art. 75, VIII). (FP 15)
- [ ] O SIGA quase não marca "emergencial": recontratação de seis em seis meses aparece como "Dispensa - Especial". (FP 28)
- [ ] **Contrato de gestão de OS** (Lei 13.979 ou estadual de OS) entra como "Dispensa - Especial": não é série de dispensas da mesma compra. (FP 28, caso IDEAS)
- [ ] Estatais e entes públicos (natureza jurídica 1xxx, 2011, 2038) saem da série de dispensas. (FP 28)
- [ ] "Mesmo objeto" exige texto que sobreviva às frases-padrão: "conforme contrato em anexo", "conforme documento em anexo", "termo aditivo" não são objeto. Se sobrar só palavra genérica, não compare. (FP 29)
- [ ] Prazo de propostas (Lei 14.133, art. 55) depende do objeto: 8 dias úteis para bens e 10 para serviço comum (menor preço ou maior desconto); 25 para serviço especial e obra. Confira nos itens do PNCP (`materialOuServico`) se é bem ou serviço; o texto do objeto engana ("contratação de empresa para fornecimento" é bem). (A7, 08/12/2026)

## Situação da empresa

- [ ] Baixa ou inaptidão depois do último ato com o Estado é o fim normal da empresa; só conta se anterior ao gasto. (FP 13)
- [ ] Empresa "recém-aberta" pede abertura **antes** do primeiro ato; diferença negativa é erro de dado. (FP 18)
- [ ] Capital social simbólico é normal em sociedade de profissionais (médicos, advogados: naturezas 2232, 2240, 2321) e em associação ou fundação (sem capital). Só é indício em sociedade empresária, e o capital é o de hoje, não o da época do contrato. (frentes, 08/12/2026)
- [ ] Concorrente ligado por sócio: em sociedade de médicos (ou de outros profissionais) com dezenas de cotistas, um cotista em comum não prova que as duas são do mesmo dono. Antes de tratar como competição simulada, confira no quadro de sócios quem administra cada uma e a participação, e na ata do pregão se as duas deram lances de verdade. Operadoras de telefonia com endereço em comum também aparecem: vínculo de contato fica como contexto. (regras-fp-20, 09/12/2026)
- [ ] Concorrente ligado por contato (endereço, telefone, e-mail): descarte primeiro o estrutural, que é a maior fonte de ruído: S.A. grande, banco, seguradora, operadora, estatal, empresas do mesmo grupo declarado ou fundidas, e endereço de porto, condomínio logístico ou galpão de vários lotes. Sinal forte é mesma sala comercial, e-mail do mesmo domínio próprio (não gmail de contador), nomes parecidos e o mesmo telefone fixo em empresas pequenas. (conferência de 44 pares, 09/12/2026)

## Fatores de contexto (não somam sozinhos)

- [ ] Empresa herdada, sucessão societária, ex-servidor sócio, CNPJ divergente e rescisão têm explicação legítima frequente: servem de contexto, não de pontuação. (FP 26)

## Antes de concluir

- [ ] Para cada sinal, escreva a explicação legítima mais plausível e o documento que a afasta.
- [ ] Rode a checagem do tema contra o caso concreto, com o registro na mão, não pela regra.

## Como acrescentar um item

Todo falso positivo novo vira item aqui **no mesmo dia** em que for registrado
em `docs/falsos-positivos.md`: tema, checagem em uma linha, origem (FP N ou
caso e data). Se nenhum tema servir, crie um.
