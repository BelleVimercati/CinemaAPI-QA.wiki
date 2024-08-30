# Bug Report - CT08

### Título: Mensagens de erro em inglês em uma API em português

### Data do Relato:

30/08/2024

### Prioridade:

Baixa

### Severidade:

Menor

### Descrição:

A API retorna mensagens de erro em inglês, enquanto o restante das mensagens estão em português.

### Passos para Reproduzir:

- Enviar uma requisição PUT para /movies com um Id inválido.
- Verificar o retorno da mensagem

### Resultado Obtido:

Mensagem de erro em inglês: "message":"Movie not found","error":"Not Found","statusCode":404.

### Solução Proposta:

Traduzir as mensagens de erro para português para garantir a consistência da API

### Status:

Aberto
