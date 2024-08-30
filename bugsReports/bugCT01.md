# Bug Report - CT01

### Título: Usuários não administradores conseguem criar filmes na API

### Data do Relato:

30/08/2024

### Prioridade:

Alta

### Severidade:

Crítica

### Descrição:

A API permite que qualquer usuário crie filmes, sem exigir que o usuário tenha privilégios de administrador.

### Passos para Reproduzir:

- Logar na API com um usuário não administrador. (Este passo está indisponível)
- Enviar uma requisição POST para /movies.
- Verificar que o filme é criado com sucesso.
- Resultado Esperado:
- Erro 403 Forbidden.

### Resultado Obtido:

status Code 201.

### Solução Proposta:

Implementar o CRUD de usuários e incluir níveis de acesso para todos os usuários.

### Status:

Aberto
