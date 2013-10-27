## CST10 : Aceitar Alocação

### Caso de Uso Relacionado
CSU04

### Ambiente
* Deve ser cadastrada uma ausência para o Professor2 na 2a Feira no horário das 18:30 às 20:00.
* Deve ser alocado o Professor3 para cobrir a ausência do Professor2.

### Procedimentos
* Efetuar login no sistema com o usuário "Professor3".
* Navegar até a funcionalidade de "Notificações Pendentes".
* Verificar a existência de 1 alocação não confirmada do Professor2.
* Selecionar a alocação existente.
* Verificar o conteúdo do formulário em Read-Only;
* Clicar em "Confirmar Alocação".
* Verificar a existência de 0 notificações pendentes para o Professor3.

### Entradas / Saídas
* Entrada: "Confirmar Alocação".
* Saída: 0 alocações não confirmadas.