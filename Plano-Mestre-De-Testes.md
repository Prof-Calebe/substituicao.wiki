# Estratégia de Teste

* Testes de Unidade serão desenvolvidos em conjunto com o sistema em uma abordagem test-first utilizando técnicas de Test Driven Development (TDD).
* Serão utilizados testes desenvolvidos em JUnit para todos os testes unitários.
* Testes unitários serão realizados nas camadas de Domínio e Serviços da aplicação.
* Poderão ser utilizados Mocks para simplificação e desacoplamento de testes dentro de uma mesma camada (i.e. porções da camada de domínio poderão ser "mockadas" em outros testes de domínio). Em testes de camadas superiores (e.g. Serviços) as camadas inferiores (e.g. Domínio) serão utilizados sempre concretas.
* Todos os testes envolvendo interface gráfica serão substituídos por testes de casos de uso que serão desenvolvidos utilizando JUnit (sem técnicas TDD) disparando contra a camada de serviços do sistema.
* O critério imediato de aceite de um commit é ter todos os testes unitários passando.
* Deve-se obter 95% de statement-coverage nas camadas de domínio e serviços com esta estratégia de testes. Uma exceção na camada de serviços pode ser tolerada no caso de statements não cobertos por dificuldades de executar testes com falhas sistemáticas em banco de dados.