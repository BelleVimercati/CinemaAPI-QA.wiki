# Bug Report - (tickets)

### Título: API permite criação com campos em branco

### Data do Relato:

30/08/2024

### Prioridade:

Alta 

### Severidade:

Crítica

### Descrição:

A API permite a criação de registros com campos obrigatórios em branco.

### Passos para Reproduzir:

- Enviar uma requisição para criar um recurso com campos em branco.
- Verificar que o recurso é criado com sucesso.

### Resultado Obtido:

Sucesso na criação do recurso.

### Solução Proposta:

Implementar validação para campos obrigatórios fazendo a verificação de dados que os campos estão recebendo para que a API seja capaz de reconhecer quando um carácter inválido da tabela ASCII é enviado

### Status:

Aberto
