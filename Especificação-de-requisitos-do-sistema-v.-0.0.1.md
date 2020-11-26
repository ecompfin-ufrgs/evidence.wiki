# 1. Introdução

Este documento apresenta a especificação dos requisitos do sistema por meio do modelo de processo de negócio e das regras de negócio a ele associadas.  O modelo de processo de negócio apresenta em grandes linhas a dinâmica de atuação do sistema, representado graficamente pelo diagrama de processo com a regra de negócio de cada atividade detalhada com o auxílio do diagrama de atividades.

A próxima seção apresenta o modelo de processo de negócio e a seção 3 tece considerações finais.

# 2. O modelo de processo de negócios

A fim de que o investidor possa realizar seus casos de uso é preciso a execução de uma sequência de atividades que, em conjunto, são denominadas processo de negócio.  No caso de uso "Consultar beta de Sharpe" é preciso coletar os dados adequados das fontes, calcular o beta segundo a fórmula adequada e enviar o resultado para tela.  Gottesdiener (2001, apud Bezerra (2003, p.131)) estabelece que "as políticas, condições ou restrições que devem ser consideradas na execcução dos processos existentes em uma organização" são chamadas regras de negócio, ou seja, estas caracterizam cada uma das atividades do processo de negócio.

Os processos de negócio do e-Vidence bem como suas regras são documentados a seguir por meio de uma descrição em tabela bem como por meio do diagrama de atividades empregado nas extensões de Eriksson e Penker (2000) à  linguagem de modelagem unificada (UML).

## 2.1 Processo de negócio referente ao caso de uso "Consultar Retorno Esperado de Ação"

### 2.1.1. Modelo de processo 
O processo de negócio referente ao caso de uso em questão é composto pelas seguintes atividades:

1. Fonte de dados insere um novo dado de preço de ação no e-Vidence;

2. O preço é simultaneamente guardado em uma base de dados e enviado para cálculo do retorno;

3. O retorno calculado é guardado na base de dados e simultaneamente enviado para Web.




### 2.1.2. Regras de negócio
O processo de negócio acima é realizado segundo as regras de negócio abaixo mencionadas:

1. O processo de inserção de dados pela fonte não se regula por nenhuma restrição específica.

2. O banco de dados de preços de ação está sempre disponível para recebimento de dados.

3. O retorno é calculado tick-by-tick, segundo a fórmula logarítimica.

O diagrama de atividades referente ao cálculo do retorno é mostrado a seguir:

![Diagrama de atividades cálculo do retorno](https://lh5.googleusercontent.com/wC_dYdoZH2JMHdck9mx79p2BItHc6SUDRDzYwIAywwARzsrBG4nFCTrk40n8eAR0BY1N2ytMDgDgJgrkki1JTmw)




## 2.2. Processo de negócio referente ao caso de uso "Consultar parâmetro Beta de Sharpe (1964)"

### 2.2.1. Modelo de processo 
O processo de negócio referente ao caso de uso em questão é composto pelas seguintes atividades:

1. Fonte de dados insere um novo dado de preço de ação no e-Vidence;

2. O preço é simultaneamente guardado em uma base de dados e enviado para cálculo do beta de Sharpe;

3. O beta é guardado na base de dados e simultaneamente enviado para web.



### 2.2.2. Regra de negócio
O processo de negócio acima é realizado segundo as regras de negócio abaixo mencionadas:

1. O processo de inserção de dados pela fonte não se regula por nenhuma restrição específica.

2. Os bancos de dados estão sempre disponíveis para recebimento de dados.

3. O beta é calculado para uma amostra de 1260 observações tick-by-tick pelo estimador de mínimos quadrados ordinários na regressão linear simples entre o excesso de retorno da ação em relação ao CDI e o excesso de retorno do índice IBOVESPA em relação ao CDI é calculado tick-by-tick, segundo a fórmula logarítimica.  O número de observações se justifica para tornar a amostra compatível com a forma tradicional de cálculo com 1260 dados diários.



O diagrama de atividades referente ao cálculo do beta é mostrado a seguir:

![Diagrama de atividades cálculo do beta](https://lh4.googleusercontent.com/sCZhIqfnjVSvvfulSKQW8rsbxn_RaVSBeEUqtwPscBS1cyYTuEV_joi59_WpDUrMYBMcRkJWIFWP0yARnTB9FYivGHvbhrpyDbZKrnsGo0cBQOvojAM=w1280)




## 2.3. Diagrama de processo de negócio

Abaixo apresentamos o diagrama de processo de negócio com ambos os processos mencionados.


![Diagrama de processo de negócio eVidence](https://lh3.googleusercontent.com/IUxAtfBMDfGfNUy5ChMGKxMgz3kYkXGHiuAR5bI1-u_pZqhkXmnKOSfXXhzWLz8JtKPBVkSYcIIB3UeTjmuI3biuqmsgca7RKjaN3iLfpqY1eQGBC58=w1280)


# 3. Considerações finais

Este documento especificou os requisitos do sistema e-Vidence, apresentando os dois processos de negócios e suas respectivas regras na versão 0.0.1 do sistema.  Não obstante, a generalização para mais processos de negócio é direta.

A arquitetura básica suposta aqui foca em simplicidade, incluindo apenas um servidor web, porém a inclusão de múltiplos servidores de modo a paralelizar por completo o envio da informação aos clientes e consequente melhora de desempenho é simples.  Tal procedimento melhora o desempenho também por reduzir as operações de entrada e saída com gravação em banco de dados ao disponibilizar o resultado dos processos diretamente ao cliente.  Este é o caminho natural de desenvolvimento de versões futuras do sistema a depender da demanda dos serviços do e-Vidence.

# Referências
BEZERRA, E. (2015). Pincípios de Análise e Projeto de sistema com UML, 3a. ed. Rio de Janeiro: Elsevier Editora.

ERIKSSON, h. e; PENKER, M  (2000). Business modeling with UML: business patterns at work. New York: John Wiley & Sons.

GOTTESDIENER, E. (2001). "Rules rule: business rules as requirementes". In Beyond chaos, Larry L Constantine (eds.), pp. 219-225 ACM. New York.  Disponível em [link](https://doi.org/10.1145/379391.379419).

