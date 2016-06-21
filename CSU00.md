# CSU00 - Efetuar Login

<table>
   <tr><td><b>Identificador</b></td><td>CSU00</td></tr>
   <tr><td><b>Nome</b></td><td>Efetuar Login</td></tr>
   <tr><td><b>Atores</b></td><td>Funcionário, Administrador, Professor</td></tr>
   <tr><td><b>Sumário</b></td><td>Autenticar qualquer um dos atores, por meio de credenciais, para acesso ao sistema</td></tr>
   <tr><td><b>Complexidade</b></td><td>Médio</td></tr>
   <tr><td><b>Regras de Negócio</b></td><td>RN03 - Autenticação no Sistema</td></tr>
   <tr><td><b>Pré-Condições</b></td><td>O ator deve estar cadastrado no sistema</td></tr>
   <tr><td><b>Pós-Condições</b></td><td>Liberar acesso das funcionalidades do sistema conforme perfil do ator</td></tr>
   <tr><td><b>Pontos de Inclusão</b></td><td></td></tr>
   <tr><td><b>Pontos de Extensão</b></td><td></td></tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo Principal</b></td></tr>
   <tr><td><b>Ator</b></td><td><b>Sistema</b></td></tr>
   <tr><td></td><td>1. Sistema exibe um formulário de login, contendo a identificação do usuário e sua senha.</td></tr>
   <tr><td>2. Ator informa suas credenciais.</td><td></td></tr>
   <tr><td></td><td>3. Sistema valida as credencias do usuário.</td></tr>
   <tr><td></td><td>4. Sistema permite acesso às funcionalidades do sistema, conforme perfil do Ator autenticado.</td>
<tr><td></td><td>5. Caso de uso é encerrado</td>  </tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo De Exceção - Passo 3</b></td></tr>
   <tr><td colspan="2">Condição: Credenciais indicadas não foram validadas pelo sistema (não diferenciar os diversos tipos de erros - e.g. não cadastrados; inválidos - por questão de segurança).</td></tr>
   <tr><td><b>Usuário</b></td><td><b>Sistema</b></td></tr>
   <tr><td></td><td>1.1 Sistema mostra uma mensagem "Usuário não autenticado no sistema".</td></tr>
   <tr><td></td><td>1.2 Retorna ao passo 1 do Fluxo Principal.</td></tr>
</table>