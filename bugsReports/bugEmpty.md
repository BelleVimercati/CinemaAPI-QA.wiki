# Bug Report

### Título: API permite a criação de filmes com campos vazios

### Data do Relato:

30/08/2024

### Prioridade:

Alta

### Severidade:

Crítica

### Descrição:

A API permite que filmes sejam criados com campos obrigatórios vazios que eventualmente causam conflito no banco de dados por se tratar de dados não definidos.


### Passos para Reproduzir:

- Enviar uma requisição POST para /movies com campos vazios.
- Verificar que o filme é criado.

### Resultado Obtido:

status Code 201.

### Solução Proposta:

Implementar validação para campos obrigatórios fazendo a verificação de dados que os campos estão recebendo para que a API seja capaz de reconhecer quando um carácter inválido da tabela ASCII é enviado

### Status:

Aberto
