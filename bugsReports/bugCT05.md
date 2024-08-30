# Bug Report 

### Título: Response Body não implementado

### Data do Relato:

30/08/2024

### Prioridade:

Alta

### Severidade:

Crítica

### Descrição:

A API não possui campo de response body trazendo informações da requisição POST que foi criada, nem mesmo o ID do filme é retornado.

### Passos para Reproduzir:

- Enviar uma requisição POST para /movies.
- Verificar que o filme é criado
- Conferir se o ID é retornado

### Resultado Obtido:

Corpo da resposta ausente.

### Solução Proposta:

Incluir o response body nos verbos http retornando pelo menos o ID do filme que foi criado uma vez que a User Storie prevê essa funcionalidade.

### Status:

Aberto
