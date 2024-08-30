# Bug Report - CT18

### Título: A API permite atualização de filme com campos vazios

<img src="../assets/ct18.png" width="300px">


### Data do Relato:

30/08/2024

### Prioridade:

Alta

### Severidade:

Crítica

### Descrição:

A API permite que filmes sejam atualizados com campos obrigatórios vazios.

### Passos para Reproduzir:

- Enviar uma requisição PUT para /movies/{id} com campos vazios.
- Verificar que o filme é atualizado.

### Resultado Obtido:

Sucesso 200 OK.

### Solução Proposta:

Implementar validação para campos obrigatórios fazendo a verificação de dados que os campos estão recebendo para que a API seja capaz de reconhecer quando um carácter inválido da tabela ASCII é enviado

### Status:

Aberto
