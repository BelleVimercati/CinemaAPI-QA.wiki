# Bug Report - (tickets)

### Título: API permite criação de ticket com ID de filme inválido

### Data do Relato:

30/08/2024

### Prioridade:

Alta

### Severidade:

Crítica

### Descrição:

A API permite a criação de tickets com id de filme inválido.

### Passos para Reproduzir:

- Enviar uma requisição para criar ticket com um id de filme inválido.
- Verificar que o ticket é criado com sucesso.

### Resultado Obtido:

Sucesso na criação do ticket.

### Solução Proposta:

Implementar a validação do Id do filme, uma vez que o ingresso aponta para qualquer lugar, é impossível fazer o controle de clientes do negócio

### Status:

Aberto
