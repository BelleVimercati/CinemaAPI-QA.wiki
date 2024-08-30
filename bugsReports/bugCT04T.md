# Bug Report - CT04 (tickets)

### Título: API permite a compra de mais de um ingresso por assento

### Data do Relato:

30/08/2024

### Prioridade:

Alta

### Severidade:

Crítica

### Descrição:

A API permite que mais de um ingresso seja comprado para o mesmo assento, o que pode causar problemas de overbooking.

### Passos para Reproduzir:

- Enviar uma requisição para comprar um ingresso para um assento.
- Enviar outra requisição para o mesmo assento.
- Verificar que ambos os ingressos são comprados com sucesso.

### Resultado Obtido:

Sucesso na compra de ambos os ingressos.

### Solução Proposta:

Implementar validação para evitar duplicidade de compras para o mesmo assento uma vez que isso pode causar um grande transtorno para o negócio.

### Status:

Aberto
