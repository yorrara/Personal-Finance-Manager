# DOC-DISC-002 — Limites do Produto e Itens Fora de Escopo

## 1. Objetivo do documento

Este documento estabelece os limites do produto Personal Finance Manager, identificando as funcionalidades contempladas em seu escopo geral, as capacidades previstas para suas entregas incrementais e os itens que não serão implementados inicialmente.

Seu objetivo é orientar o desenvolvimento do produto, evitar a inclusão descontrolada de funcionalidades e estabelecer uma referência para futuras decisões de requisitos.

## 2. Escopo geral do produto

O Personal Finance Manager será uma aplicação web de gerenciamento financeiro pessoal, destinada inicialmente ao uso individual.

O produto permitirá registrar, organizar e acompanhar movimentações financeiras, administrar contas e reservas, controlar compromissos financeiros e visualizar informações que auxiliem o planejamento e a tomada de decisões.

A aplicação terá um chatbot com inteligência artificial como interface central de interação. Entretanto, as funcionalidades financeiras também deverão estar disponíveis por meio de interfaces convencionais, permitindo que o sistema seja utilizado independentemente do chatbot.

O desenvolvimento será incremental. As funcionalidades serão distribuídas entre entregas, começando por uma versão simplificada de controle financeiro pessoal e evoluindo posteriormente para recursos mais completos.

## 3. Escopo das entregas

O desenvolvimento do Personal Finance Manager será dividido em entregas incrementais. Cada entrega deverá ampliar as capacidades do sistema sem comprometer a estabilidade e o funcionamento das funcionalidades já implementadas.

### 3.1. Entrega A — Controle financeiro básico

A Entrega A terá como objetivo disponibilizar uma versão inicial e funcional do sistema, concentrada nas operações essenciais de controle financeiro pessoal.

Estarão contempladas as seguintes funcionalidades:

- Cadastro e configuração de uma conta bancária principal, inicialmente identificada como Nubank.
- Registro manual do saldo inicial, acompanhado de sua data de referência.
- Registro de receitas efetivamente recebidas.
- Registro de despesas efetivamente realizadas.
- Identificação do Pix como forma de pagamento.
- Utilização de categorias predefinidas e personalizadas para organizar movimentações.
- Consulta, edição e exclusão de movimentações financeiras.
- Registro de movimentações com datas anteriores.
- Consulta ao histórico de movimentações, com filtros por período e categoria.
- Cadastro e acompanhamento de uma reserva financeira geral.
- Registro de transferências entre a conta bancária e a reserva, sem classificá-las como receitas ou despesas.
- Apresentação de informações financeiras básicas, incluindo saldo bancário, valor reservado, dinheiro disponível, receitas e despesas do período e gastos por categoria.

A primeira entrega não contemplará o controle de cartões de crédito, faturas, parcelamentos ou despesas recorrentes.

### 3.2. Entrega B — Ampliação do controle financeiro

A Entrega B ampliará os recursos de gerenciamento financeiro, incorporando funcionalidades que exigem regras e controles adicionais.

Estarão previstas:

- Cadastro e gerenciamento dos cartões Nubank e Inter.
- Registro de compras realizadas no crédito.
- Controle de faturas atuais e futuras.
- Configuração e acompanhamento de datas de fechamento e vencimento.
- Registro e acompanhamento de compras parceladas.
- Acompanhamento das parcelas futuras.
- Possibilidade de antecipação de parcelas.
- Registro de faturas existentes antes do início da utilização do sistema.
- Controle de pagamentos de faturas, evitando que uma compra já contabilizada como despesa seja contabilizada novamente no pagamento.

A Entrega B também contemplará a evolução dos recursos de organização financeira, conforme os requisitos específicos que serão definidos posteriormente.

### 3.3. Evoluções posteriores

Após a conclusão da Entrega B, poderão ser consideradas novas funcionalidades, conforme as necessidades identificadas e a evolução do produto.

Entre as funcionalidades previstas para avaliação estão:

