# CSU10 - Editar Usuário

<table>
   <tr><td><b>Identificador</b></td><td>CSU10</td></tr>
   <tr><td><b>Nome</b></td><td>Edição de Usuário</td></tr>
   <tr><td><b>Atores</b></td><td>Administrador</td></tr>
   <tr><td><b>Sumário</b></td><td>Alteração no cadastro de usuário de sistemas.</td></tr>
   <tr><td><b>Complexidade</b></td><td>Médio</td></tr>
   <tr><td><b>Regras de Negócio</b></td><td>RN03, RN07, RN09</td></tr>
   <tr><td><b>Pré-Condições</b></td><td>Usuário deve estar cadastrado no sistema.</td></tr>
   <tr><td><b>Pós-Condições</b></td><td>Usuário teve suas informações editadas</td></tr>
   <tr><td><b>Pontos de Inclusão</b></td><td></td></tr>
   <tr><td><b>Pontos de Extensão</b></td><td></td></tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo Principal</b></td></tr>
   <tr><td>Ator</td><td>Sistema</td></tr>
   <tr><td>1.	Administrador clica no botão “Editar Usuário”.</td><td></td></tr>
   <tr><td></td><td>2.	Sistema exibe todos os usuários cadastrados.</td><td></td></tr>
   <tr><td>3.	Administrador seleciona o usuário a ser editado.</td><td></td></tr>
   <tr><td></td><td>4.	Sistema exibe todos os dados do usuário.</td></tr>
   <tr><td>5.	Administrador altera os dados desejados.</td><td></td></tr>
   <tr><td></td><td>6.	Sistema valida os novos dados e solicita confirmação da alteração.</td></tr>
   <tr><td>7.	Administrador confirma alteração.</td><td></td></tr>
   <tr><td></td><td>8.	Sistema salvas as novas informações e atualiza a base de dados.</td></tr>
   <tr><td></td><td>9.	Sistema exibe mensagem de “Usuário alterado com sucesso”.</td></tr>
   <tr><td></td><td>10.	Caso de Uso é encerrado.</td></tr>

</table>

<table>
   <tr><td colspan="2"><b>Fluxo alternativo - Passo 3</b></td></tr>
   <tr><td colspan="2">Condição: Administrador cancela alteração do usuário</td></tr>
   <tr><td>Ator</td><td>Sistema</td></tr>
   <tr><td>1.  Administrador cancela a edição do usuário.</td><td></td></tr>
   <tr><td></td><td>2.  Caso de Uso é encerrado. </td></tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo exceção - Passo 6</b></td></tr>
   <tr><td colspan="2">Condição: Sistema identifica que os dados são inválidos. </td></tr>
   <tr><td>Ator</td><td>Sistema</td></tr>
   <tr><td></td><td>1.  Sistema mostra os dados inválidos.</td><td></td></tr>
   <tr><td></td><td>2.  Volta ao passo 4 do Fluxo Principal.</td></tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo alternativo - Passo 7</b></td></tr>
   <tr><td colspan="2">Condição: Administrador não confirma alteração dos dados. </td></tr>
   <tr><td>Ator</td><td>Sistema</td></tr>
   <tr><td>1.  Administrador cancela o preenchimento dos dados.</td><td></td></tr>
   <tr><td></td><td>2. Sistema volta para o passo 2 do Fluxo Principal. </td></tr>
</table>