# Bug Report - CT01

### Título: Cadastro de mais de um filme com mesmo nome

### Data do Relato:

30/08/2024

### Prioridade:

Média

### Severidade:

Moderada

### Descrição:

A API permite a criação de filmes com o mesmo nome, o que pode causar duplicidade de dados.

### Passos para Reproduzir:

- Criar um filme com um nome específico.
- Tentar criar outro filme com o mesmo nome.
- Verificar que ambos são criados.

### Resultado Obtido:

status Code 201.

### Solução Proposta:

Adicionar verificação de unicidade para o nome do filme já que foi definido na User Storie que não seria possível ter mais de um filme com mesmo nome.

### Status:

Aberto
