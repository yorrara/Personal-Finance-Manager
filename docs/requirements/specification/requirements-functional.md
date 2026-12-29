# Requisitos Funcionais — Personal Finance Manager

**Identificador:** DOC-SPEC-001  
**Documento:** Requisitos Funcionais  
**Projeto:** Personal Finance Manager  
**Versão:** 1.0 — Primeira versão para validação  
**Escopo principal:** Entrega A — MVP

---

## 1. Objetivo

Este documento especifica os requisitos funcionais do Personal Finance Manager, descrevendo os comportamentos e as funcionalidades que o sistema deverá oferecer ao usuário.

Os requisitos foram definidos a partir dos objetivos do produto e das decisões tomadas durante a etapa de descoberta.

O documento tem como finalidade orientar o desenvolvimento, estabelecer o comportamento esperado do sistema e permitir a verificação das funcionalidades implementadas.

## 2. Escopo

A especificação concentra-se na Entrega A do produto, que corresponde ao MVP.

A primeira entrega deverá permitir:

- Cadastrar e consultar uma conta bancária principal.
- Informar e administrar o saldo inicial.
- Registrar receitas e despesas realizadas.
- Consultar, editar e excluir movimentações.
- Administrar categorias.
- Gerenciar uma reserva financeira.
- Registrar transferências entre conta e reserva.
- Consultar o histórico financeiro.
- Visualizar informações financeiras em um painel.
- Consultar relatórios básicos.

### 2.1. Funcionalidades fora do escopo desta especificação

As funcionalidades abaixo serão especificadas em etapas posteriores:

- Gerenciamento de cartões de crédito.
- Compras no crédito.
- Faturas e pagamentos de faturas.
- Parcelamentos e antecipação de parcelas.
- Múltiplas contas bancárias.
- Despesas recorrentes.
- Calendário financeiro.
- Notificações e lembretes.
- Orçamentos e metas financeiras.
- Recuperação de movimentações excluídas.
- Histórico detalhado de alterações.
- Exportação de dados.
- Funcionamento offline.
- Integração bancária automática.
- Integração completa com inteligência artificial.

A arquitetura deverá considerar a possibilidade de evolução do produto, sem exigir que essas funcionalidades sejam implementadas no MVP.

## 3. Atores e contexto de uso

### 3.1. Ator principal

**AT-001 — Proprietária do sistema**

Pessoa responsável por utilizar e administrar a aplicação.

Poderá realizar operações financeiras, consultar informações, administrar categorias e gerenciar a reserva.

O uso inicial será individual, sem gerenciamento de múltiplos usuários.

### 3.2. Interfaces de interação

O sistema deverá oferecer:

- Interface convencional, com telas e formulários.
- Interface conversacional, por meio do chatbot, cuja integração completa será desenvolvida posteriormente.

As interfaces representam diferentes formas de interação com o mesmo sistema, não atores independentes.

As operações financeiras deverão continuar disponíveis pela interface convencional, independentemente da disponibilidade do chatbot.

## 4. Módulos funcionais

O MVP será organizado nos seguintes módulos:

| Identificador | Módulo | Finalidade |
|---|---|---|
| MOD-01 | Conta bancária | Administrar a conta principal e seus dados. |
| MOD-02 | Saldo | Informar, consultar e corrigir saldos. |
| MOD-03 | Movimentações | Registrar e administrar receitas e despesas. |
| MOD-04 | Categorias | Organizar as movimentações financeiras. |
| MOD-05 | Reserva financeira | Administrar o dinheiro reservado. |
| MOD-06 | Transferências | Registrar movimentações entre conta e reserva. |
| MOD-07 | Histórico | Consultar movimentações registradas. |
| MOD-08 | Painel financeiro | Apresentar uma visão geral das finanças. |
| MOD-09 | Relatórios | Apresentar informações financeiras organizadas. |

---

# 5. Requisitos funcionais

## MOD-01 — Conta bancária

### RF-001 — Cadastrar conta bancária

**Descrição:** O sistema deverá permitir que a usuária cadastre manualmente uma conta bancária principal.

**Justificativa:** Permitir identificar a conta utilizada no controle financeiro.

**Entradas:**
- Nome da conta.
- Instituição financeira.

**Processamento:**
- Validar os dados informados.
- Registrar a conta no sistema.

**Saídas:**
- Confirmação do cadastro.
- Exibição dos dados cadastrados.

