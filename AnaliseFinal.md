# Análise Final da API Cinema

A API Cinema foi analisada, documentada e testada durante uma sprint de 2 semanas, a análise geral do tester se encontra abaixo.

### 🌱 O que foi proposto pelo tester:

**Ferramentas utilizadas:**

1. Node.js
2. K6
3. API Cinema
4. VSCode
5. Git

Para mais informações de como cada ferramenta foi utilizada e como encontrar a instalação de cada uma, visite o [Readme](https://github.com/BelleVimercati/CinemaAPI-QA) do projeto.

**Testes Funcionais propostos:**

- Para o endpoint `/movies` foram propostos 18 casos de teste
- Para o endpoint `/tickets` foram propostos 20 casos de teste

**Testes de Performance Selecionados:**

1. Teste de Carga
2. Teste de Estresse
3. Teste de Escalabilidade
4. Teste de Pico
5. Teste de Concorrência
6. Teste de Fumaça (smoke)

Todos os testes selecionados foram pensados para o dia a dia de um cinema real, visando a capacidade de receber altas cargas de usuários e um número considerável de requisições em dias como estreia de filmes, promoções sazonais e garantir que numa rotina sem eventos atípicos o sistema seja capaz de suportar seu uso normal.

### 🌳 O que foi descoberto/feito:

Entre o planejamento e a execução do que foi inicialmente proposto, tivemos alguns casos onde não foi possível atingir as demandas, a análise do que foi feito e suas conclusões será feita a partir deste ponto.

**Testes Funcionais:**

1. Para o endpoint `/movies`
   Tivemos uma cobertura de testes Funcionais de aproximadamente 83,33%.
   - 11 testes que falharam
   - 3 testes que passaram
   - 4 testes aguardam implementação (por falta de tempo do tester)
2. Para o endpoint `/tickets`
   Tivemos uma cobertura de testes Funcionais de aproximadamente 61,1%.
   - 9 testes que falharam
   - 4 testes que passaram
   - 7 testes aguardam implementação por (mal funcionamento da api)

**Testes de Performance:**

- Para o endpoint `/movies`, verbos POST e GET respectivamente:

<div style="display: flex; gap: 40px;">

  <!-- Tabela POST -->

  <table style="margin-right: 20px;">
    <thead>
      <tr>
        <th>Caso de teste</th>
        <th>Tipo de teste</th>
        <th>Evidência</th>
        <th>Status</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>TP01</td>
        <td>Carga</td>
        <td><a href="../reports/ticketsTestsReports.md">Prints</a></td>
        <td>✅</td>
      </tr>
      <tr>
        <td>TP02</td>
        <td>Estresse</td>
        <td><a href="../reports/ticketsTestsReports.md">Prints</a></td>
        <td>✅</td>
      </tr>
      <tr>
        <td>TP03</td>
        <td>Escalabilidade</td>
        <td><a href="../reports/ticketsTestsReports.md">Prints</a></td>
        <td>✅</td>
      </tr>
      <tr>
        <td>TP04</td>
        <td>Pico</td>
        <td><a href="../reports/ticketsTestsReports.md">Prints</a></td>
        <td>✅</td>
      </tr>
      <tr>
        <td>TP05</td>
        <td>Capacidade</td>
        <td><a href="../reports/ticketsTestsReports.md">Prints</a></td>
        <td>❌</td>
      </tr>
    </tbody>
  </table>

  <!-- Tabela GET -->
  <table>
    <thead>
      <tr>
        <th>Caso de teste</th>
        <th>Tipo de teste</th>
        <th>Evidência</th>
        <th>Status</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>TP01</td>
        <td>Carga</td>
        <td><a href="../reports/ticketsTestsReports.md">Prints</a></td>
        <td>✅</td>
      </tr>
      <tr>
        <td>TP02</td>
        <td>Estresse</td>
        <td><a href="../reports/ticketsTestsReports.md">Prints</a></td>
        <td>❌</td>
      </tr>
      <tr>
        <td>TP03</td>
        <td>Escalabilidade</td>
        <td><a href="../reports/ticketsTestsReports.md">Prints</a></td>
        <td>✅</td>
      </tr>
      <tr>
        <td>TP04</td>
        <td>Pico</td>
        <td><a href="../reports/ticketsTestsReports.md">Prints</a></td>
        <td>❌</td>
      </tr>
      <tr>
        <td>TP05</td>
        <td>Capacidade</td>
        <td><a href="../reports/ticketsTestsReports.md">Prints</a></td>
        <td>❌</td>
      </tr>
    </tbody>
  </table>
</div>

- Para o endpoint `/tickets`, verbos POST e GET respectivamente:

<div style="display: flex; gap: 40px;">

  <!-- Tabela POST -->
  <table style="margin-right: 20px;">
    <thead>
      <tr>
        <th>Caso de teste</th>
        <th>Tipo de teste</th>
        <th>Evidência</th>
        <th>Status</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>TP01</td>
        <td>Carga</td>
        <td><a href="../reports/ticketsTestsReports.md">Prints</a></td>
        <td>✅</td>
      </tr>
      <tr>
        <td>TP02</td>
        <td>Estresse</td>
        <td><a href="../reports/ticketsTestsReports.md">Prints</a></td>
        <td>❌</td>
      </tr>
      <tr>
        <td>TP03</td>
        <td>Escalabilidade</td>
        <td><a href="../reports/ticketsTestsReports.md">Prints</a></td>
        <td>❌</td>
      </tr>
      <tr>
        <td>TP04</td>
        <td>Pico</td>
        <td><a href="../reports/ticketsTestsReports.md">Prints</a></td>
        <td>❌</td>
      </tr>
      <tr>
        <td>TP05</td>
        <td>Capacidade</td>
        <td><a href="../reports/ticketsTestsReports.md">Prints</a></td>
        <td>❌</td>
      </tr>
    </tbody>
  </table>

  <!-- Tabela GET -->
  <table>
    <thead>
      <tr>
        <th>Caso de teste</th>
        <th>Tipo de teste</th>
        <th>Evidência</th>
        <th>Status</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>TP01</td>
        <td>Carga</td>
        <td><a href="../reports/ticketsTestsReports.md">Prints</a></td>
        <td>✅</td>
      </tr>
      <tr>
        <td>TP02</td>
        <td>Estresse</td>
        <td><a href="../reports/ticketsTestsReports.md">Prints</a></td>
        <td>✅</td>
      </tr>
      <tr>
        <td>TP03</td>
        <td>Escalabilidade</td>
        <td><a href="../reports/ticketsTestsReports.md">Prints</a></td>
        <td>✅</td>
      </tr>
      <tr>
        <td>TP04</td>
        <td>Pico</td>
        <td><a href="../reports/ticketsTestsReports.md">Prints</a></td>
        <td>✅</td>
      </tr>
      <tr>
        <td>TP05</td>
        <td>Capacidade</td>
        <td><a href="../reports/ticketsTestsReports.md">Prints</a></td>
        <td>✅</td>
      </tr>
    </tbody>
  </table>

</div>

No caso do POST em `/tickets` a operação até era feita, mas não atingia os thresholds esperados.

### Gráficos de Criticidade de bugs

<div style="display: flex; gap: 40px;">
  <img src="./assets/prioridadesbugsmovies.png" width="45%" alt="Imagem 1">
  <img src="./assets/prioridadesbugstickets.png" width="45%" alt="Imagem 2">
</div>

### 🔍 Análise de problemas na API

A api apresenta problemas que podem ser considerados críticos para segurança e funcionamento adequado da rotina do negócio. Listando as mais críticas:

- Autenticação de administrador não implementada
- Conferencia dos campos JSON de registo não implementado ou parcialmente funcionando
- Retorno do ID de filmes não implementado
- CRUD de usuário não implementado

### 👋 Recomendações

Estas são algumas recomendações pessoais do tester para a resolução dos erros criticos:

1. Implementação de um sistema de autenticação robusto para o administrador, utilizando bibliotecas padrão de segurança para facilitar tokens de autenticação.
2. Implementação de validações rigorosas do lado do servidor para todos os campos JSON de entrada. Certificando que os campos obrigatórios estejam presentes e no formato esperado.
3. Modifique a rota de criação de filmes para que o ID do filme recém-criado no corpo da resposta. Adicione esse ID na resposta do endpoint para facilitar o uso pelos clientes da API.
4. Desenvolva as operações de CRUD para o gerenciamento de usuários, garantindo que cada operação esteja devidamente autenticada e autorizada. Adicione também logs de auditoria para todas as operações críticas realizadas por ou para usuários para aumentar a rastreabilidade e segurança.

### 🧭 Conclusão

Após a análise da API Cinema, observou-se que, embora tenha sido implementada uma cobertura razoável de testes funcionais e de performance, ainda existem áreas críticas que necessitam de melhorias. As falhas identificadas nos testes de carga, estresse, escalabilidade e pico apontam para limitações da API em lidar com o uso intensivo e em cenários de alto tráfego, o que é crucial para um cinema real, especialmente em dias de lançamentos ou promoções. Além disso, problemas críticos como a falta de autenticação para administradores, validações inadequadas de campos JSON, e ausência de algumas funcionalidades essenciais, como o retorno do ID de filmes e operações CRUD para usuários, indicam a necessidade de priorizar a segurança e robustez da API. A implementação das recomendações fornecidas ajudará a corrigir esses problemas e a fortalecer a API para suportar as necessidades de um ambiente de produção. O projeto deve focar em melhorar a qualidade do código e garantir que todas as rotinas críticas sejam devidamente testadas e seguras, visando um funcionamento eficiente e seguro.
