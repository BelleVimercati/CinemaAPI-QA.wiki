# Bug Report - CT17

### Título: API permite duplicação de nomes ao atualizar filme

### Data do Relato:

30/08/2024

### Prioridade:

Média

### Severidade:

Moderada

### Descrição:

A API permite que nomes duplicados sejam criados ao atualizar filmes

### Passos para Reproduzir:

- Tentar atualizar o nome de um filme para um nome já existente.
- Verificar o status code e se o nome é duplicado.

### Resultado Obtido:

Nome duplicado criado com status code 200 OK.

### Solução Proposta:

Implementar verificação de duplicidade no update e corrigir o status code.

### Status:

Aberto
