## CST04 : Efetuar Alocação - Confirmar

### Caso de Uso Relacionado
CSU02

### Ambiente
* Deve ser cadastrada uma ausência para o Professor2 na 2a Feira no horário das 18:30 às 20:00.

### Procedimentos
* Efetuar login no sistema com o usuário "Administrador".
* Navegar até a funcionalidade de "Alocações Pendentes".
* Verificar a existência de 1 notificação pendente para o Professor2.
* Selecionar a notificação existente.
* Verificar o conteúdo do formulário em Read-Only;
* Clicar em "Efetuar Alocação".
* Verificar que o Professor3 é o único capaz de assumir a ausência.
* Selecionar o Professor3.
* Clicar em "Confirmar"
* Verificar que não existem mais alocações pendentes.

### Entradas / Saídas
* Entrada: Professor Substituto = Professor3
* Saída: 0 notificações pendentes.