# Considerações Gerais

## Introdução

A finalidade do Plano de Teste de Mestre é reunir todas as informações necessárias para planejar e controlar o esforço de teste referente a uma iteração específica. Ele descreve a abordagem dada ao teste do software e é o plano de nível superior gerado e usado pelos gerentes para coordenar o esforço de teste. Este plano segue os padrões IEEE Std. 829-1998 for Software Test Documentation.

##Objetivo

Durante a execução de testes da aplicação ProSub, serão testados de forma abrangente todos os requisitos funcionais e não funcionais da aplicação. Ferramentas para controle de casos de testes e ciclo de vida de defeitos serão utilizadas.
 
O software HP Quality Center será a principal ferramenta utilizada, onde serão providos relatórios das atividades de testes contendo o progresso e defeitos.
 
A fase de testes disponibilizará como documentos entregáveis ao cliente:
* Plano mestre de testes;
* Relatórios de defeitos identificados no Teste de Sistema;
* Relatórios de correções referentes aos defeitos encontrados;
* Relatórios de cobertura de testes referente aos requisitos encontrados


##Estratégia de Teste

* Testes de Unidade serão desenvolvidos em conjunto com o sistema em uma abordagem test-first utilizando técnicas de Test Driven Development (TDD).
* Serão utilizados testes desenvolvidos em JUnit para todos os testes unitários.
* Testes unitários serão realizados nas camadas de Domínio e Serviços da aplicação.
* Poderão ser utilizados Mocks para simplificação e desacoplamento de testes dentro de uma mesma camada (i.e. porções da camada de domínio poderão ser "mockadas" em outros testes de domínio). Em testes de camadas superiores (e.g. Serviços) as camadas inferiores (e.g. Domínio) serão utilizados sempre concretas.
* Todos os testes envolvendo interface gráfica serão substituídos por testes de casos de uso que serão desenvolvidos utilizando JUnit (sem técnicas TDD) disparando contra a camada de serviços do sistema.
* O critério imediato de aceite de um commit é ter todos os testes unitários passando.
* Deve-se obter 95% de statement-coverage nas camadas de domínio e serviços com esta estratégia de testes. Uma exceção na camada de serviços pode ser tolerada no caso de statements não cobertos por dificuldades de executar testes com falhas sistemáticas em banco de dados.

##Itens de Teste

A listagem abaixo identifica os itens de software, de hardware e elementos de suporte do produto que foram identificados como objetivos dos testes. Esta lista representa os itens que serão testados.
Para o correto desenvolvimento dos testes do sistema deverá ser utilizado  um ambiente de teste composto por um computador com, no mínimo, as seguintes especificações:
* Hardware de no mínimo 2 Gb de RAM, processador Core 2 Duo 2.2 Ghz, simulando o ambiente de trabalho da UPM.
* Sistemas Operacionais Windows XP, Windows Vista, Windows 7 e Windows 8, visando seguir as especificações de requisitos não funcionais.
* O sistema operacional deve ter instalado  Java 6 ou superior.

##Itens a serem testados

<table> 
<tr><td>Item</td><td>Prioridade</td><td>Descrição</td></tr>
<tr><td>Validar Acesso ao Sistema</td><td>Alta</td><td>O sistema deve apenas permitir acesso dos funcionários cadastrados,  professores e administradores do sistema.</td></tr>
<tr><td>Validar Janela de Aula</td><td>Alta</td><td>Garantir que os professores devem apenas cobrir aulas em suas janelas, não permitindo cobrir aulas em outros horários.</td></tr>
<tr><td>Agenda de Professores</td><td>Alta</td><td>A alocação de professores deve ser possível em qualquer horário (Matutino, Vespertino ou Noturno), de acordo com sua grade de horários.</td></tr>
<tr><td>Cancelamento de Aulas</td><td>Média</td><td>Validar se apenas o administrador tem acesso para cancelamento de aulas.</td></tr>
<tr><td>Ausência de professor</td><td>Média</td><td>Validar se não é permitido registro de ausência do professor fora do período de aula.</td></tr>
<tr><td>Indicação de professor para suprir ausência</td><td>Média</td><td>Garantir que o sistema permite que o professor que cadastrar a ausência possa indicar professores para lhe substituir. Validar se os professores indicados conseguem visualizar as ausências para as quais foram indicados.</td></tr>
<tr><td>Cancelamento de ausência</td><td>Média</td><td>Validar se o sistema torna possível o cancelamento de uma ausência cadastrada.</td></tr>
<tr><td>Cadastro de Grades de aulas</td><td>Alta</td><td>Validar se o cadastro de grades das aulas aparece na criação ou edição de usuário somente nos casos de perfil de professor.</td></tr>
<tr><td>Validar relatórios</td><td>Alta</td><td>Validar se os relatórios estão de acordo com o padrão estabelecido pela UPM, e se seus valores estão coerentes.</td></tr>
<tr><td>Validar gerência de usuários</td><td>Alta</td><td>Verificar se os usuários podem ser criados, e se o perfil pode ser escolhido. Validar se o usuário pode ser alterado.</td></tr>
<tr><td>Realocação de professor para suprir ausência</td><td>Média</td><td>Verificar se é possível trocar o professor </td></tr>
<tr><td>Segurança de senhas</td><td>Alta</td><td>Garantir que o sistema esteja criptografando as senhas. Validar se é possível a troca de senhas, e se o sistema reconhece essa alteração.</td></tr>
<tr><td>Tempo de resposta de requisições para a aplicação</td><td>Média</td><td>Validar se o tempo de resposta da aplicação para quaisquer tipos de requisições não ultrapassa 5 segundos.</td></tr>
<tr><td>Integridade de backups</td><td>Baixa</td><td>Ao agendar backups para os dados da aplicação, garantir que os arquivos  serão salvos corretamente, e não estarão corrompidos em razão da má configuração e execução por parte da aplicação.</td></tr>
</table>