**Exceções:**
- Impedir o cadastro quando os campos obrigatórios não forem preenchidos.
- Informar quando os dados não forem válidos.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Cadastrar uma conta Nubank e verificar se suas informações são armazenadas e apresentadas corretamente.

### RF-002 — Consultar dados da conta

**Descrição:** O sistema deverá permitir consultar as informações da conta bancária cadastrada.

**Justificativa:** Permitir visualizar os dados utilizados no controle financeiro.

**Entradas:** Solicitação de consulta.

**Processamento:** Recuperar os dados da conta cadastrada.

**Saídas:** Exibição das informações da conta.

**Exceções:** Informar quando não existir uma conta cadastrada.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Consultar a conta e verificar se os dados apresentados correspondem aos cadastrados.

### RF-003 — Editar dados da conta

**Descrição:** O sistema deverá permitir editar as informações da conta bancária cadastrada.

**Justificativa:** Permitir corrigir ou atualizar informações.

**Entradas:** Novos dados da conta.

**Processamento:** Validar e atualizar as informações.

**Saídas:** Confirmação da atualização e apresentação dos dados atualizados.

**Exceções:** Impedir a atualização quando os dados obrigatórios forem inválidos.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Alterar o nome da conta e verificar se a informação atualizada permanece disponível após nova consulta.

## MOD-02 — Saldo

### RF-004 — Informar saldo inicial

**Descrição:** O sistema deverá permitir informar manualmente o saldo inicial da conta, associado a uma data de referência.

**Justificativa:** Estabelecer o ponto de partida do acompanhamento financeiro.

**Entradas:**
- Valor do saldo inicial.
- Data de referência.

**Processamento:**
- Validar o valor e a data.
- Registrar o saldo inicial.
- Utilizar as informações como referência para os cálculos financeiros.

**Saídas:** Confirmação do registro e apresentação do saldo inicial.

**Exceções:** Impedir o registro quando os dados obrigatórios forem inválidos.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Informar um saldo inicial e verificar se o sistema o utiliza como referência para apresentar o saldo bancário.

### RF-005 — Consultar saldo bancário

**Descrição:** O sistema deverá permitir consultar o saldo bancário calculado pelo sistema.

**Justificativa:** Oferecer visibilidade sobre os recursos financeiros registrados.

**Entradas:** Solicitação de consulta.

**Processamento:** Recuperar o saldo inicial e considerar as movimentações financeiras aplicáveis.

**Saídas:** Exibição do saldo bancário calculado.

**Exceções:** Informar quando não houver informações suficientes para apresentar um saldo válido.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Registrar movimentações e conferir se o saldo apresentado corresponde aos dados registrados.

### RF-006 — Editar saldo inicial

**Descrição:** O sistema deverá permitir editar o saldo inicial e sua data de referência.

**Justificativa:** Possibilitar corrigir informações utilizadas como ponto de partida do controle financeiro.

**Entradas:** Novo valor e nova data de referência.

**Processamento:** Validar os dados e atualizar o registro inicial, recalculando os valores financeiros afetados.

**Saídas:** Confirmação da atualização e apresentação dos valores recalculados.

**Exceções:** Impedir alterações com dados inválidos.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Alterar o saldo inicial e verificar se os valores financeiros relacionados são atualizados corretamente.

### RF-007 — Realizar ajuste de saldo

**Descrição:** O sistema deverá permitir corrigir manualmente uma divergência entre o saldo apresentado e o saldo real da conta.

**Justificativa:** Permitir manter a consistência entre o controle financeiro e a situação da conta bancária.

**Entradas:**
- Valor do ajuste.
- Data.
- Descrição ou justificativa.

**Processamento:** Validar e registrar o ajuste, atualizando o saldo correspondente.

**Saídas:** Confirmação do ajuste e apresentação do saldo atualizado.

**Exceções:** Impedir o registro de ajustes com informações inválidas.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Realizar um ajuste e conferir se o saldo apresentado foi atualizado conforme o valor informado.

## MOD-03 — Movimentações financeiras

### RF-008 — Registrar receita

**Descrição:** O sistema deverá permitir registrar receitas efetivamente recebidas.

**Justificativa:** Registrar entradas financeiras e possibilitar o acompanhamento das receitas.

**Entradas:**
- Valor.
- Descrição.
- Data.
- Forma de recebimento.
- Categoria, quando aplicável.
- Observações, quando aplicável.

**Processamento:**
- Validar os campos obrigatórios.
- Verificar se o valor é válido e positivo.
- Registrar a receita.
- Atualizar os cálculos financeiros correspondentes.