- Cadastro de múltiplas contas bancárias.
- Controle de despesas recorrentes.
- Calendário financeiro.
- Notificações e lembretes.
- Orçamentos por categoria.
- Metas financeiras.
- Comparações de desempenho financeiro entre períodos.
- Identificação de padrões de gastos.
- Gerenciamento de despesas compartilhadas.
- Exportação de informações financeiras.
- Histórico detalhado de alterações.
- Recuperação de movimentações excluídas.
- Funcionamento offline.

A inclusão dessas funcionalidades dependerá de planejamento e especificação próprios, não sendo consideradas obrigações das primeiras entregas.

## 4. Itens fora de escopo

As funcionalidades descritas nesta seção não serão contempladas nas primeiras entregas do Personal Finance Manager.

Sua eventual inclusão dependerá de uma avaliação posterior de necessidade, viabilidade e prioridade.

### 4.1. Fora de escopo da Entrega A

Não serão implementados na primeira entrega:

- Controle de cartões de crédito.
- Registro e gerenciamento de faturas.
- Controle de compras parceladas.
- Antecipação de parcelas.
- Registro de despesas recorrentes.
- Cadastro de múltiplas contas bancárias.
- Cadastro de múltiplas reservas financeiras.
- Controle de compromissos financeiros futuros.
- Orçamentos por categoria.
- Metas financeiras.
- Calendário financeiro.
- Notificações e lembretes.
- Exportação de dados financeiros.
- Histórico detalhado de alterações.
- Recuperação de movimentações excluídas.
- Comparação de desempenho financeiro entre diferentes meses.
- Identificação automatizada de padrões de consumo.
- Funcionamento offline.

### 4.2. Fora de escopo das primeiras entregas

Também não serão contemplados inicialmente:

- Integração automática com instituições bancárias.
- Sincronização automática de movimentações bancárias.
- Gerenciamento de despesas compartilhadas.
- Funcionamento multiusuário.
- Suporte a múltiplas moedas.
- Suporte a múltiplos idiomas.
- Aplicativo móvel nativo independente da aplicação web.

Esses itens poderão ser reconsiderados em versões futuras, caso sejam identificadas necessidades que justifiquem sua inclusão.

## 5. Restrições do produto

O desenvolvimento e o funcionamento do Personal Finance Manager deverão respeitar as seguintes condições:

1. **Público inicial:** o produto será desenvolvido inicialmente para uso pessoal e individual.
2. **Plataforma:** a aplicação será disponibilizada por meio de uma interface web, acessível por computadores e dispositivos móveis.
3. **Idioma:** a interface inicial será disponibilizada em português brasileiro.
4. **Moeda:** os valores financeiros serão representados em reais brasileiros (BRL).
5. **Registros financeiros:** inicialmente, as movimentações serão inseridas manualmente pelo usuário.
6. **Conta principal:** a Entrega A trabalhará com uma única conta bancária principal, inicialmente identificada como Nubank.
7. **Reserva financeira:** a primeira entrega permitirá o gerenciamento de uma reserva financeira geral, com atualizações manuais.
8. **Estratégia de desenvolvimento:** o produto será desenvolvido incrementalmente, respeitando a divisão de funcionalidades entre as entregas.
9. **Inteligência artificial:** o chatbot será integrado após a construção do núcleo financeiro, e suas operações deverão respeitar as validações e regras estabelecidas pelo sistema.
10. **Funcionamento independente do chatbot:** as funcionalidades financeiras deverão permanecer acessíveis por interfaces convencionais, sem exigir interação com inteligência artificial.
11. **Conexão com a internet:** as primeiras entregas dependerão de conexão com a internet.
12. **Dados de desenvolvimento:** dados fictícios serão utilizados durante o desenvolvimento e os testes. Dados financeiros reais serão utilizados no ambiente de uso pessoal.

## 6. Limitações conhecidas

Considerando o escopo definido para as primeiras entregas, o Personal Finance Manager apresentará as seguintes limitações:

### 6.1. Dependência de registros manuais

