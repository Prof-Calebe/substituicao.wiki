# CSU01 - Notificar Ausência

<table>
   <tr><td><b>Identificador</b></td><td>CSU01</td></tr>
   <tr><td><b>Nome</b></td><td>Notificar Ausência</td></tr>
   <tr><td><b>Atores</b></td><td>Funcionário</td></tr>
   <tr><td><b>Sumário</b></td><td>Um funcionário notifica que um professor se ausentará. O ator também pode ser o próprio professor.</td></tr>
   <tr><td><b>Complexidade</b></td><td>Médio</td></tr>
   <tr><td><b>Regras de Negócio</b></td><td>TODO</td></tr>
   <tr><td><b>Pré-Condições</b></td><td>O funcionário deve estar autenticado no sistema</td></tr>
   <tr><td><b>Pós-Condições</b></td><td>Uma nova notificação de ausência é cadastrada no sistema.</td></tr>
   <tr><td><b>Pontos de Inclusão</b></td><td></td></tr>
   <tr><td><b>Pontos de Extensão</b></td><td></td></tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo Principal</b></td></tr>
   <tr><td><b>Ator</b></td><td><b>Sistema</b></td></tr>
   <tr><td>1. Funcionário seleciona a opção de notificar ausência.</td><td></td></tr>
   <tr><td></td><td>2. Sistema exibe formulário de nova notificação de ausência.</td></tr>
   <tr><td>3. Funcionário seleciona o professor ausente.</td><td></td></tr>
   <tr><td></td><td>4. Sistema popula grade do professor.</td></tr>
   <tr><td>5. Ator informa período(s) de ausência, o motivo e professores indicados para substituição.</td><td></td></tr>
   <tr><td>6. Funcionário confirma envio de seu formulário.</td><td></td></tr>
   <tr><td></td><td>7. Sistema grava nova notificação de ausência com status "Aguardando Alocação".</td></tr>
   <tr><td></td><td>8. O caso de uso é encerrado</td></tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo De Exceção - Passo 6</b></td></tr>
   <tr><td colspan="2">Condição: Funcionário não informa um motivo.</td></tr>
   <tr><td><b>Ator</b></td><td><b>Sistema</b></td></tr>
   <tr><td></td><td>1. Sistema informa ao funcionário que o campo é obrigatório.</td></tr>
   <tr><td></td><td>2. Retorna ao passo 5 do Fluxo Principal.</td></tr>
</table>