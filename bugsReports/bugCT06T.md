# Bug Report - CT06 (tickets)

### Título: API permite criação de showtime com formato inválido

### Data do Relato:

30/08/2024

### Prioridade:

Alta

### Severidade:

Crítica

### Descrição:

A API permite a criação de horários de exibição (showtime) com formato inválido e ID inválido.

### Passos para Reproduzir:

- Enviar uma requisição para criar ticket com um showtime com formato inválido.
- Verificar que ambos os showtimes são criados com sucesso.

### Resultado Obtido:

Sucesso na criação do ticket.

### Solução Proposta:

Implementar validação para o formato de showtime, que hoje não confere nem mesmo se o formato enviado é uma data e hora, talvez um regex seja uma boa opção.

### Status:

Aberto
