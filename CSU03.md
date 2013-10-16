# CSU03 - Efetuar Realocação

<table>
   <tr><td><b>Identificador</b></td><td>CSU03</td></tr>
   <tr><td><b>Nome</b></td><td>Efetuar Realocação</td></tr>
   <tr><td><b>Atores</b></td><td>Administrador</td></tr>
   <tr><td><b>Sumário</b></td><td>Um Administrador visualiza uma Notificação de Ausência que ele já escalou um professor e efetua a troca do professor que efetuará a substituição.</td></tr>
   <tr><td><b>Complexidade</b></td><td>Médio</td></tr>
   <tr><td><b>Regras de Negócio</b></td><td>TODO</td></tr>
   <tr><td><b>Pré-Condições</b></td><td>O ator deve estar autenticado no sistema e deve haver pelo menos uma notificação de ausência "Pendente Confirmação".</td></tr>
   <tr><td><b>Pós-Condições</b></td><td>O professor substituto da notificação de ausência é atualizado no sistema.</td></tr>
   <tr><td><b>Pontos de Inclusão</b></td><td></td></tr>
   <tr><td><b>Pontos de Extensão</b></td><td></td></tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo Principal</b></td></tr>
   <tr><td><b>Usuário</b></td><td><b>Sistema</b></td></tr>
   <tr><td>1. Ator clica no botão "Alocações Não Confirmada".</td><td></td></tr>
   <tr><td></td><td>2. Sistema exibe lista de alocações com professores alocados mas não confirmados..</td></tr>
   <tr><td>3. Ator seleciona uma das notificações da lista.</td><td></td></tr>
   <tr><td></td><td>4. Sistema exibe formulário de ausência, em modo read-only.</td></tr>
   <tr><td>5. Ator clia no botão "Realocar Substituto".</td><td></td></tr>
   <tr><td></td><td>6. Sistema exibe lista de professores com horários vagos na grade compatíveis com a ausência.</td></tr>
   <tr><td>7. Ator seleciona um dos professores listados.</td><td></td></tr>
   <tr><td>8. Ator clica no botão "Confirmar".</td><td></td></tr>
   <tr><td></td><td>9. Sistema grava as alterações.</td></tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo De Exceção - Passo 5</b></td></tr>
   <tr><td colspan="2">Condição: Não existem outros professores compatíveis.</td></tr>
   <tr><td><b>Usuário</b></td><td><b>Sistema</b></td></tr>
   <tr><td></td><td>6.1 Sistema informa ao ator que não existem professores para substituição.</td></tr>
   <tr><td></td><td>6.2 Retorna ao passo 4.</td></tr>
</table>