Como não haverá integração bancária automática inicialmente, a atualização das informações dependerá dos registros realizados pelo usuário.

Consequentemente, o sistema não poderá garantir que todas as movimentações da conta bancária estejam representadas em seus registros.

### 6.2. Ausência de controle de crédito na Entrega A

A primeira entrega não contemplará o gerenciamento de cartões de crédito e faturas.

Portanto, as informações financeiras apresentadas nessa versão não representarão compromissos associados a compras no crédito que não estejam contemplados pelo escopo inicial.

### 6.3. Ausência de gerenciamento de compromissos futuros

A Entrega A não permitirá o gerenciamento estruturado de despesas recorrentes ou outros compromissos financeiros futuros.

Assim, os relatórios iniciais estarão concentrados nas movimentações efetivamente registradas.

### 6.4. Dependência de conexão com a internet

As primeiras entregas dependerão de conexão com a internet para utilização da aplicação.

O funcionamento offline será avaliado posteriormente, considerando sua viabilidade técnica e os requisitos necessários.

### 6.5. Limitações das análises financeiras

A qualidade das informações e análises apresentadas dependerá da consistência, atualização e quantidade dos registros realizados pelo usuário.

Análises comparativas e identificação de padrões poderão apresentar limitações enquanto não houver histórico suficiente.

## 7. Dependências e considerações para evolução

A implementação das funcionalidades do Personal Finance Manager deverá considerar as dependências entre os recursos financeiros e as regras necessárias para seu funcionamento.

### 7.1. Dependências da Entrega A

| Funcionalidade | Dependências e informações necessárias |
|---|---|
| Cálculo do saldo bancário | Saldo inicial, receitas e despesas registradas e transferências realizadas. |
| Controle de reservas | Valor reservado e transferências entre conta e reserva. |
| Cálculo do dinheiro disponível | Saldo bancário e valores reservados, conforme regras de cálculo a serem especificadas. |
| Histórico financeiro | Registros de receitas e despesas, datas e categorias. |
| Relatórios por categoria | Categorias associadas às movimentações. |

### 7.2. Dependências da Entrega B

| Funcionalidade | Dependências e informações necessárias |
|---|---|
| Controle de cartões | Cadastro e identificação dos cartões. |
| Controle de faturas | Compras realizadas, datas de fechamento e vencimento. |
| Parcelamentos | Registro da compra, quantidade de parcelas e datas correspondentes. |
| Antecipação de parcelas | Existência de parcelamentos e regras de atualização dos compromissos. |
| Pagamento de faturas | Controle das compras e dos valores já contabilizados como despesas. |

### 7.3. Dependências das evoluções posteriores

| Funcionalidade | Dependências e informações necessárias |
|---|---|
| Despesas recorrentes | Frequência, datas, valores e geração de ocorrências. |
| Calendário financeiro | Movimentações e compromissos com datas associadas. |
| Notificações | Eventos, datas relevantes e regras de notificação. |
| Orçamentos | Categorias e registros de despesas. |
| Metas financeiras | Valores definidos, reservas e acompanhamento de progresso. |
| Comparações mensais | Histórico financeiro organizado por períodos. |
| Identificação de padrões | Histórico suficiente e categorização consistente. |
| Funcionamento offline | Estratégia de armazenamento local e sincronização de dados. |
| Integração bancária | Disponibilidade de integrações e mecanismos de comunicação com instituições financeiras. |

### 7.4. Regras que deverão ser especificadas posteriormente

Algumas regras financeiras e técnicas ainda não foram detalhadas e deverão ser definidas em etapas posteriores da Engenharia de Requisitos.

Entre elas:

- Fórmula de cálculo do saldo bancário e do dinheiro disponível.
- Procedimentos para ajustes de saldo.
- Regras de atualização das reservas.
- Tratamento de movimentações excluídas.
- Regras de consistência entre compras, faturas e pagamentos.
- Tratamento de despesas previstas, realizadas e pagas.
- Requisitos de segurança, autenticação e proteção de dados.
- Estratégia técnica para funcionamento offline.
