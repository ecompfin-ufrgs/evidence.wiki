# 1. Introdução

O e-Vidence é um sistema de produção de informações econômicas onde dados são coletados automaticamente de fontes públicas e privadas e manipulados por meio de modelos estatísticos e econômicos para produzir estimativas de parâmetros e previsões de variáveis em tempo real.  Trata-se, pois de um sistema passivo de apoio à decisão baseado em dados e modelos.

Os usuários do e-Vidence são investidores pessoas físicas e jurídicas, operadores do mercado financeiro e gestores públicos responsáveis pela elaboração de orçamentos.  No entanto, tendo em vista o emprego do processo de software OpenUP, que é iterativo e incremental, na primeira iteração de desenvolvimento, a definição do sistema focará apenas nas necessidades de investidores.

Este trabalho se constitui no documento de definição do sistema, sendo composto pelo documento de requisitos resultante da elicitação dos requisitos do usuário, que é apresentado na seção 2 e pela análise destes requisitos por meio do modelo de casos de uso apresentado na seção 3.  Ainda assim, este é um documento que evolui com o sistema e, em edições posteriores, haverá novas seções.


# 2. Documento de requisitos
Esta seção apresenta o resultado do levantamento (elicitação) dos requisitos do usuário.  No caso, o usuário padrão da primeira iteração de desenvolvimento é o investidor (pessoa física ou jurídica), o que daria ensejo para que os requisitos fossem levantados por meio de pesquisa específica com investidores no Brasil e no resto do mundo.  Ocorre que tal procedimento é por demais demorado e custoso e, tendo em vista que o e-Vidence é desenvolvido por uma equipe de especialistas no domínio do problema (isto é, economistas e estatísticos especializados em economia e finanças) que também são investidores pessoa física, seguindo do Bezerra (2014, p.47), a elicitação de requisitos se dará por meio da leitura de lvros, introspecção sobre o ambiente do investidor e dos especialistas do domínio e, em acordo com Sommervile (2011, p. 75), por etnografia.

Nesta primeira iteração, a lista de requisitos levantados é apresentada nas subseções seguintes:

## 2.1 Requisitos funcionais

1. cálculo de retornos por período e acumulados das ações da B3 para dados nas seguintes frequências:
  * tick-by-tick;

  * a cada hora

  * a cada período de operação;

  * a cada dia;

  * a cada semana;

  * a cada mês;

  * a cada trimestre, e

  * a cada ano.

2. estimativa do coeficiente beta de Sharpe (1964) para as ações negociadas na B3 para dados nas seguintes frequências:

  * tick-by-tick;

  * a cada hora

  * a cada período de operação;

  * a cada dia;

  * a cada semana;

  * a cada mês;

  * a cada trimestre, e

  * a cada ano.


3. estimativa do retorno esperado para as ações negociadas na B3 para as seguintes frequências:

  * tick-by-tick;

  * a cada hora

  * a cada período de operação;

  * a cada dia;

  * a cada semana;

  * a cada mês;

  * a cada trimestre, e

  * a cada ano.

## 2.2 Requisitos não funcionais

1. O tempo de resposta do sistema deve ser de, no máximo, 2 segundos;

2. O usuário deve clicar em, no máximo, dois links para chegar à página de retornos e à página dos betas.

3. O sistema deve conseguir se lhe dar com backpressure de dados de entrada sem apresentar mais de 1 falha por período de alta negociação na bolsa.

4. O sistema deve ser portável entre Linux e Windows.


## 2.3 Requisitos normativos

O sistema não deve conceder acesso direto aos sistemas de entrada de dados, mas apenas aos resultados das implementações.


# 3. Modelo de casos de uso do investidor

Um caso de uso é entendido como uma descrição de uma ação passível de ser realizada pelo sistema que atenda a uma necessidade de um usuário (ator).   O modelo de casos de uso descreve as funcionalidades do sistema e a interação deste com outros sistemas. Em particular, , nesta primeira iteração de desenvolvimento do sistema, será construído a seguir apenas o modelo de casos de uso de investidores.

