# 1. Introdução


# O modelo de processo de negócios

A fim de que o investidor possa realizar seus casos de uso é preciso a execução de uma sequência de atividades que, em conjunto, são denominadas processo de negócio.  No caso de uso "Consultar beta de Sharpe" é preciso coletar os dados adequados das fontes, calcular o beta segundo a fórmula adequada e enviar o resultado para tela.  Gottesdiener (2001, apud Bezerra (2003, p.131)) estabelece que "as políticas, condições ou restrições que devem ser consideradas na execcução dos processos existentes em uma organização" são chamadas regras de negócio, ou seja, estas caracterizam cada uma das atividades do processo de negócio.

Os processos de negócio do e-Vidence bem como suas regras são documentados a seguir por meio de uma descrição em tabela bem como por meio do diagrama de atividades empregado nas extensões de Eriksson e Penker (2000) à  linguagem de modelagem unificada (UML).

## Processo de negócio referente ao caso de uso "Consultar Retorno Esperado de Ação"

### Modelo de processo 
O processo de negócio referente ao caso de uso em questão é composto pelas seguintes atividades:

1. Fonte de dados insere um novo dado de preço de ação no e-Vidence;

2. O preço é simultaneamente guardado em uma base de dados e enviado para cálculo do retorno;

3. O retorno calculado é guardado na base de dados e simultaneamente enviado para dispositivos ligados a internet.

O diagrama de processo mostrado a seguir representa o descrito acima:

![Processo de Negócio Consultar Retorno](https://lh5.googleusercontent.com/wC_dYdoZH2JMHdck9mx79p2BItHc6SUDRDzYwIAywwARzsrBG4nFCTrk40n8eAR0BY1N2ytMDgDgJgrkki1JTmw)


### Regras de negócio
O processo de negócio acima é realizado segundo as regras de negócio abaixo mencionadas:

1. O processo de inserção de dados pela fonte não se regula por nenhuma restrição específica.

2. O banco de dados de preços de ação está sempre disponível para recebimento de dados.

3. O retorno é calculado tick-by-tick, segundo a fórmula logarítimica.

O diagrama de atividades referente ao cálculo do retorno é mostrado a seguir:

![Diagrama de atividades cálculo do retorno](https://lh3.googleusercontent.com/EL3sy6qAVr6O4Kid6eaoEm4CW6Gm8CpgGtr8QBvumFfKFXsbgmSjwxK_Ysbu9hDsoD5J3dAhLUSI2Mk-MUVbgTU)




## Caso de uso "Consultar parâmetro Beta de Sharpe (1964)"

### Modelo de processo de negócio

### Regra de negócio





# Considerações finais


# Referências
BEZERRA, E. (2015). Pincípios de Análise e Projeto de sistema com UML, 3a. ed. Rio de Janeiro: Elsevier Editora.

ERIKSSON, h. e; PENKER, M  (2000). Business modeling with UML: business patterns at work. New York: John Wiley & Sons.

GOTTESDIENER, E. (2001). "Rules rule: business rules as requirementes". In Beyond chaos, Larry L Constantine (eds.), pp. 219-225 ACM. New York.  Disponível em [link](https://doi.org/10.1145/379391.379419).

