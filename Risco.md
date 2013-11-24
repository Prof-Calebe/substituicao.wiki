# Risco de Software
### Objetivo do Documento

Este documento descreve os riscos conhecidos do projeto Plano de Gerenciamento de Risco, bem como o seu gerenciamento.

### Lista de Riscos Gerenciáveis
A seguir, são apresentados os riscos identificados.
* [Risco de Perda das Informações](https://github.com/Prof-Calebe/substituicao/wiki/Risco de Perda das Informações)
* [Risco de Lentidão na Aplicação](https://github.com/Prof-Calebe/substituicao/wiki/Risco de Lentidão na Aplicação)
* [Risco de Corrompimento do arquivo de Backup](https://github.com/Prof-Calebe/substituicao/wiki/Risco de Corrompimento do arquivo de Backup)
* [Risco de Indisponibilidade da Aplicação](https://github.com/Prof-Calebe/substituicao/wiki/Risco de Indisponibilidade da Aplicação)
* [Risco de Não Treinamento](https://github.com/Prof-Calebe/substituicao/wiki/Risco de Não Treinamento)
* [Risco de Declaração de Perídos) (https://github.com/Prof-Calebe/substituicao/wiki/Risco-de-Declara%C3%A7%C3%A3o-de-Per%C3%ADodos)
* [Risco de Roteamento de Interface] (https://github.com/Prof-Calebe/substituicao/wiki/Risco-de-Roteamento-de-Interface)
* [Risco de Persistência de Informações] (https://github.com/Prof-Calebe/substituicao/wiki/Risco-de-Persist%C3%AAncia-de-Informa%C3%A7%C3%B5es)

### Planejamento de Risco

Os riscos levantados devem ser analisados sempre que as informações divergirem do esperado ou então apresentarem demora maior que o usual para a sua exibição. Ao passo que todos os riscos levantados possuem alto impacto, os riscos de maior probabilidade devem ser tratados prioritariamente, pois referem-se a problemas permanentes e muito sensíveis ao sistema como um todo, não sendo apenas falhas pontuais.
 
As revisões devem ser estabelecidas por meio de testes sobre os riscos elencados. Da mesma forma que testes sobre o arquivo de Backup devem ser realizados, assim também deverá ser para testes de redundância de elétrica. Garantir que os mecanismos de contingência e diminuição para os riscos funcionem é vital para a manutenção da solução no médio e longo prazo.
 
Por fim, os relatórios envolvem justamente os resultados das atividades de teste para que ações possam ser tomadas. É através do agrupamento das informações que problemas latentes envolvendo o modo de armazenamento de Backup ou então com a disponibilidade da aplicação podem ser identificados e medidas corretivas e preventivas podem ser tomadas.

### Lista de Riscos Gerenciáveis

<table>
   <tr><td><b>Risco</b></td><td><b>Probabilidade</b></td><td><b>Impacto</b></td><td><b>Classificação</b></td></tr>
   <tr><td>Risco 01 - Perda das Informações</td><td>Alta</td><td>Alto</td><td>Infraestrutura</td></tr>
   <tr><td>Risco 02 - Lentidão na Aplicação</td><td>Alta</td><td>Alto</td><td>Infraestrutura / Software</td></tr>
   <tr><td>Risco 03 - Declaração de Períodos</td><td>Alta</td><td>Alto</td><td>Software</td></tr>
   <tr><td>Risco 04 - Corrompimento do arquivo de Backup</td><td>Baixa</td><td>Alto</td><td>Infraestrutura</td></tr>
   <tr><td>Risco 05 - Indisponibilidade da Aplicação</td><td>Média</td><td>Alto</td><td>Infraestrutura</td></tr>
   <tr><td>Risco 06 - Treinamento</td><td>Média</td><td>Alto</td><td>Equipe</td></tr>
   <tr><td>Risco 07 - Persistência de Informações</td><td>Baixa</td><td>Alto</td><td>Software</td></tr>
   <tr><td>Risco 08 - Roteamento de Interface</td><td>Baixa</td><td>Médio</td><td>Software</td></tr>
</table>

### Lista de Riscos Não Gerenciáveis

<table>
   <tr><td><b>Risco</b></td><td><b>Motivo</b></td></tr>
   <tr><td>Risco 1 - Problemas de Energia</td><td>Devido a eventos inesperados, sistema ficara totalmente fora do ar.</td></tr>
   <tr><td>Risco 2 - Notificação de ausência fora do tempo adequado por eventos temporais ou esquecimento da notificação</td><td>Não haverá tempo habil suficiente de repor uma aula via sistema, pois, deverá ter tempo suficiente de notificar o docente que irá repor a aula sistemicamente.
Eventos temporais são classificados como: enchentes, protestos, tempestades, acidentes e etc.</td></tr>
   <tr><td>Risco 3- Indisponibilidade de docentes participarem suprirem as aulas</td><td>Caracterizado como risco de docentes estarem indisponiveis de participarem ou suprirem aulas de outros professores devido a congressos inesperados, doenças ou licenças inesperadas</td></tr>
   <tr><td>Risco 4 - Falta de comunicação</td><td>Professores que foram notificados via sistema e não alocaram ou elegeram outros professores para participarem das aulas.</td></tr>
</table>