**Saídas:** Confirmação do registro e disponibilização da receita no histórico.

**Exceções:**
- Impedir o registro sem os campos obrigatórios.
- Impedir valores iguais a zero ou negativos.
- Informar falhas no salvamento.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Registrar uma receita e verificar se ela aparece no histórico e influencia corretamente os valores financeiros.

### RF-009 — Registrar despesa

**Descrição:** O sistema deverá permitir registrar despesas efetivamente realizadas.

**Justificativa:** Registrar saídas financeiras e acompanhar os gastos.

**Entradas:**
- Valor.
- Descrição.
- Data.
- Forma de pagamento.
- Categoria, quando aplicável.
- Observações, quando aplicável.

**Processamento:**
- Validar os campos obrigatórios.
- Verificar se o valor é válido e positivo.
- Registrar a despesa.
- Atualizar os cálculos financeiros correspondentes.

**Saídas:** Confirmação do registro e disponibilização da despesa no histórico.

**Exceções:**
- Impedir o registro sem os campos obrigatórios.
- Impedir valores iguais a zero ou negativos.
- Informar falhas no salvamento.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Registrar uma despesa e verificar se ela aparece no histórico e influencia corretamente os valores financeiros.

### RF-010 — Consultar movimentações

**Descrição:** O sistema deverá permitir consultar as receitas e despesas registradas.

**Justificativa:** Facilitar o acompanhamento das movimentações financeiras.

**Entradas:** Solicitação de consulta.

**Processamento:** Recuperar as movimentações armazenadas.

**Saídas:** Apresentação das movimentações com suas informações.

**Exceções:** Informar quando não existirem movimentações correspondentes.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Registrar receitas e despesas e verificar se todas podem ser consultadas.

### RF-011 — Editar movimentação

**Descrição:** O sistema deverá permitir editar informações de uma movimentação registrada.

**Justificativa:** Corrigir informações inseridas incorretamente.

**Entradas:** Identificação da movimentação e novos dados.

**Processamento:**
- Recuperar a movimentação.
- Validar os novos dados.
- Atualizar as informações.
- Recalcular os valores financeiros afetados.

**Saídas:** Confirmação da atualização e apresentação dos dados corrigidos.

**Exceções:**
- Impedir alterações com informações inválidas.
- Informar quando a movimentação não for encontrada.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Editar uma movimentação e verificar se os dados e os valores financeiros relacionados foram atualizados.

### RF-012 — Excluir movimentação

**Descrição:** O sistema deverá permitir excluir uma movimentação registrada, mediante confirmação da usuária.

**Justificativa:** Permitir remover registros incorretos ou desnecessários.

**Entradas:** Identificação da movimentação e confirmação da exclusão.

**Processamento:**
- Localizar a movimentação.
- Solicitar confirmação.
- Executar a exclusão.
- Atualizar os valores financeiros afetados.

**Saídas:** Confirmação da exclusão e apresentação dos valores atualizados.

**Exceções:**
- Cancelar a operação quando a usuária não confirmar.
- Informar quando a movimentação não for encontrada.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Excluir uma movimentação e verificar se ela deixa de aparecer no histórico e se os valores financeiros são recalculados.

**Observação:** A recuperação de movimentações excluídas será especificada em uma evolução futura. A estratégia de armazenamento deverá considerar essa possibilidade.

## MOD-04 — Categorias

### RF-013 — Consultar categorias

**Descrição:** O sistema deverá permitir consultar as categorias disponíveis para organização das movimentações.

**Justificativa:** Facilitar a classificação das receitas e despesas.

**Entradas:** Solicitação de consulta.

**Processamento:** Recuperar as categorias disponíveis.

**Saídas:** Apresentação das categorias.

**Exceções:** Informar quando não houver categorias disponíveis.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Consultar as categorias e verificar se as opções cadastradas são apresentadas.

### RF-014 — Criar categoria personalizada

**Descrição:** O sistema deverá permitir criar categorias personalizadas.

**Justificativa:** Adaptar a organização financeira às necessidades da usuária.

**Entradas:** Nome e informações da categoria.

**Processamento:** Validar e registrar a nova categoria.

**Saídas:** Confirmação e disponibilização da categoria.

**Exceções:** Impedir cadastro sem informações obrigatórias ou com dados inválidos.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Criar uma categoria e verificar se ela fica disponível para classificação das movimentações.

### RF-015 — Editar categoria personalizada

