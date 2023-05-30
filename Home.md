# Sobre

A ferramenta Automatic Code Review tem como objetivo realizar a revisão automática de merge requests. Ao abrir um merge, um conjunto de validações é executado, automatizando assim o processo de code review.

Essas validações são direcionadas a pontos passíveis de automação, ou seja, podem ser verificadas por algoritmos. Abaixo, apresentaremos algumas ideias e possibilidades de regras que permitem identificar quais pontos podem ser automatizados. Essas regras serão adaptáveis às necessidades específicas do projeto e às normas estabelecidas.

Um dos pontos-chave dessa ferramenta é a flexibilidade oferecida ao usuário para implementar regras personalizadas. Dessa forma, não há limitação a regras genéricas de linguagem, possibilitando a verificação de situações específicas, seja relacionada ao produto em si ou a requisitos definidos internamente pela equipe de desenvolvimento.

Em resumo, a ferramenta permite automatizar a identificação de regras recorrentes em merge requests, evitando a necessidade de cobrança manual em pontos específicos. Por exemplo, se uma regra específica sempre surge nos merge requests, pode-se automatizar a inclusão de um comentário no próximo merge que apresentar esse detalhe. A ideia central da ferramenta é proporcionar esse tipo de automação, visando otimizar o processo de revisão de código.

# Requisitos

### GIT

- Sistema de controle de versão
- Plataforma de hospedagem de código
  - GitLab
  - GitHub
    - Implementação pendente

### Python (>= 3.9)

- Linguagem usada no desenvolvimento da ferramenta
  - Vale ressaltar que as extensões podem ser desenvolvidas em outras linguagens.

### Parâmetros

- GIT_TYPE
  - Plataforma de hospedagem de código
    - GIT_LAB ou GIT_HUB
      - Atualmente, o GitHub não possui implementação.
- GIT_URL
  - Host do serviço de hospedagem de código
- GIT_USER
  - Usuário com permissão no projeto
- GIT_TOKEN
  - Token de acesso referente ao usuário
- GIT_PROJECT
  - ID do projeto
- GIT_MERGE_REQUEST_ID
  - ID do merge request

# Author

O projeto foi criado por Kielson Zinn da Silva e atualmente é mantido por ele.

No entanto, temos o objetivo de transformar o projeto em um projeto de código aberto, permitindo que a comunidade contribua para sua manutenção e evolução.<br>
Acreditamos que ao abrir o projeto para a participação da comunidade, poderemos aproveitar a diversidade de talentos e perspectivas, garantindo um progresso contínuo e tornando-o mais robusto e versátil. Encorajamos os membros da comunidade a se envolverem, colaborarem e compartilharem suas ideias para o aprimoramento deste projeto. Juntos, podemos construir algo incrível!