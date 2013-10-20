# Considerações Gerais

## Ambiente

Todos os testes descritos neste projeto pressupõe como configuração incial de ambiente:
* Sistema instalado. TODO: Detalhes de instalação
* Banco de Dados instalado e configurado com estrutura básica necessárias para aplicação. TODO: Detalhes.
* Banco de Dados deve possuir 5 usuários cadastrados previamente: Funcionário1 (perfil Funcionário), Professor1 (perfil Professor), Professor2 (perfil Professor), Professor3 (perfil Professor) e Administrador (perfil Administrador).
* Deve ser cadastrado, para o usuário Professor1 uma grade de horários com aulas na 2a feira seguinte à realização dos testes das 18:30 às 23:10.
* Deve ser cadastrado, para o usuário Professor2 uma grade de horários com aulas na 2a feira seguinte à realização dos testes das 18:30 às 20:00 e na 3a feira seguinte à realização dos testes das 18:30 às 23:10.
* Deve ser cadastrado, para o usuário Professor3 uma grade de horários com aulas na 2a feira seguinte à realização dos testes das 20:00 às 23:10.

# Casos de Teste

## CST01 : Notificação de Ausência - Único Horário

### Caso de Uso Relacionado
CSU01

### Ambiente
-

### Procedimentos
* Efetuar login no sistema com o usuário "Funcionário".
* Navegar até a funcionalidade de "Notificação de Ausência".
* Notificar ausência do Professor1 na próxima 2a feira, no período das 20:05 às 21:35
* Alterar o usuário logado para o usuário "Administrador".
* Navegar até a funcionalidade de "Alocações Pendentes".
* Verificar a notificação declaradas do Professor1 como única notificação pendente.

### Entradas / Saídas
* Entrada: Professor = Professor1
* Entrada: Motivo = Palestra
* Entrada: Período = Próxima 2a feira, das 20:05 às 21:35.
* Saída: 1 notificação pendente.

## CST02 : Notificação de Ausência - Dia Inteiro

### Caso de Uso Relacionado
CSU01

### Ambiente
-

### Procedimentos
* Efetuar login no sistema com o usuário "Funcionário".
* Navegar até a funcionalidade de "Notificação de Ausência".
* Notificar ausência do Professor1 na próxima 2a feira, o dia inteiro.
* Alterar o usuário logado para o usuário "Administrador".
* Navegar até a funcionalidade de "Alocações Pendentes".
* Verificar a existência de 3 notificações pendentes para o Professor1 (os 3 horários).

### Entradas / Saídas
* Entrada: Professor = Professor1
* Entrada: Motivo = Palestra
* Entrada: Período = Próxima 2a feira, todo o dia.
* Saída: 3 notificações pendentes.

## CST03 : Notificação de Ausência - Sem Motivo

### Caso de Uso Relacionado
CSU01

### Ambiente
-

### Procedimentos
* Efetuar login no sistema com o usuário "Funcionário".
* Navegar até a funcionalidade de "Notificação de Ausência".
* Notificar ausência do Professor1 na próxima 2a feira, no período das 20:05 às 21:35. Não digitar um motivo.
* Alterar o usuário logado para o usuário "Administrador".
* Navegar até a funcionalidade de "Alocações Pendentes".
* Verificar não haver notificações pendentes.

### Entradas / Saídas
* Entrada: Professor = Professor1
* Entrada: Período = Próxima 2a feira, das 20:05 às 21:35.
* Saída: 0 notificações pendentes.
