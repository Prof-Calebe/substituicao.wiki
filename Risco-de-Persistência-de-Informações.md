## Risco de Persistência de Informações

<table>
   <tr><td><b>Risco</b></td><td><b>Probabilidade</b></td><td><b>Impacto</b></td></tr>
   <tr><td>Risco de Software</td><td>Baixa</td><td>Alto</td></tr>
</table>

### Descrição do Risco

O software pode apresentar falhas na camada de persistência que gravem dados de forma incorreta ou causem a perda de gravações de dados relevantes no banco de dados.

### Descrição do Impacto

O sistema pode perder dados de operações executadas pelos usuários.

### Indicadores

Dados presentes no banco de dados não condizentes com as operações realizadas.

### Estratégia de Diminuição

Execução dos testes da camada de serviço em modo 100% integrado com a camada de persistência, para validar a gravação e leitura dos dados de forma correta.