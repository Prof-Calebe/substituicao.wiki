# CSU10 - Edição de Usuário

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
   <tr><td><b>Usuário</b></td><td><b>Sistema</b></td></tr>
   <tr><td>1. Usuário clica no botão “Editar Usuário”.</td><td></td></tr>
   <tr><td></td><td>2. Sistema exibe todos os usuários.</td></tr>
   <tr><td>3. Usuário seleciona o usuário a ser editado.</td><td></td></tr>
   <tr><td></td><td>4. Sistema exibe os dados do usuário.</td></tr>
   <tr><td>5. Usuário altera os dados desejados.</td><td></td></tr>
   <tr><td></td><td>6. Sistema solicita a confirmação da alteração do usuário.</td></tr>
   <tr><td>7. Usuário confirma alteração.</td><td></td></tr>
   <tr><td></td><td>8.0 Sistema salva as novas informações e atualiza base de dados.</td></tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo alternativo - Passo 4</b></td></tr>
   <tr><td colspan="2">Condição: Usuário cancela alteração de usuário.</td></tr>
   <tr><td><b>Usuário</b></td><td><b>Sistema</b></td></tr>
   <tr><td>5.1 Usuário cancela o preenchimento dos dados.</td><td></td></tr>
   <tr><td></td><td>6.1 Sistema volta para o passo 1.</td></tr>
</table>