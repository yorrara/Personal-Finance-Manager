# Objetivos e Benefícios do Produto

## 1. Identificação

| Campo              | Informação                        |
| ------------------ | --------------------------------- |
| Projeto            | Personal Finance Manager          |
| Documento          | Objetivos e Benefícios do Produto |
| Identificador      | DOC-DISC-001                      |
| Versão             | 1.0                               |
| Fase               | Descoberta e Organização          |
| Status             | Em documentação                   |
| Data de elaboração | 07/12/2026                        |

## 2. Contextualização do Produto

O Personal Finance Manager é uma aplicação web responsiva de gerenciamento financeiro pessoal, inicialmente destinada a uma única usuária.

O produto tem como proposta facilitar o registro e a organização das movimentações financeiras por meio de um chatbot com inteligência artificial, permitindo que a usuária informe receitas e despesas por meio de uma interação conversacional.

Além do registro financeiro, o sistema pretende proporcionar uma visão organizada da situação financeira, auxiliar no planejamento mensal, permitir o acompanhamento de objetivos financeiros e oferecer informações que apoiem decisões de consumo mais conscientes.

A primeira versão será baseada em informações fornecidas manualmente pela usuária, sem integração bancária automática. A possibilidade de integração com instituições financeiras será considerada futuramente.

## 3. Problema Identificado

A usuária apresenta dificuldades em manter uma organização financeira consistente devido à falta de praticidade dos métodos tradicionais de registro de despesas e à dificuldade de manter o hábito de acompanhar suas movimentações financeiras.

A ausência de registros organizados dificulta a visualização dos gastos, a identificação de comportamentos de consumo e o planejamento financeiro. Como consequência, ocorrem despesas não planejadas e dificuldades para reservar recursos destinados a necessidades e objetivos futuros.

Existe, portanto, a necessidade de uma ferramenta que facilite o registro e a organização das movimentações financeiras, proporcionando maior visibilidade sobre a utilização do dinheiro e auxiliando no desenvolvimento de hábitos de planejamento financeiro.

## 4. Objetivo Geral

Desenvolver uma aplicação web de gerenciamento financeiro pessoal que facilite o registro e a organização das movimentações financeiras por meio de um chatbot com inteligência artificial, proporcionando visibilidade sobre os recursos disponíveis, auxiliando no planejamento financeiro e apoiando decisões de consumo mais conscientes.

## 5. Objetivos Específicos

| Código | Objetivo                                                                                                     |
| ------ | ------------------------------------------------------------------------------------------------------------ |
| OE01   | Facilitar o registro e a organização das movimentações financeiras por meio de uma interface conversacional. |
| OE02   | Proporcionar visibilidade sobre o saldo disponível, despesas e compromissos financeiros.                     |
| OE03   | Permitir o planejamento financeiro mensal e o acompanhamento de objetivos financeiros.                       |
| OE04   | Oferecer análises e simulações que auxiliem na compreensão da situação financeira e na tomada de decisões.   |

## 6. Benefícios Esperados

| Código | Benefício                                                        | Relação com o produto                             |
| ------ | ---------------------------------------------------------------- | ------------------------------------------------- |
| BE01   | Redução da dificuldade de registrar movimentações financeiras.   | Registro por chatbot.                             |
| BE02   | Maior organização das informações financeiras.                   | Organização de receitas e despesas.               |
| BE03   | Maior clareza sobre o dinheiro efetivamente disponível.          | Resumo financeiro e cálculo do saldo disponível.  |
| BE04   | Melhor compreensão dos hábitos e padrões de consumo.             | Análises financeiras.                             |
| BE05   | Maior facilidade para planejar compras e objetivos futuros.      | Planejamento mensal e objetivos financeiros.      |
| BE06   | Melhor compreensão das consequências de compras e parcelamentos. | Simulações financeiras.                           |
| BE07   | Apoio à tomada de decisões financeiras mais conscientes.         | Relatórios e informações financeiras.             |
| BE08   | Maior controle sobre a execução do planejamento financeiro.      | Comparação entre valores planejados e realizados. |

## 7. Indicadores de Sucesso

Os indicadores serão utilizados para acompanhar a utilização do produto, a qualidade de suas funcionalidades e os resultados esperados.

