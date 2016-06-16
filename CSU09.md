# CSU09 - Criar Usuário

<table>
   <tr><td><b>Identificador</b></td><td>CSU09</td></tr>
   <tr><td><b>Nome</b></td><td>Criar Usuário</td></tr>
   <tr><td><b>Atores</b></td><td>Administrador</td></tr>
   <tr><td><b>Sumário</b></td><td>Cadastro de novos usuários no Sistema.</td></tr>
   <tr><td><b>Complexidade</b></td><td>Baixo</td></tr>
   <tr><td><b>Regras de Negócio</b></td><td>RN09</td></tr>
   <tr><td><b>Pré-Condições</b></td><td>Administrador deve estar autenticado no sistema.</td></tr>
   <tr><td><b>Pós-Condições</b></td><td>Usuário possui cadastro no sistema.</td></tr>
   <tr><td><b>Pontos de Inclusão</b></td><td></td></tr>
   <tr><td><b>Pontos de Extensão</b></td><td></td></tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo Principal</b></td></tr>
   <tr><td><b>Ator</b></td><td><b>Sistema</b></td></tr>
   <tr><td>1. Administrador inicia cadastro de novo usuário.</td><td></td></tr>
   <tr><td></td><td>2. Sistema exibe formulário de preenchimento de dados de e-mail, nome.</td></tr>
   <tr><td>3. Administrador preenche formulário e envia dados.</td><td></td></tr>
   <tr><td></td><td>4. Sistema valida os dados e exibe a mensagem ”Usuário cadastrado com sucesso”.</td></tr>
   <tr><td></td><td>5. Caso de Uso encerrado.</td></tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo de Exceção 1: Passo 4</b></td></tr>
   <tr><td colspan="2">Condição: O sistema identifica que o usuário já existe.</td></tr>
   <tr><td><b>Ator</b></td><td><b>Sistema</b></td></tr>
   <tr><td></td><td>1. Sistema identifica que o usuário já foi previamente cadastrado e mostra a mensagem "Este usuário já foi cadastrado".</td></tr>
   <tr><td></td><td>2. Voltar ao passo 3 do Fluxo Principal.</td></tr>

<table>
   <tr><td colspan="2"><b>Fluxo Alternativo 1 : Passo 3</b></td></tr>
   <tr><td colspan="2">Condição: O Administrador cancela o cadastro de um usuário.</td></tr>
   <tr><td><b>Ator</b></td><td><b>Sistema</b></td></tr>
   <tr><td>1. Administrador cancela o cadastro.</td><td></td></tr>
   <tr><td></td><td>2. Caso de Uso encerrado.</td></tr>
</table>