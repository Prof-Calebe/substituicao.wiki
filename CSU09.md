# CSU09 - Criar Usuário

<table>
   <tr><td><b>Identificador</b></td><td>CSU09</td></tr>
   <tr><td><b>Nome</b></td><td>Criar Usuário</td></tr>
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
   <tr><td><b>Ator</b></td><td><b>Sistema</b></td></tr>
   <tr><td>1. Administrador seleciona opção de criar novo usuário.</td><td></td></tr>
   <tr><td></td><td>2. Sistema exibe formulário de preenchimento de dados</td></tr>
   <tr><td>3. Administrador preenche o formulário e envia dados.</td><td></td></tr>
   <tr><td></td><td>4. Sistema verifica os dados e exibe a mensagem ”Usuário cadastrado com sucesso”</td></tr>
   <tr><td></td><td>5. O caso de uso é encerrado.</td></tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo exceção - Passo 3</b></td></tr>
   <tr><td colspan="2">Condição: Administrador seleciona o tipo de relatório errado.</td></tr>
   <tr><td><b>Ator</b></td><td><b>Sistema</b></td></tr>
   <tr><td></td><td>1. Sistema verifica os dados e identifica que esse usuário já foi cadastrado exibindo na tela que o usuário já existe.</td></tr>
   <tr><td></td><td>2. Sistema volta para o passo 2 do Fluxo Principal.</td></tr>

<table>
   <tr><td colspan="2"><b>Fluxo alternativo - Passo 2</b></td></tr>
   <tr><td colspan="2">Condição: Cancelamento de cadastro do usuário.</td></tr>
   <tr><td><b>Ator</b></td><td><b>Sistema</b></td></tr>
   <tr><td>1. Administrador cancela o cadastramento de um usuário.</td><td></td></tr>
   <tr><td></td><td>2. O caso de uso é encerrado.</td></tr>
</table>