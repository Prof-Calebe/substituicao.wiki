## Risco de perda das informações

<table>
   <tr><td><b>Risco</b></td><td><b>Probabilidade</b></td><td><b>Impacto</b></td></tr>
   <tr><td>Risco de Perda das Informações</td><td>Alta</td><td>Alto</td></tr>
</table>

### Descrição do Risco

Uma vez que o software será instalado em uma máquina e esta alocará o Banco de Dados da aplicação, no caso de uma falha que cause perda dos dados deste equipamento, todas as informações do sistema podem ser perdidas

### Descrição do Impacto

O impacto deste risco pode chegar à total perda das informações do sistema.

### Indicadores

Monitorar o equipamento servidor da aplicação em relação à falhas de hardware é uma das formas de obter-se indicadores sobre este risco.

### Estratégia de Diminuição

Manutenção preventiva do equipamento e monitoração dos avisos do equipamento (S.M.A.R.T. ou outros).
 - Ter um banco slave que fasse um back up do banco original, contendo as informações seguras para um possível acidente. Definir de acordo com a empresa, de quanto em quanto tempo o back up deve ser efetuado.