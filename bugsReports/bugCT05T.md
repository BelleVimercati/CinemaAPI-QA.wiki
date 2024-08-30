# Bug Report - CT05 (tickets)

### Título: API permite criação sem ID do usuário

### Data do Relato:

30/08/2024

### Prioridade:

Alta

### Severidade:

Crítica

### Descrição:

A API permite a criação de registros sem exigir o ID do usuário, o que pode levar a problemas de rastreamento e gestão.

### Passos para Reproduzir:

- Enviar uma requisição para criar um recurso sem o ID do usuário.
- Verificar que o recurso é criado com sucesso.

### Resultado Obtido:

Sucesso na criação do recurso.

### Solução Proposta:

Implementar validação para exigir o ID do usuário na criação de recursos.

### Status:

Aberto
