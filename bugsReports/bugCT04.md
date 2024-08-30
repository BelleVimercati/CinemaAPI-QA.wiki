# Bug Report - CT01

### Título: Cadastro de filme com dados inválidos

<img src="../assets/ct04.png" width="500px">

### Data do Relato:

30/08/2024

### Prioridade:

Alta

### Severidade:

Crítica

### Descrição:

A API aceita dados inválidos, como formato incorreto para campos específicos.

### Passos para Reproduzir:

- Enviar uma requisição POST para /movies com dados inválidos.
- Verificar que o filme é criado

### Resultado Obtido:

status Code 201.

### Solução Proposta:



Melhorar a validação de dados na API fazendo a verificação de dados que os campos estão recebendo para que a API seja capaz de reconhecer quando um carácter inválido da tabela ASCII é enviado neste determinado campo, uma vez que nem mesmo o formato de hora está sendo conferido.

### Status:

Aberto