**Descrição:** O sistema deverá permitir editar categorias personalizadas.

**Justificativa:** Possibilitar corrigir ou atualizar a organização financeira.

**Entradas:** Identificação da categoria e novos dados.

**Processamento:** Validar e atualizar as informações.

**Saídas:** Confirmação e apresentação da categoria atualizada.

**Exceções:** Informar quando a categoria não for encontrada ou os dados forem inválidos.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Editar uma categoria e verificar se suas informações foram atualizadas.

### RF-016 — Excluir categoria personalizada

**Descrição:** O sistema deverá permitir excluir categorias personalizadas que não estejam associadas a movimentações.

**Justificativa:** Permitir remover categorias que não serão mais utilizadas sem comprometer a organização do histórico.

**Entradas:** Identificação da categoria e confirmação da exclusão.

**Processamento:**
- Verificar se existem movimentações associadas.
- Solicitar confirmação.
- Excluir a categoria quando não houver vínculos.

**Saídas:** Confirmação da exclusão.

**Exceções:** Impedir a exclusão quando houver movimentações associadas.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Tentar excluir uma categoria sem movimentações e outra associada a movimentações, verificando os comportamentos esperados.

## MOD-05 — Reserva financeira

### RF-017 — Configurar reserva financeira

**Descrição:** O sistema deverá permitir iniciar a reserva financeira com saldo zero ou com um valor inicial informado.

**Justificativa:** Permitir controlar separadamente os recursos destinados à reserva.

**Entradas:** Valor inicial, quando aplicável.

**Processamento:** Validar e registrar o saldo inicial da reserva.

**Saídas:** Confirmação da configuração e apresentação do saldo reservado.

**Exceções:** Impedir valores inválidos.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Configurar a reserva nas duas modalidades e verificar se o saldo inicial corresponde ao informado.

### RF-018 — Consultar reserva financeira

**Descrição:** O sistema deverá permitir consultar o saldo disponível na reserva.

**Justificativa:** Oferecer visibilidade sobre os recursos reservados.

**Entradas:** Solicitação de consulta.

**Processamento:** Recuperar o saldo da reserva e considerar as transferências e ajustes realizados.

**Saídas:** Exibição do saldo reservado.

**Exceções:** Informar quando a reserva ainda não estiver configurada.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Consultar a reserva e conferir se o saldo corresponde às operações registradas.

### RF-019 — Ajustar saldo da reserva

**Descrição:** O sistema deverá permitir realizar ajustes manuais no saldo da reserva.

**Justificativa:** Corrigir divergências ou atualizar o valor registrado.

**Entradas:**
- Valor do ajuste.
- Data.
- Descrição ou justificativa.

**Processamento:** Validar e registrar o ajuste, atualizando o saldo reservado.

**Saídas:** Confirmação e apresentação do saldo atualizado.

**Exceções:** Impedir ajustes com informações inválidas.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Realizar um ajuste e conferir se o saldo da reserva foi atualizado corretamente.

## MOD-06 — Transferências

### RF-020 — Transferir dinheiro entre conta e reserva

**Descrição:** O sistema deverá permitir transferir valores entre a conta bancária e a reserva financeira.

**Justificativa:** Controlar a movimentação de dinheiro entre os recursos disponíveis e reservados.

**Entradas:**
- Valor.
- Data.
- Descrição.
- Origem.
- Destino.

**Processamento:**
- Validar os dados informados.
- Verificar se existe saldo disponível na origem.
- Registrar a transferência.
- Atualizar os saldos envolvidos.

**Saídas:** Confirmação da transferência e apresentação dos saldos atualizados.

**Exceções:**
- Impedir valores inválidos.
- Impedir transferências superiores ao saldo disponível na origem.
- Informar quando a origem ou destino não estiver disponível.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Realizar transferências nos dois sentidos e verificar se os saldos são atualizados sem gerar receitas ou despesas.

### RF-021 — Consultar histórico de transferências

**Descrição:** O sistema deverá permitir consultar as transferências realizadas entre conta e reserva.

**Justificativa:** Facilitar o acompanhamento das movimentações internas.

**Entradas:** Solicitação de consulta.

**Processamento:** Recuperar as transferências registradas.

**Saídas:** Apresentação dos valores, datas, descrições, origens e destinos.

**Exceções:** Informar quando não houver transferências registradas.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Realizar transferências e verificar se elas aparecem corretamente no histórico.

## MOD-07 — Histórico

