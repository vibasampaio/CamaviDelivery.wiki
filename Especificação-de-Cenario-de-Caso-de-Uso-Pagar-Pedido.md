Especificação do Cenário – Realizar o Pagamento do Pedido
<h4>Regras de Negócio Casos de Uso</h4>

|Número	 |Descrição da Regra de Negócio                                                 |
|:---:   | --- |
|RN1	 |Entregas só são feitas no raio de ação da empresa.    |

Casos de Realizar o Pagamento do Pedido – Visão Cliente
|                   |                                                                                |
|---|---|
|Identificado       |01                                                                              |
|Nome               |Realizar o Pagamento do Pedido                                                                    |
|Atores	            |Cliente (principal)                                                             |
|Sumário            |Permitir o cliente realizar o pagamento do pedido, escolhendo o meio de pagamento desejado|
|Complexidade       |média                                                                            |
|Regras de Negócio  |RN1                                                                 |
|Pré-condições	    |Informações do cadastro do cliente e do pedido realizado.                                         |
|Pós-condição	    |Informação sobre o status do pagamento.                         |
|Pontos de Inclusão |Não há                                                                          |
|Pontos de Extensão |Pagamento com cartão ou dinheiro                                                                         |

<h4>Fluxo Principal:</h4>

|Fluxo Principal|                                                                                     |
|---|---|
|Ações do Ator|	Ações do Sistema|
|1. Cliente realiza o pagamento de acordo com a opção configurada.     |2. Sistema busca as informações do cliente.                |
|          |3. Sistema exibe as informações do cadastro do cliente.|
|4. Cliente recebe o pedido.             |5.Sistema notifica a chegada do entregador.|
|6. Cliente reporta o recebimento.     |7. Sistema pede confimação do recebimento.|


<h4>Fluxos alternativos:</h4>

| |Fluxo Alternativo – Passo 2 –  Cartão cadastrado não válido |
|---|---|
|Ações do Ator              | Ações do Sistema|
|1. Cliente pode cadastrar novo cartão |2. Sistema informa que cartão selecionado não é válido.|
  

| |Fluxo Alternativo – Passo 3 - Cliente sem dinheiro  |
|---|---|
|Ações do Ator | Ações do Sistema|
|1. Cliente informa não ter dinheiro |2. Sistema informa que o pedido será cancelado|
	

Casos de Realizar o Pagamento do Pedido – Visão Entregador

|                   |                                                                                |
|---|---|
|Identificado       |02                                                                              |
|Nome               |Realizar o Pagamento do Pedido                                                                    |
|Atores	            |Entregador (Principal)                                                             |
|Sumário            |Permitir o entregador saber as informações do pedido.|
|Complexidade       |Baixa                                                                            |
|Regras de Negócio  |RN1                                                                 |
|Pré-condições	    |Informações do cadastro do cliente e do pedido realizado.                                         |
|Pós-condição	    |Informação sobre o status do pagamento.                         |
|Pontos de Inclusão |Não há                                                                          |
|Pontos de Extensão |Pagamento com cartão ou dinheiro                                                                         |

<h4>Fluxo Principal:</h4>

|Fluxo Principal|                                                                                     |
|---|---|
|Ações do Ator|	Ações do Sistema|
|1. Entregador vai até o destino.     |2. Sistema busca as informações do cliente. <br> 3. Sistema exibe as informações do cadastro do cliente           |
|3. Entregador entrega o pedido          |4.Sistema notifica que entregador chegou ao destino.|
|5. Entregador reporta a entrega.             |6.Sistema pede confimação da entrega.|

| |Fluxo Alternativo – Passo 2 – Cliente sem dinheiro  |
|---|---|
|Ações do Ator | Ações do Sistema|
|1. Entregador informa que Cliente não possui dinheiro |2. Sistema informa que o pedido deve ser devolvido.|
	
	
<br>
<hr>
<br>















