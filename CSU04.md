# CSU04 - Eleger para Alocação

<table>
   <tr><td><b>Identificador</b></td><td>CSU04</td></tr>
   <tr><td><b>Nome</b></td><td>Eleger para Alocação</td></tr>
   <tr><td><b>Atores</b></td><td>Professor e Administrador</td></tr>
   <tr><td><b>Sumário</b></td><td>Um professor se elege para suprir uma ausência.</td></tr>
   <tr><td><b>Complexidade</b></td><td>Médio</td></tr>
   <tr><td><b>Regras de Negócio</b></td><td></td></tr>
   <tr><td><b>Pré-Condições</b></td><td>O ator deve estar autenticado no sistema e deve haver pelo menos uma alocação pendente para a qual o ator foi indicado para substituição.</td></tr>
   <tr><td><b>Pós-Condições</b></td><td>Sistema atualiza alocação para "Alocação Confirmada".</td></tr>
   <tr><td><b>Pontos de Inclusão</b></td><td></td></tr>
   <tr><td><b>Pontos de Extensão</b></td><td></td></tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo Principal</b></td></tr>
   <tr><td><b>Usuário</b></td><td><b>Sistema</b></td></tr>
   <tr><td>1. Ator clica no botão "Notificações Pendentes".</td><td></td></tr>
   <tr><td></td><td>2. Sistema exibe listagem de notificações pendentes para as quais o ator foi indicado.</td></tr>
   <tr><td>3. Ator seleciona uma das notificações da lista.</td><td></td></tr>
   <tr><td></td><td>4. Sistema exibe formulário de ausência, em modo read-only.</td></tr>
   <tr><td>5. Ator clica no botão "Aceitar Substituição".</td><td></td></tr>
   <tr><td></td><td>6. Sistema grava as alterações e atualiza a notificação de ausência para "Alocação Confirmada".</td></tr>
</tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo De Exceção - Passo 5</b></td></tr>
   <tr><td colspan="2">Condição: Ator clica no botão "Cancelar".</td></tr>
   <tr><td><b>Usuário</b></td><td><b>Sistema</b></td></tr>
   <tr><td></td><td>5.1 Fim do Caso de Uso.</td></tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo De Exceção - Passo 5</b></td></tr>
   <tr><td colspan="2">Condição: Ator clica no botão "Rejeitar Substituição".</td></tr>
   <tr><td><b>Usuário</b></td><td><b>Sistema</b></td></tr>
   <tr><td></td><td>5.1 Sistema retorna a alocação para "Alocação Pendente".</td></tr>
</table>