Os atores do sistema serão, portanto:

* o investidor;
* o pipeline de dados e-Vidence Base, e
* o sistema Nelógica.


## 3.1. Caso de uso "Consultar Retorno Esperado de Ação"

### 3.1.1 Descrição 

**Identificação:** consultar retorno esperado de ação.

**Escopo:** dispositivo ligado a web.

**Descrição do propósito:** esse caso de uso permite que o investidor conhecer o retorno esperado da ação de uma empresa negociada na B3.

**Ator primário:** investidor.

**Interessados:** investidor.

**Pré-condições:** a conexão com a Internet deverá estar operacional

**Pós-condições:** a previsão do retorno da ação escolhida é mostrada na tela.

**Fluxo normal:**

1. A partir da página principal do e-Vidence, o usuário clica no link "investidor" e é direcionado para a página investidor.
2. Na página investidor, o usuário deverá clica no link para página "ação".
3. Na página ação, o investidor poderá escolher a ação que deseja acompanhar o retorno esperado.

**Fluxo alternativo:**

1. Caso o visitante não clique em nenhum link após 40 segundos, uma mensagem de alerta é exibida na tela sugerindo que ele escolha o seu perfil.

### 2.1.2 Diagrama do caso de uso "Consultar Retorno Esperado de Ação"

![DiagramaCasoUsoConsultarRetornoEsperadoAcao](https://lh3.googleusercontent.com/VY84vSbnyCi-DBciFvs15wxzCOqx4TQXLoWrsBg8yVEndbkAa2qY4zmB-n44PJPMYhzl-Z9mNZWTNYzuOiTHb6s)



## 3.2 Caso de uso "Consultar parâmetro Beta de Sharpe (1964)"

### 3.2.1 Descrição

**Identificação:** consultar o parâmetro beta de Sharpe (1964).

**Escopo:** dispositivo ligado a web.

**Descrição do propósito:** Este caso de uso permite ao usuário consultar o parâmetro beta de Sharpe (1964) da ação de uma empresa negociada na B3.

**Ator primário:** investidor.

**Interessados:** investidor.

**Pré-condições:** a conexão com a Internet deverá estar operacional.

**Pós-condições:** o gráfico do beta evoluindo ao longo do tempo é mostrado na tela.

**Fluxo normal:**

1. A partir da página principal do e-Vidence, o usuário clica no link "investidor" e é direcionado para a página investidor.
2. Na página investidor, o usuário deverá clica no link para página "ação".
3. Na página ação, o investidor poderá escolher a ação que deseja acompanhar o beta de Sharpe (1964).

**Fluxo alternativo:**

1. Caso o visitante não clique em nenhum link após 40 segundos, uma mensagem de alerta é exibida na tela sugerindo que ele escolha o seu perfil.

### 3.2.2 Diagrama do caso de uso "Consultar parâmetro Beta de Sharpe (1964)"

![DiagramaCasoUsoConsultarBetaSharpeAcao](https://lh3.googleusercontent.com/5Z-mosCmT_xQG1MsTHX9AhLfmLq2O-O-FVEolo61KlP5puHcs3RxqvFKa_A3iLVjquJLCDvML4fya1jAbp5f89y33MlWizt_upuvwSDYbj_3vU2UcQ=w1280)



# Referências

BEZERRA, Eduardo (2015).  Pincípios de Análise e Projeto de sistema com UML, 3a. ed. Rio de Janeiro: Elsevier Editora.

SHARPE, William F (1964). Capital Asset Prices: a theory of market equilibrium under conditions of risk. The Journal of Finance, 19: 425-442. 
Disponível em [link](https://doi.org/10.1111/j.1540-6261.1964.tb02865.x)

SOMMERVILLE, Ian (2011). Engenharia de Software, 9a. ed..  São Paulo: Pearson Prentice-Hall.
