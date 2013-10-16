# Casos de Uso

## Descrição dos Atores

### Funcionário
Qualquer funcionário da FCI pode se enquadrar nesta categoria. É capaz de notificar ausências de professores.

### Professor
É uma especialização de um Funcionário. Além das capacidades do funcionário, no âmbito do sistema, é capaz de aceitar ou rejeitar (e justificar, no último caso) pedidos de alocação.

### Administrador
Um administrador pode gerenciar as notificações de ausência solicitando a alocação de professores, alocando professores e cancelando aulas, além de poder extrair os relatórios disponíveis

## Casos de Uso

### CSU01 - Notificar Ausência

<table>
   <tr><td><b>Identificador</b></td><td>CSU01</td></tr>
   <tr><td><b>Nome</b></td><td>Notificar Ausência</td></tr>
   <tr><td><b>Atores</b></td><td>Funcionário</td></tr>
   <tr><td><b>Sumário</b></td><td>Um funcionário notifica que um professor se ausentará. O ator também pode ser o próprio professor.</td></tr>
   <tr><td><b>Complexidade</b></td><td>Médio</td></tr>
   <tr><td><b>Regras de Negócio</b></td><td>TODO</td></tr>
   <tr><td><b>Pré-Condições</b></td><td>O ator deve estar autenticado no sistema</td></tr>
   <tr><td><b>Pós-Condições</b></td><td>Uma nova notificação de ausência é cadastrada no sistema.</td></tr>
   <tr><td><b>Pontos de Inclusão</b></td><td></td></tr>
   <tr><td><b>Pontos de Extensão</b></td><td></td></tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo Principal</b></td></tr>
   <tr><td><b>Usuário</b></td><td><b>Sistema</b></td></tr>
   <tr><td>1. Ator clica no botão "Nova Notificação de Ausência".</td><td></td></tr>
   <tr><td></td><td>2. Sistema exibe formulário de nova notificação de ausência.</td></tr>
   <tr><td>3. Ator seleciona o professor ausente.</td><td></td></tr>
   <tr><td></td><td>4. Sistema popula grade do professor.</td></tr>
   <tr><td>5. Ator informa período(s) de ausência, o motivo e professores indicados para substituição.</td><td></td></tr>
   <tr><td>6. Ator clica em "confirmar".</td><td></td></tr>
   <tr><td></td><td>7. Sistema grava nova notificação de ausência com status "Aguardando Alocação"</td></tr>
</table>

<table>
   <tr><td colspan="2"><b>Fluxo De Exceção - Passo 6</b></td></tr>
   <tr><td colspan="2">Condição: Ator não informa um motivo.</td></tr>
   <tr><td><b>Usuário</b></td><td><b>Sistema</b></td></tr>
   <tr><td></td><td>6.1 Sistema informa ao ator que o campo é obrigatório.</td></tr>
   <tr><td></td><td>6.2 Retorna ao passo 5.</td></tr>
</table>