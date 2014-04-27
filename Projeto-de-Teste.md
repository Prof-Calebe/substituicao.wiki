## Ambiente

Todos os testes descritos neste projeto pressupõem como configuração incial de ambiente:
* Sistema instalado ou execução de testes via JUnit.
* Banco de Dados instalado e configurado com estrutura básica necessárias para aplicação isto é, banco de dados MySQL instalado. O setup de banco de dados é parte da camada DataMapper do sistema.
* Banco de Dados deve possuir 5 usuários cadastrados previamente: Funcionário1 (perfil Funcionário), Professor1 (perfil Professor), Professor2 (perfil Professor), Professor3 (perfil Professor) e Administrador (perfil Administrador).
* Deve ser cadastrado, para o usuário Professor1 uma grade de horários com aulas na 2a feira seguinte à realização dos testes das 18:30 às 23:10.
* Deve ser cadastrado, para o usuário Professor2 uma grade de horários com aulas na 2a feira seguinte à realização dos testes das 18:30 às 20:00 e na 3a feira seguinte à realização dos testes das 18:30 às 23:10.
* Deve ser cadastrado, para o usuário Professor3 uma grade de horários com aulas na 2a feira seguinte à realização dos testes das 20:00 às 23:10.

# Casos de Teste
* [CST01 : Notificação de Ausência - Único Horário](https://github.com/Prof-Calebe/substituicao/wiki/CST01)
* [CST02 : Notificação de Ausência - Dia Inteiro](https://github.com/Prof-Calebe/substituicao/wiki/CST02)
* [CST03 : Notificação de Ausência - Sem Motivo](https://github.com/Prof-Calebe/substituicao/wiki/CST03)
* [CST04 : Efetuar Alocação - Confirmar](https://github.com/Prof-Calebe/substituicao/wiki/CST04)
* [CST05 : Efetuar Alocação - Cancelar](https://github.com/Prof-Calebe/substituicao/wiki/CST05)
* [CST06 : Efetuar Alocação - Sem Professores Disponíveis](https://github.com/Prof-Calebe/substituicao/wiki/CST06)
* [CST07 : Efetuar Realocação - Confirmar](https://github.com/Prof-Calebe/substituicao/wiki/CST07)
* [CST08 : Efetuar Realocação - Cancelar](https://github.com/Prof-Calebe/substituicao/wiki/CST08)
* [CST09 : Efetuar Realocação - Sem Professores Disponíveis](https://github.com/Prof-Calebe/substituicao/wiki/CST09)
* [CST10 : Aceitar Alocação](https://github.com/Prof-Calebe/substituicao/wiki/CST10)
* [CST11 : Rejeitar Alocação](https://github.com/Prof-Calebe/substituicao/wiki/CST11)
* [CST12 : Rejeitar Alocação - Confirmar](https://github.com/Prof-Calebe/substituicao/wiki/CST12)
* [CST13 : Rejeitar Alocação - Sem motivo](https://github.com/Prof-Calebe/substituicao/wiki/CST13)
* [CST14 : Cancelar Ausência - Confirma](https://github.com/Prof-Calebe/substituicao/wiki/CST14)
* [CST15 : Cancelar Ausência - Cancela](https://github.com/Prof-Calebe/substituicao/wiki/CST15)
* [CST16 : Cancelar Aulas - Confirma](https://github.com/Prof-Calebe/substituicao/wiki/CST16)
* [CST17 : Cancelar Aulas - Cancela](https://github.com/Prof-Calebe/substituicao/wiki/CST17)
* [CST18 : Emitir Relatório - Confirma](https://github.com/Prof-Calebe/substituicao/wiki/CST18)
* [CST19 : Emitir Relatório - Relatório Errado](https://github.com/Prof-Calebe/substituicao/wiki/CST19)
* [CST20 : Criação de Usuários - Confirma](https://github.com/Prof-Calebe/substituicao/wiki/CST20)
* [CST21 : Criação de Usuários - Usuário já criado](https://github.com/Prof-Calebe/substituicao/wiki/CST21)
* [CST22 : Criação de Usuários - Cancela](https://github.com/Prof-Calebe/substituicao/wiki/CST22)
* [CST23 : Edição de Usuário - Comfirma](https://github.com/Prof-Calebe/substituicao/wiki/CST23)
* [CST24 : Edição de Usuário - Cancela](https://github.com/Prof-Calebe/substituicao/wiki/CST24)
