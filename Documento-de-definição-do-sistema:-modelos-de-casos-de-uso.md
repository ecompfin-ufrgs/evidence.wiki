Trata-se de um sistema de produção de informações econômicas onde dados são coletados automaticamente de fontes públicas e privadas e manipulados por meio de modelos estatísticos e econômicos para produzir estimativas de parâmetros e previsões de variáveis em tempo real.  Trata-se, pois de um sistema passivo de apoio à decisão baseado em dados e modelos.

Os usuários que são foco inicial do e-Vidence são investidores pessoas físicas e jurídicas, operadores do mercado financeiro e gestores públicos responsáveis pela elaboração de orçamentos.  No entanto, inicialmente, a definição do sistema se dará por meio do modelo de casos de uso de investidores pessoas física, onde um caso de uso é entendido como uma descrição de uma ação passível de ser realizada pelo sistema que atenda a uma necessidade de um usuário (ator).  O modelo de casos de uso descreve as funcionalidades do sistema e a interação deste com outros sistemas.  Esta é a tarefa realizada a seguir.  Inicialmente, porém, note que, como dissemos anteriormente, nesta primeira iteração de desenvolvimento do sistema, o e-Vidence será focado em atender às necessidades de um investidor.  Os atores do sistema serão, portanto:

* o investidor;
* o sistema e-Vidence Base, e
* o sistema Nelógica.

# 1. Modelo de casos de uso do investidor

## 1.1. Caso de uso "Consultar Retorno Esperado de Ação"

### 1.1.1 Descrição 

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

### 1.1.2 Diagrama do caso de uso "Consultar Retorno Esperado de Ação"

![DiagramaCasoUsoConsultarRetornoEsperadoAcao](https://lh3.googleusercontent.com/VY84vSbnyCi-DBciFvs15wxzCOqx4TQXLoWrsBg8yVEndbkAa2qY4zmB-n44PJPMYhzl-Z9mNZWTNYzuOiTHb6s)



## 1.2 Caso de uso "Consultar parâmetro Beta de Sharpe (1964)"

### 1.2.1 Descrição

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

### 1.2.2 Diagrama do caso de uso "Consultar parâmetro Beta de Sharpe (1964)"

![DiagramaCasoUsoConsultarBetaSharpeAcao](https://lh3.googleusercontent.com/5Z-mosCmT_xQG1MsTHX9AhLfmLq2O-O-FVEolo61KlP5puHcs3RxqvFKa_A3iLVjquJLCDvML4fya1jAbp5f89y33MlWizt_upuvwSDYbj_3vU2UcQ=w1280)