##Itens não Testados
<table>
<tr><td>Item</td><td>Prioridade</td><td>Motivo</td></tr>
<tr><td>Sistemas operacionais não suportados</td><td>Média</td><td>Não serão efetuados testes em sistemas operacionais inferiores ao Windows XP devido à probabilidade de o softare ser usado em outros sistemas operacionais ser baixa.</td></tr>
<tr><td>Desempenho de aplicação com comunicação em rede</td><td>Média</td><td>Em ambiente de testes, não será possível testar o desempenho da aplicação em caso de acesso externo à rede da UPM, devido à impossibilidade de simulação de infraestrutura semelhante a da UPM.</td></tr>
<tr><td>Disponibilidade da aplicação</td><td>Baixa</td><td>A disponibilidade da aplicação dependerá única e exclusivamente da disponibilidade da máquina em que for instalada, e de onde estiver instalado o banco de dados ou o arquivo para registro dos dados. A gestão da disponibilidade destes itens ficará sob responsabilidade da FCI.</td></tr>
<tr><td>Redundância de elétrica</td><td>Média</td><td>A redundância da elétrica é um item importante para garantir que  não ocorra indisponibilidade da aplicação. Todavia, garantir essa redundância, sua manutenção periódica e verificação é de responsabilidade do cliente.</td></tr>
<tr><td>Usabilidade</td><td>Baixa</td><td>Verificar se todas as telas seguem o mesmo padrão de posicionamento de menus, botões, textos e listas, e padrão de cores. Garantir que todos os textos estejam corretos ortograficamente.</td></tr>
<tr><td>Sistemas operacionais suportados</td><td>Alta</td><td>Garantir que o sistema opere nos sistemas operacionais Windows XP, Windows 7, Windows Vista e Windows 8.</td></tr>
</table>

##Critérios de Suspensão e Reinício

Caso não haja nenhum tipo de ambiente para testes, o teste deve ser suspenso. Neste caso, deverá ser retomado caso o ambiente seja reestabelecido.
 
Testes serão suspensos caso haja algum tipo de defeito bloqueante que impeça o progresso da execução. Neste caso, serão retomados quando possível.

##Entregáveis

* Relatórios semanais com o progresso dos testes, e suas respectivas validações.
* Documento de certificação do sistema, apresentando a cobertura dos requisitos, os testes que foram aprovados, defeitos identificados e suas respectivas correções.

##Atividades

Durante a execução de testes ocorrerá a fase de planejamento, onde serão levantados todos os casos de testes que serão responsáveis por validar cada requisito funcional e não funcional citado no Item 3. Após esta etapa, a execução de testes será efetuada baseando-se no planos de testes.
 
Estimativa para o Planejamento:
*  1 Semana
Estimativa para a Execução:
*  2 Semanas

##Responsabilidades

<table>
<tr><td>Papel</td><td>Responsabilidade</td><td>Lista de atividades</td></tr>
<tr><td>Tester Sênior</td><td>Desenvolver o Plano de testes;
Gerenciamento de Defeitos;
Gerenciamento de Correções</td><td>Criar Plano de teste;
Validar Defeitos;
Gerenciar defeitos abertos;
Gerenciar Correções associadas aos defeitos</td></tr>
<tr><td>Tester</td><td>Executar os casos de testes</td><td>Execução de testes</td></tr>
<tr><td>Desenvolvedor</td><td>Desenvolver correções</td><td>Desenvolvimentos de correções;
Aceitação de defeitos</td></tr>
</table>


##Apoio e Treinamento

Ao final da execução de testes, a equipe de testes será responsável por treinar funcionários da UPM para utilizar o sistema desenvolvido.