### RF-022 — Filtrar movimentações por período

**Descrição:** O sistema deverá permitir consultar movimentações considerando um período específico.

**Justificativa:** Facilitar a análise das atividades financeiras em diferentes intervalos de tempo.

**Entradas:** Data inicial e data final.

**Processamento:** Recuperar movimentações que correspondam ao período informado.

**Saídas:** Apresentação das movimentações filtradas.

**Exceções:** Informar quando não existirem registros no período ou quando as datas forem inválidas.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Consultar diferentes períodos e verificar se somente as movimentações correspondentes são apresentadas.

### RF-023 — Filtrar movimentações por categoria

**Descrição:** O sistema deverá permitir filtrar movimentações por categoria.

**Justificativa:** Facilitar a identificação dos gastos e receitas associados a cada categoria.

**Entradas:** Categoria selecionada.

**Processamento:** Recuperar movimentações associadas à categoria.

**Saídas:** Apresentação dos registros correspondentes.

**Exceções:** Informar quando não existirem movimentações na categoria.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Selecionar uma categoria e verificar se as movimentações apresentadas correspondem a ela.

### RF-024 — Pesquisar e ordenar movimentações

**Descrição:** O sistema deverá permitir pesquisar e ordenar movimentações por informações disponíveis.

**Justificativa:** Facilitar a localização e a organização dos registros financeiros.

**Entradas:**
- Termo de pesquisa.
- Critério de ordenação.

**Processamento:** Pesquisar registros pela descrição e permitir ordenação por data ou valor.

**Saídas:** Apresentação dos resultados encontrados e organizados conforme o critério escolhido.

**Exceções:** Informar quando não houver resultados correspondentes.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Pesquisar uma descrição e ordenar os resultados por data e valor.

## MOD-08 — Painel financeiro

### RF-025 — Visualizar painel financeiro

**Descrição:** O sistema deverá apresentar um painel com uma visão geral da situação financeira.

**Justificativa:** Permitir acompanhar os principais indicadores financeiros em um único local.

**Entradas:** Solicitação de visualização e período selecionado.

**Processamento:** Recuperar e organizar os dados financeiros correspondentes.

**Saídas:** Apresentação de:
- Saldo bancário.
- Valor reservado.
- Dinheiro disponível.
- Total de receitas do período.
- Total de despesas do período.
- Gastos por categoria.

**Exceções:** Informar quando não houver informações suficientes para apresentar determinado indicador.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Registrar movimentações e verificar se os indicadores apresentados correspondem aos registros.

### RF-026 — Selecionar período do painel

**Descrição:** O sistema deverá permitir selecionar o período utilizado para apresentar as informações do painel.

**Justificativa:** Permitir acompanhar a situação financeira em diferentes intervalos.

**Entradas:** Período predefinido ou intervalo personalizado.

**Processamento:** Atualizar as informações apresentadas considerando o período escolhido.

**Saídas:** Painel atualizado.

**Exceções:** Informar quando o intervalo de datas for inválido.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Selecionar períodos diferentes e verificar se os indicadores relacionados ao período são atualizados.

## MOD-09 — Relatórios

### RF-027 — Consultar relatório de receitas

**Descrição:** O sistema deverá permitir consultar informações organizadas sobre as receitas registradas.

**Justificativa:** Facilitar a análise das entradas financeiras.

**Entradas:** Período de consulta.

**Processamento:** Recuperar e organizar as receitas correspondentes ao período.

**Saídas:** Apresentação das receitas e seus valores.

**Exceções:** Informar quando não houver receitas no período.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Consultar um período com receitas registradas e conferir os valores apresentados.

### RF-028 — Consultar relatório de despesas

**Descrição:** O sistema deverá permitir consultar informações organizadas sobre as despesas registradas.

**Justificativa:** Facilitar a análise das saídas financeiras.

**Entradas:** Período de consulta.

**Processamento:** Recuperar e organizar as despesas correspondentes ao período.

**Saídas:** Apresentação das despesas e seus valores.

**Exceções:** Informar quando não houver despesas no período.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Consultar um período com despesas registradas e conferir os valores apresentados.

### RF-029 — Consultar gastos por categoria

**Descrição:** O sistema deverá permitir consultar os valores gastos em cada categoria durante um período.

**Justificativa:** Facilitar a identificação de onde os recursos financeiros estão sendo utilizados.

**Entradas:** Período de consulta.

**Processamento:** Agrupar as despesas por categoria e calcular os respectivos valores.

