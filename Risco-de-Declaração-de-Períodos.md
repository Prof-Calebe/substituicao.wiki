## Risco de Períodos

<table>
   <tr><td><b>Risco</b></td><td><b>Probabilidade</b></td><td><b>Impacto</b></td></tr>
   <tr><td>Risco de Software</td><td>Alta</td><td>Alto</td></tr>
</table>

### Descrição do Risco

Por se tratar da regra de negócio mais complexa do sistema, sendo também executada na maior parte dos casos de uso, existe um risco real de problemas de implementação nas regras de declaração de ausências e conflitos com os calendários de outros professores.

### Descrição do Impacto

O sistema pode não identificar corretamente aulas perdidas por uma ausência ou gerar conflitos com as grades de outros professores reduzindo a eficácia do sistema.

### Indicadores

Realização de testes nas diversas camadas no sistema para validar comportamento.

### Estratégia de Diminuição

Manutenção da taxa de cobertura de testes em 100% nas camadas de domínio e serviço. Manutenção de testes automatizados para todos os casos de teste. Validação dos testes projetados para garantir que diferentes combinações de períodos de ausência e conflitos de grades estejam sendo testadas.