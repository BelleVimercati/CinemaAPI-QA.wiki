# 🐛 Bug Reports

## Lista de bugs encontrados na API

### Rota `/movies`

#### Bugs da API

Esses bugs são relacionados a problemas funcionais ou de implementação na API:

1. **[Usuários não administradores conseguem criar filmes na API](https://github.com/BelleVimercati/CinemaAPI-QA/wiki/bugCT01)** - Alta
2. **[Cadastro de mais de um filme com mesmo nome](https://github.com/BelleVimercati/CinemaAPI-QA/wiki/bugCT02)** - Média
3. **[API permite a criação de filmes com campos vazios](https://github.com/BelleVimercati/CinemaAPI-QA/wiki/bugEmpty)** - Alta
4. **[Cadastro de filme com dados inválidos](https://github.com/BelleVimercati/CinemaAPI-QA/wiki/bugCT04)** - Alta
5. **[Response Body não implementado](https://github.com/BelleVimercati/CinemaAPI-QA/wiki/bugCT05)** - Alta
6. **[Inconsistência de status code entre a API e o Swagger](https://github.com/BelleVimercati/CinemaAPI-QA/wiki/bugCT14)** - Média
7. **[API permite duplicação de nomes ao atualizar filme](https://github.com/BelleVimercati/CinemaAPI-QA/wiki/bugCT17)** - Média
8. **[A API permite atualização de filme com campos vazios](https://github.com/BelleVimercati/CinemaAPI-QA/wiki/bugCT18)** - Alta

#### Bugs de Melhoria

Esses bugs estão relacionados à experiência do usuário e melhorias de consistência na API:

1. **[Mensagens de erro em inglês em uma API em português](https://github.com/BelleVimercati/CinemaAPI-QA/wiki/bugCT08)** - Baixa
2. **[Mensagens de erro em inglês em uma API em português 2](https://github.com/BelleVimercati/CinemaAPI-QA/wiki/bugCT15)** - Baixa

---

### Rota `/tickets`

#### Bugs da API

Esses bugs são relacionados a problemas funcionais ou de implementação na API:

1. **[API permite a compra de mais de um ingresso por assento](https://github.com/BelleVimercati/CinemaAPI-QA/wiki/bugCT04T)**
2. **[API permite criação sem ID do usuário](https://github.com/BelleVimercati/CinemaAPI-QA/wiki/bugCT05T)**
3. **[API permite criação de showtime com formato inválido](https://github.com/BelleVimercati/CinemaAPI-QA/wiki/bugCT06T)**
4. **[API permite criação de Id inválido](https://github.com/BelleVimercati/CinemaAPI-QA/wiki/bugIdT)**
5. **[Requisições com inválido quebram a API](https://github.com/BelleVimercati/CinemaAPI-QA/wiki/bugCT09T)**
6. **[API permite criação com campos em branco](https://github.com/BelleVimercati/CinemaAPI-QA/wiki/bugEmptyT)**
7. **[Não é possível requisitar ID de usuário via API](https://github.com/BelleVimercati/CinemaAPI-QA/wiki/bugUser)**

#### Bugs de Melhoria

Esses bugs estão relacionados à experiência do usuário e melhorias de consistência na API:

1.  **[Inconsistência na mensagem de retorno ao cadastrar assento 100](https://github.com/BelleVimercati/CinemaAPI-QA/wiki/bugCT03T)**

---

## Visão Geral dos Níveis de Bugs das rotas da API Cinema

<div style="display: flex; justify-content: space-between;">
  <img src="./assets/prioridadesbugsmovies.png" width="45%" alt="Imagem 1">
  <img src="./assets/prioridadesbugstickets.png" width="45%" alt="Imagem 2">
</div>
