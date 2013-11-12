# CSU06 - Cancelar Ausência

<table>
   <tr><td><b>Identificador</b></td><td>CSU06</td></tr>
   <tr><td><b>Nome</b></td><td>Cancelar Ausência</td></tr>
   <tr><td><b>Atores</b></td><td>Funcionário</td></tr>
   <tr><td><b>Sumário</b></td><td>É possível fazer o cancelamento da ausência do professor pelo Funcionário.</td></tr>
   <tr><td><b>Complexidade</b></td><td>Médio</td></tr>
   <tr><td><b>Regras de Negócio</b></td><td>RN03, RN06</td></tr>
   <tr><td><b>Pré-Condições</b></td><td>A ausência do professor tem que estar cadastrada.</td></tr>
   <tr><td><b>Pós-Condições</b></td><td>O status da Ausência é atualizada para “Ausência Cancelada” e o histórico é atualizado.</td></tr>
   <tr><td><b>Pontos de Inclusão</b></td><td></td></tr>
   <tr><td><b>Pontos de Extensão</b></td><td></td></tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo Principal</b></td></tr>
   <tr><td><b>Usuário</b></td><td><b>Sistema</b></td></tr>
   <tr><td>1. O usuário solicita cancelamento da ausência no Sistema</td><td></td></tr>
   <tr><td></td><td>2. Sistema exibe confirmação de cancelamento de ausência.</td></tr>
   <tr><td>3. O usuário aceita confirmação de cancelamento de ausência.</td><td></td></tr>
   <tr><td></td><td>4. O sistema atualiza o histórico e o Status de Ausência</td></tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo De Alternativo - Passo 6</b></td></tr>
   <tr><td colspan="2">Condição: Usuário cancela a confirmação.</td></tr>
   <tr><td><b>Usuário</b></td><td><b>Sistema</b></td></tr>
   <tr><td>3.1 O usuário rejeita a confirmação do cancelamento.</td><td></td></tr>
   <tr><td></td><td>3.2 O sistema volta para a tela de ausência.</td></tr>
</table>