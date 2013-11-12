# CSU05 - Rejeitar Alocação

<table>
   <tr><td><b>Identificador</b></td><td>CSU05</td></tr>
   <tr><td><b>Nome</b></td><td>Rejeitar Alocação</td></tr>
   <tr><td><b>Atores</b></td><td>Funcionário</td></tr>
   <tr><td><b>Sumário</b></td><td>Um Professor rejeita a alocação montada por um Administrador e justifica a sua escolha.</td></tr>
   <tr><td><b>Complexidade</b></td><td>Médio</td></tr>
   <tr><td><b>Regras de Negócio</b></td><td>RN02, RN04, RN01</td></tr>
   <tr><td><b>Pré-Condições</b></td><td>Professor substituto não estará disponível para alocação.</td></tr>
   <tr><td><b>Pós-Condições</b></td><td>Professor é rejeitado pelo sistema.</td></tr>
   <tr><td><b>Pontos de Inclusão</b></td><td></td></tr>
   <tr><td><b>Pontos de Extensão</b></td><td></td></tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo Principal</b></td></tr>
   <tr><td><b>Usuário</b></td><td><b>Sistema</b></td></tr>
   <tr><td>1. Professor clica no botão “Alocações Pendentes”;</td><td></td></tr>
   <tr><td>2. Professor visualiza a alocação sugerida e clica no botão “Rejeitar Alocação”</td><td></td></tr>
   <tr><td></td><td>3. O Sistema solicita que o professor entre com uma justificativa para a rejeição.</td></tr>
   <tr><td>4. Professor digita uma Justificativa para a rejeição;</td><td></td></tr>
   <tr><td>5. Professor clica no botão “Confirmar”;</td><td></td></tr>
   <tr><td></td><td>6. O Sistema altera o status da notificação de ausência para “Aguardando Reavaliação”, o histórico da notificação é atualizado com o novo rejeite, a notificação retorna à fila de notificações pendentes.</td></tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo Alternativo - Passo 5</b></td></tr>
   <tr><td colspan="2">Condição: Professor não informa uma justificativa.</td></tr>
   <tr><td><b>Usuário</b></td><td><b>Sistema</b></td></tr>
   <tr><td></td><td>5.1 Sistema informa que não foi colocada uma justificativa.</td></tr>
   <tr><td></td><td>5.2 Sistema retorna ao passo 4.</td></tr>
</table>