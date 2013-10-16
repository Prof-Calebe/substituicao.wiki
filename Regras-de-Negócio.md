# Regras de Negócio

## RN01 - Janelas do Professor Substituto
Professores substitutos só podem cobrir aulas em suas janelas, ou seja, não podem existir conflitos entre a grade do professor ausente e o professor substituto.

## RN02 - Status de Notificações de Ausência
Uma notificação de ausência tramita pelos seguintes status tendo as seguintes ações possíveis: 
* "Pendente Alocação": Estado após a criação. É possível alocar um professor ou cancelar a aula.
* "Pendente Confirmação": Estado após a alocação de um professor. É possível realocar outro professor ou cancelar a aula.
* "Confirmado": Estado após um professor confirmar a alocação. Não são permitidas mudanças. <TODO> Está certo?
