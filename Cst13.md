## CST013 : Rejeitar Alocação - Sem motivo

### Caso de Uso Relacionado
CSU05

### Ambiente
* Deve ser cadastrada uma ausência para o Professor1 na 2a Feira no horário das 20:00 às 23:00.
* Deve ser alocado o Professor2 para cobrir a ausência do Professor1.

### Procedimentos
* Efetuar login no sistema com o usuário "Professor2".
* Navegar até a funcionalidade de "Notificações Pendentes".
* Verificar a existência de 1 alocação não confirmada do Professor1.
* Selecionar a alocação existente.
* Clicar em "Recusar Alocação". Não escreve a justificativa.
* Verificar a existência de 0 notificações pendentes para o Professor2.
* Alterar login no sistema para "Administrador".
* Navegar até a funcionalidade de "Notificações Pendentes".
* Verificar a existência de 1 notificação pendente do Professor1.


### Entradas / Saídas
* Entrada: "Recusar Alocação".
* Saída: 0 alocações não confirmadas.
* Saída: 1 alocação pendente.
