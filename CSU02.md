# CSU02 - Efetuar Alocação

<table>
   <tr><td><b>Identificador</b></td><td>CSU02</td></tr>
   <tr><td><b>Nome</b></td><td>Efetuar Alocação</td></tr>
   <tr><td><b>Atores</b></td><td>Administrador</td></tr>
   <tr><td><b>Sumário</b></td><td>Um administrador visualiza uma Notificação de Ausência e escala um Professor para cobri-la.</td></tr>
   <tr><td><b>Complexidade</b></td><td>Médio</td></tr>
   <tr><td><b>Regras de Negócio</b></td><td>TODO</td></tr>
   <tr><td><b>Pré-Condições</b></td><td>O administrador deve estar autenticado no sistema e deve haver pelo menos uma alocação pendente.</td></tr>
   <tr><td><b>Pós-Condições</b></td><td>Sistema atualiza alocação para "Alocação Confirmada".</td></tr>
   <tr><td><b>Pontos de Inclusão</b></td><td></td></tr>
   <tr><td><b>Pontos de Extensão</b></td><td></td></tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo Principal</b></td></tr>
   <tr><td><b>Ator</b></td><td><b>Sistema</b></td></tr>
   <tr><td>1. Administrador seleciona opção de efetuar alocação.</td><td></td></tr>
   <tr><td></td><td>2. Sistema exibe listagem de notificações pendentes.</td></tr>
   <tr><td>3. Administrador seleciona uma das notificações da lista.</td><td></td></tr>
   <tr><td></td><td>4. Sistema exibe formulário de ausência.</td></tr>
   <tr><td>5. Administrador solicita alocar professor substituto.</td><td></td></tr>
   <tr><td></td><td>6. Sistema exibe lista de professores com horários vagos na grade compatíveis com a ausência.</td></tr>
   <tr><td>7. Administrador seleciona um dos professores listados.</td><td></td></tr>
   <tr><td>8. Administrador confirma alocação.</td><td></td></tr>
   <tr><td></td><td>9. Sistema grava as alterações e atualiza a notificação de ausência para "Alocação Confirmada".</td></tr>
   <tr><td></td><td>10. O caso de uso é encerrado.</td></tr>
</tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo De Exceção - Passo 5</b></td></tr>
   <tr><td colspan="2">Condição: Não existem professores compatíveis.</td></tr>
   <tr><td><b>Ator</b></td><td><b>Sistema</b></td></tr>
   <tr><td></td><td>1. Sistema informa que não existem professores com grade disponível.</td></tr>
   <tr><td></td><td>2. Retorna ao passo 4 do Fluxo Principal.</td></tr>
</table>