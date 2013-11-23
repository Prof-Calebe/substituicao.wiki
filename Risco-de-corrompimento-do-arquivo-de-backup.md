# Risco de corrompimento do arquivo de backup

<table>
   <tr><td><b>Risco</b></td><td><b>Probabilidade</b></td><td><b>Impacto</b></td></tr>
   <tr><td>Risco 01 - Perda das Informações</td><td>Alta</td><td>Alto</td></tr>
</table>

## Descrição do Risco

Mesmo sendo efetuado o Backup das informações do sistema por parte da DTI, existe a possibilidade de arquivos estarem corrompidos e não possibilitarem a restauração posterior.

## Descrição do Impacto

Como impacto, um estado do sistema pode ser restaurado. Com isto, a consistência do sistema com seu estado mais atual pode ser perdida.

## Indicadores

Monitorar periodicamente os arquivos de Backup bem como verificar em instâncias de teste da aplicação se estes estão funcionando conforme esperado pode auxiliar na garantia da integridade dos arquivos de Backup.

## Estratégia de Diminuição

A realização de Backups com períodos duplicados pode reduzir este problema. Realizar um backup semanal e um mensal correspondendo às últimas semanas pode tornar possível buscar as informações em um Backup maior, caso o arquivo de menor período esteja corrompido. Armazenar os arquivos de Backup em mais de um local também faz-se necessário para a diminuição das chances deste Risco.
 
Estabelecer regras para a elaboração do Backup bem como sempre realizar os procedimentos em período de baixa utilização do sistema (Madrugada), através de tarefas agendadas podem conter as situações em que a falha ocorre devido ao elevado uso da estação servidora da aplicação.
Sempre utilizar meios de armazenamento confiáveis (como discos em outros servidores destinados a storage de arquivos no lugar de mídias removíveis e, portanto, mais suscetíveis a falhas como pendrives, por exemplo) para o armazenamento dos arquivos de Backup também pode reduzir as chances dessa falha.