| Código | Indicador                                                                          | Tipo       | Forma de acompanhamento                                                                       |
| ------ | ---------------------------------------------------------------------------------- | ---------- | --------------------------------------------------------------------------------------------- |
| IND01  | Percentual de movimentações registradas em relação às movimentações identificadas. | Resultado  | Movimentações registradas ÷ movimentações identificadas × 100.                                |
| IND02  | Percentual de movimentações categorizadas em relação às movimentações registradas. | Resultado  | Movimentações categorizadas ÷ movimentações registradas × 100.                                |
| IND03  | Valor de gastos não planejados por categoria e período.                            | Resultado  | Soma dos gastos classificados como não planejados por categoria e período.                    |
| IND04  | Progresso dos objetivos financeiros.                                               | Resultado  | Valor reservado para o objetivo em relação ao valor desejado.                                 |
| IND05  | Frequência de consulta ao resumo financeiro.                                       | Utilização | Quantidade de consultas ao resumo em determinado período.                                     |
| IND06  | Quantidade de simulações financeiras realizadas.                                   | Utilização | Número de simulações realizadas em determinado período.                                       |
| IND07  | Precisão do cálculo do saldo disponível.                                           | Qualidade  | Comparação entre os resultados apresentados pelo sistema e os resultados esperados em testes. |
| IND08  | Diferença entre gastos planejados e realizados.                                    | Resultado  | Comparação entre o valor planejado e o valor efetivamente gasto por categoria e período.      |
| IND09  | Valor reservado para objetivos e outras finalidades.                               | Resultado  | Soma dos valores destinados a reservas em determinado período.                                |

### 7.1. Linha de Base e Metas

As metas numéricas não serão estabelecidas arbitrariamente nesta etapa.

Para os indicadores que dependem do comportamento da usuária, a linha de base será inicialmente desconhecida e deverá ser levantada durante a utilização do sistema.

O período inicial de avaliação dos resultados será de três a seis meses, permitindo observar mudanças ao longo do tempo.

Os indicadores relacionados à qualidade técnica, como a precisão dos cálculos financeiros, poderão ser avaliados durante o desenvolvimento por meio de testes com resultados esperados conhecidos.

### 7.2. Observações sobre os Indicadores

- Os indicadores de utilização demonstram se determinadas funcionalidades estão sendo utilizadas, mas não comprovam isoladamente a melhoria da organização financeira.
- O acompanhamento de valores reservados não deve ser interpretado automaticamente como economia ou redução de despesas.
- A comparação entre valores planejados e realizados deverá considerar o período e a categoria correspondentes.
- A avaliação dos gastos não planejados dependerá da classificação das movimentações.

## 8. Premissas e Limitações

### 8.1. Premissas

1. Inicialmente, o sistema será utilizado por uma única usuária.
2. O chatbot com inteligência artificial será a principal interface de registro financeiro.
3. A usuária fornecerá manualmente as informações sobre receitas e despesas por meio da interação com o chatbot.
4. Os cálculos e as análises dependerão da qualidade e da atualização dos dados registrados.
5. O sistema deverá funcionar em diferentes tamanhos de tela.
6. O planejamento financeiro será organizado por períodos, inicialmente mensais.
7. A usuária deverá poder acompanhar e corrigir as informações registradas.

### 8.2. Limitações

1. A primeira versão não terá integração bancária automática.
2. A precisão das análises dependerá das informações fornecidas.
3. A classificação de despesas poderá exigir confirmação da usuária.
4. As regras de cálculo do saldo disponível ainda precisam ser especificadas.
5. As regras para parcelamentos e compromissos futuros ainda precisam ser definidas.
6. O funcionamento detalhado da inteligência artificial será especificado em etapas posteriores.

## 9. Pontos Pendentes de Definição

| Código | Ponto pendente                                                                             |
| ------ | ------------------------------------------------------------------------------------------ |
| PD01   | Definir como o chatbot interpretará mensagens e identificará movimentações financeiras.    |
| PD02   | Definir as regras de cálculo do saldo disponível.                                          |
| PD03   | Definir o tratamento de compras parceladas e compromissos futuros.                         |
| PD04   | Refinar a classificação de despesas impulsivas, necessárias, imprevistas e não planejadas. |
| PD05   | Definir como a inteligência artificial auxiliará na classificação e análise dos gastos.    |
| PD06   | Avaliar futuramente a integração com instituições bancárias.                               |

---

**Fim do documento.**
