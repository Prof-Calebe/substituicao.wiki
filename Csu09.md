# CSU09 - Criação de Usuários

<table>
   <tr><td><b>Identificador</b></td><td>CSU09</td></tr>
   <tr><td><b>Nome</b></td><td>Criação de Usuários</td></tr>
   <tr><td><b>Atores</b></td><td>Administrador</td></tr>
   <tr><td><b>Sumário</b></td><td>Cadastro de novos usuários no Sistema.</td></tr>
   <tr><td><b>Complexidade</b></td><td>Baixo</td></tr>
   <tr><td><b>Regras de Negócio</b></td><td>RN09</td></tr>
   <tr><td><b>Pré-Condições</b></td><td>Usuário não pode estar cadastrado no sistema.</td></tr>
   <tr><td><b>Pós-Condições</b></td><td>Usuario possui cadastro no sistema.</td></tr>
   <tr><td><b>Pontos de Inclusão</b></td><td></td></tr>
   <tr><td><b>Pontos de Extensão</b></td><td></td></tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo Principal</b></td></tr>
   <tr><td><b>Usuário</b></td><td><b>Sistema</b></td></tr>
   <tr><td>1. Usuário clica no botão “criar novo usuário”</td><td></td></tr>
   <tr><td></td><td>2. Sistema exibe formulário de preenchimento de dados</td></tr>
   <tr><td>3. Usuário preenche o formulário e clica e avançar.</td><td></td></tr>
   <tr><td></td><td>4. Sistema verifica os dados e exibe a mensagem ”Usuário cadastrado com sucesso””</td></tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo exceção - Passo 3</b></td></tr>
   <tr><td colspan="2">Condição: Usuário seleciona o tipo de relatório errado.</td></tr>
   <tr><td><b>Usuário</b></td><td><b>Sistema</b></td></tr>
   <tr><td></td><td>4.1 Sistema verifica os dados e identifica que esse usuário já foi cadastrado exibindo na tela que o usuário já existe.</td></tr>
   <tr><td></td><td>5.1 Sistema volta para o passo 2</td></tr>

<table>
   <tr><td colspan="2"><b>Fluxo alternativo - Passo 2</b></td></tr>
   <tr><td colspan="2">Condição: Usuário cancela o cadastramento de usuário.</td></tr>
   <tr><td><b>Usuário</b></td><td><b>Sistema</b></td></tr>
   <tr><td>3.2 Usuário cancela o cadastramento do usuário.</td><td></td></tr>
   <tr><td></td><td>4.2 Sistema volta para o passo 1.</td></tr>
</table>