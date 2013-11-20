# CSU07 - Cancelar Aulas

<table>
   <tr><td><b>Identificador</b></td><td>CSU07</td></tr>
   <tr><td><b>Nome</b></td><td>Cancelar Aulas</td></tr>
   <tr><td><b>Atores</b></td><td>Adminstrador</td></tr>
   <tr><td><b>Sumário</b></td><td>O administrador cancela as aulas referentes ao professor que irá se ausentar ou cancela as auals da faculdade inteira.</td></tr>
   <tr><td><b>Complexidade</b></td><td>Médio</td></tr>
   <tr><td><b>Regras de Negócio</b></td><td>RN01, RN03, RN05,RN06</td></tr>
   <tr><td><b>Pré-Condições</b></td><td>Professor solicita cancelar aula ou algum evento cancela todas as aulas de um determinado período</td></tr>
   <tr><td><b>Pós-Condições</b></td><td>Aula é cancelada e uma notificação gerada para professores que tiveram suas aulas canceladas</td></tr>
   <tr><td><b>Pontos de Inclusão</b></td><td></td></tr>
   <tr><td><b>Pontos de Extensão</b></td><td></td></tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo Principal</b></td></tr>
   <tr><td><b>Usuário</b></td><td><b>Sistema</b></td></tr>
   <tr><td>1. Ator clica no botão "Cancelar Aula".</td><td></td></tr>
   <tr><td></td><td>2. Sistema exibe formulário de cancelamento de aula.</td></tr>
   <tr><td>3. Ator seleciona aula do professor a ser cancelado ou cancela aula de todos os professores (caso evento)</td><td></td></tr>
   <tr><td></td><td>4. Sistema confirma se deseja realmente cancelar as aulas</td></tr>
   <tr><td>5.  Ator confirma o cancelamento da(s) aula(s)</td><td></td></tr>
   <tr><td></td><td>6. Cancelamento  da(s) aula(s) é realizado e informa professores.</td></tr>
   <tr><td></td><td>7. Grade de professores é atualizado.</td></tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo Alternativo- Passo 3 - Passo 5</b></td></tr>
   <tr><td colspan="2">Condição: Ator seleciona aula de professor errado</td></tr>
   <tr><td><b>Usuário</b></td><td><b>Sistema</b></td></tr>
   <tr><td>3.1 Ator seleciona aula de professor errado</td><td></td></tr>
   <tr><td></td><td>4.1  Sistema confirma se deseja realmente cancelar as aulas</td></tr>
   <tr><td>5.1 Professor cancela confirmação</td><td></td></tr>
   <tr><td></td><td>6.1 Retorna ao passo 3.</td></tr>
</table>