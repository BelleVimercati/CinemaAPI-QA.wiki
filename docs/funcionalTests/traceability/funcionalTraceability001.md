# Matriz de rastreabilidade dos Testes Automatizados - [001] /movies

## Rota /movies

Este é um documento que visa acompanhar os testes funcionais da rota movies que foram selecionados para automatização. É de extrema importância a atualização da matriz para que toda a equipe fique ciente do que está sendo desenvolvido.

### Cobertura de Testes

Nessa Sprint a cobertura de testes Funcionais foi de aproximadamente 83,33%.

### Status

- ✅: Desenvolvido e correto
- 🕒: Aguardando desenvolvimento
- ❌: Desenvolvido apresentando erro

| ID   | Caso de teste | Descrição                                                 | Requisito relacionado        | Evidência | Status |
| ---- | ------------- | --------------------------------------------------------- | ---------------------------- | --------- | ------ |
| R001 | CT01          | Cadastro de filme com dados válidos                       | Rota de movies implementada  | -         | ✅     |
| R002 | CT02          | Cadastro de mais de um filme com mesmo nome               | Rota de movies implementada  | -         | ❌     |
| R003 | CT03          | Cadastro de filme com dados faltando                      | Rota de movies implementada  | -         | ✅     |
| R004 | CT04          | Cadastro de filme com dados inválidos                     | Rota de movies implementada  | -         | ❌     |
| R005 | CT05          | Cadastro de filme com dados válidos                       | Rota de movies implementada  | -         | ❌     |
| R006 | CT06          | Listar filmes cadastrados no sistema                      | Rota de movies implementada  | -         | ✅     |
| R007 | CT07          | Busca de filme com id válido                              | Rota de movies implementada  | -         | ✅     |
| R008 | CT08          | Busca de filme com id inválido                            | Rota de movies implementada  | -         | ✅     |
| R009 | CT09          | Busca de filme excluído                                   | Rota de movies implementada  | -         | 🕒     |
| R010 | CT10          | Excluir filme com id válido                               | Rota de movies implementada  | -         | ✅     |
| R011 | CT11          | Excluir filme com id válido                               | Rota de movies implementada  | -         | 🕒     |
| R012 | CT12          | Excluir filme com id inválido                             | Rota de movies implementada  | -         | ✅     |
| R013 | CT13          | Excluir filme que contém tickets atribuídos               | Rota de tickets implementada | -         | 🕒     |
| R014 | CT14          | Editar uma informação do filme com id válido              | Rota de movies implementada  | -         | ❌     |
| R015 | CT15          | Editar uma informação do filme com id inválido            | Rota de movies implementada  | -         | ✅     |
| R016 | CT16          | Editar uma informação do filme com id válido              | Rota de movies implementada  | -         | 🕒     |
| R017 | CT17          | Editar nome do filme com id válido, com nome já utilizado | Rota de movies implementada  | -         | ❌     |
| R018 | CT18          | Editar removendo um item do filme e deixando ele vazio    | Rota de movies implementada  | -         | ❌     |
