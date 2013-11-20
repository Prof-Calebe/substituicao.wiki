# CSU08 - Emitir Relatório

<table>
   <tr><td><b>Identificador</b></td><td>CSU08</td></tr>
   <tr><td><b>Nome</b></td><td>Emitir Relatório</td></tr>
   <tr><td><b>Atores</b></td><td>Administrador</td></tr>
   <tr><td><b>Sumário</b></td><td>Administrador seleciona o tipo de relatório que deseja para ser emitido.</td></tr>
   <tr><td><b>Complexidade</b></td><td>Baixo</td></tr>
   <tr><td><b>Regras de Negócio</b></td><td>RN03, RN08</td></tr>
   <tr><td><b>Pré-Condições</b></td><td>Os tipos de relatórios devem estar cadastrados no sistema.</td></tr>
   <tr><td><b>Pós-Condições</b></td><td>Relatórios são emitidos de acordo com o tipo selecionado.</td></tr>
   <tr><td><b>Pontos de Inclusão</b></td><td></td></tr>
   <tr><td><b>Pontos de Extensão</b></td><td></td></tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo Principal</b></td></tr>
   <tr><td><b>Usuário</b></td><td><b>Sistema</b></td></tr>
   <tr><td>1. Usuário abre a página que mostra os tipos de relatórios cadastrados.</td><td></td></tr>
   <tr><td></td><td>2. Sistema exibe a lista de relatórios cadastrados.</td></tr>
   <tr><td>3. Usuário seleciona relatório desejado.</td><td></td></tr>
   <tr><td></td><td>4. Sistema mostra confirmação do relatório selecionado.</td></tr>
   <tr><td></td><td>5. Sistema exibe o relatório selecionado.</td></tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo Alternativo - Passo 6</b></td></tr>
   <tr><td colspan="2">Condição: Usuario seleciona o tipo de relatório errado.</td></tr>
   <tr><td><b>Usuário</b></td><td><b>Sistema</b></td></tr>
   <tr><td>3.1 Usuário seleciona tipo errado de relatório</td><td></td></tr>
   <tr><td></td><td>4.  Sistema exibe o relatório.</td></tr>
   <tr><td>5. Usuário clilca no botão voltar.</td><td></td></tr>
   <tr><td></td><td>6. Sistema volta para o passo 3</td></tr>
</table>