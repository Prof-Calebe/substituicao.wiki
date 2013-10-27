## CST07 : Efetuar Realocação - Confirmar

### Caso de Uso Relacionado
CSU03

### Ambiente
* Deve ser alterada a grade do Professor1 para não possuir aulas na 2a Feira no horário das 18:30 às 20:00
* Deve ser cadastrada uma ausência para o Professor2 na 2a Feira no horário das 18:30 às 20:00.
* Deve ser alocado o Professor3 para cobrir a ausência do Professor2.

### Procedimentos
* Efetuar login no sistema com o usuário "Administrador".
* Navegar até a funcionalidade de "Alocações Não Confirmadas".
* Verificar a existência de 1 alocação não confirmada para o Professor3.
* Selecionar a alocação existente.
* Verificar o conteúdo do formulário em Read-Only;
* Clicar em "Efetuar Realocação".
* Verificar que o Professor1 é o único capaz de assumir a ausência.
* Selecionar o Professor1.
* Clicar em "Confirmar"
* Verificar a existência de 1 alocação não confirmada para o Professor1.

### Entradas / Saídas
* Entrada: Professor Substituto = Professor1
* Saída: 1 alocação não confirmada.