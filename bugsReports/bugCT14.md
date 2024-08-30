# Bug Report - CT14

### Título: Inconsistência de status code entre a API e o Swagger

### Data do Relato:

30/08/2024

### Prioridade:

Média

### Severidade:

Moderada

### Descrição:

A documentação Swagger da API menciona status code 201 para criação de recursos, mas a API retorna 200.

### Passos para Reproduzir:

- Enviar uma requisição PUT para /movies com um Id válido.
- Verificar o retorno da mensagem

### Resultado Obtido:

Status code 200 OK.

### Solução Proposta:

Alinhar a documentação Swagger com a API ou corrigir a API para retornar 201.

### Status:

Aberto
