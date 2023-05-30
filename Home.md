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

# Extensões Oficiais

## acr-regex

A extensão acr-regex realiza a verificação de expressões regulares configuráveis em cada arquivo e no título do merge.

**Exemplo:**<br>
Suponha que, em arquivos .cpp e .h, seja necessário encontrar todos os comentários "//TODO" sem uma descrição subsequente. Nesses casos, um comentário será adicionado ao merge com a mensagem "Explicar do que se trata o TODO". Além disso, para garantir um padrão consistente, todo merge deve conter o número da atividade no formato #TIPO-XXX no título. Se um merge for aberto sem esse número, um comentário será adicionado automaticamente ao merge.

## acr-logs-qt

A extensão acr-logs-qt verifica se os logs em cada arquivo estão em conformidade com o padrão configurável. Essa verificação é específica para logs que utilizam o framework Qt.

**Exemplo:**<br>
Suponha que exista um padrão definido no projeto em que todos os logs devem conter o nome da classe entre colchetes no início da linha do log, como por exemplo: "qInfo() << "[MyClass] Processando...";". Caso algum log não esteja nesse padrão, um comentário será adicionado ao merge, informando sobre o log que está fora do padrão estabelecido.

## acr-branch

A extensão acr-branch verifica se as branches source e target são equivalentes.

**Exemplo:**<br>
Suponha que seja um requisito que a branch source e a branch target tenham o mesmo nome, especialmente ao trabalhar com forks por usuários, em que o merge request é direcionado ao fork principal. Caso as branches não tenham o mesmo nome, será gerado um comentário indicando a necessidade de ajustar a branch target para que sejam equivalentes.

## acr-sonar

A extensão acr-sonar realiza a verificação de problemas de código nos arquivos, utilizando a ferramenta SonarQube.

**Exemplo:**<br>
A análise do código pode variar dependendo da linguagem e das configurações definidas no servidor SonarQube. Por exemplo, se o SonarQube identificar que um método está muito complexo, um comentário será adicionado ao merge, destacando essa questão específica apontada pela análise.

## acr-ia (implementação pendente)

A extensão acr-ia utiliza técnicas de inteligência artificial, mais especificamente processamento de texto, para identificar trechos de código que precisam de ajustes.

**Exemplo:**<br>
Supnha que em C++, sempre que um ponteiro é criado em um método e removido no próprio método, não é necessário usar um ponteiro. Através do treinamento com exemplos de códigos corretos e incorretos, o algoritmo identificará se um novo código segue esse padrão e não deve fazer uso de ponteiros. Caso seja identificada a necessidade de ajuste, um comentário será adicionado ao merge, indicando a melhor prática a ser seguida.

## acr-filename (implementação pendente)

A extensão `acr-filename` realiza a verificação do padrão de nomenclatura dos arquivos, utilizando expressões regulares.

**Exemplo:**<br>
Suponha que seja necessário que todas as classes .cpp criadas dentro dos diretórios de teste tenham obrigatoriamente o sufixo "test" no final do nome do arquivo, como por exemplo "myclasstest.cpp". Se um arquivo for entregue sem esse sufixo, um comentário será adicionado ao merge, alertando sobre a violação do padrão de nomenclatura.

## acr-uncrustify (implementação pendente)

A extensão `acr-uncrustify` verifica se a formatação do código em cada arquivo está correta, utilizando a ferramenta Uncrustify.

**Exemplo:**<br>
Com base em um arquivo de configuração específico para formatação, caso um arquivo seja alterado após a execução da formatação, será adicionado um comentário ao merge, indicando que a formatação esta incorreta.

## acr-cpp-include (implementação pendente)

A extensão `acr-cpp-include` verifica se os includes em cada arquivo são necessários, exclusivamente para a linguagem C++.

**Exemplo:**<br>
Suponha que em uma classe tenha sido adicionado o include <memory>, porém esse include não é utilizado na classe. Nesse caso, o include é considerado desnecessário. Será adicionado um comentário ao merge, informando sobre o include que pode ser removido por não ser utilizado no código.

## acr-trello (implementação pendente)

A extensão `acr-trello` verifica se determinadas condições no merge request são atendidas, utilizando o board da ferramenta Trello.

**Exemplo:**<br>
Vamos imaginar que exista um board com uma lista chamada "IN HOMOLOGATION" e todas as branches em homologação estejam associadas a essa lista. Nesse cenário, quando uma alteração é entregue em uma branch em homologação, é obrigatório que o título do merge contenha o texto "[HOMOLOGACAO]". Caso um merge seja aberto em uma branch em homologação sem o texto "[HOMOLOGACAO]" no título, será adicionado um comentário ao merge, alertando sobre a necessidade de incluir essa informação obrigatória.