**Saídas:** Apresentação das categorias e seus valores correspondentes.

**Exceções:** Informar quando não houver despesas classificadas no período.

**Escopo:** Entrega A.  
**Prioridade:** Obrigatório.  
**Verificação:** Registrar despesas em categorias diferentes e verificar se os valores são agrupados corretamente.

---

# 6. Permissões e ações disponíveis

Na Entrega A, a proprietária será responsável por todas as operações disponíveis.

| Ação | Permissão |
|---|---|
| Cadastrar conta | Permitida |
| Consultar conta | Permitida |
| Editar conta | Permitida |
| Informar saldo inicial | Permitida |
| Consultar saldo | Permitida |
| Corrigir saldo | Permitida |
| Registrar receitas | Permitida |
| Registrar despesas | Permitida |
| Consultar movimentações | Permitida |
| Editar movimentações | Permitida |
| Excluir movimentações | Permitida mediante confirmação |
| Criar categorias | Permitida |
| Editar categorias | Permitida |
| Excluir categorias | Permitida conforme validações |
| Consultar reserva | Permitida |
| Ajustar reserva | Permitida |
| Transferir valores | Permitida conforme saldo disponível |
| Consultar relatórios | Permitida |

A especificação de autenticação e segurança será realizada em etapa própria.

# 7. Exceções e cenários alternativos gerais

Além das exceções descritas individualmente nos requisitos, o sistema deverá considerar os seguintes comportamentos:

### 7.1. Dados obrigatórios ausentes

O sistema deverá impedir a operação e informar quais campos precisam ser preenchidos.

### 7.2. Valores inválidos

O sistema deverá impedir registros de receitas e despesas com valores iguais a zero ou negativos.

### 7.3. Possível duplicidade

O sistema deverá identificar possíveis registros duplicados e solicitar confirmação antes de continuar.

### 7.4. Falha no salvamento

O sistema deverá informar que a operação não foi concluída e permitir uma nova tentativa, preservando, quando possível, os dados informados.

### 7.5. Ações destrutivas

O sistema deverá solicitar confirmação antes de executar operações de exclusão.

### 7.6. Saldo insuficiente

O sistema deverá impedir transferências superiores ao saldo disponível na origem.

### 7.7. Categoria associada

O sistema deverá impedir a exclusão de categorias que possuam movimentações associadas.

---

# 8. Rastreabilidade com os objetivos do produto

| Objetivo | Requisitos relacionados |
|---|---|
| OE01 — Facilitar registro e organização das movimentações | RF-001 a RF-003, RF-008 a RF-016, RF-020 a RF-024 |
| OE02 — Proporcionar visibilidade sobre saldo, despesas e compromissos | RF-004 a RF-007, RF-017 a RF-018, RF-025 a RF-029 |
| OE03 — Permitir planejamento financeiro e acompanhamento de objetivos | Parcialmente atendido pelo controle de saldo, reserva e consultas. Funcionalidades completas de metas e planejamento serão especificadas futuramente. |
| OE04 — Oferecer análises e simulações | Parcialmente atendido pelos relatórios básicos. Análises avançadas e simulações serão especificadas futuramente. |

---

# 9. Pendências para etapas posteriores

Os seguintes assuntos não serão aprofundados nesta especificação:

- Fórmula definitiva do dinheiro disponível.
- Regras completas de ajuste e conciliação de saldos.
- Tratamento de saldo negativo.
- Recuperação de movimentações excluídas.
- Histórico detalhado de alterações.
- Autenticação e segurança.
- Regras de cartões, faturas e parcelamentos.
- Despesas recorrentes e compromissos futuros.
- Notificações e calendário financeiro.
- Integração com inteligência artificial.
- Exportação e funcionamento offline.

Esses assuntos deverão ser tratados nas etapas específicas do projeto.

---

# 10. Critérios gerais de validação

O documento será considerado consistente quando:

1. Todos os requisitos possuírem identificadores únicos.
2. Cada requisito descrever um comportamento específico.
3. As entradas, o processamento e as saídas estiverem identificados.
4. As exceções relevantes estiverem documentadas.
5. Cada requisito possuir escopo e prioridade.
6. Cada requisito possuir critério de verificação.
7. Não existirem requisitos duplicados.
8. Os requisitos estiverem relacionados aos objetivos do produto.
9. As funcionalidades da Entrega A estiverem separadas das evoluções futuras.
10. As decisões documentadas não contradisserem os limites aprovados do produto.
