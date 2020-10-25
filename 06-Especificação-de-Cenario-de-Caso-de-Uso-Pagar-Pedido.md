Especificação do Cenário – Realizar o Pagamento do Pedido
<h4>Regras de Negócio Casos de Uso</h4>

|Número	 |Descrição da Regra de Negócio                                                 |
|:---:   | --- |
|RN1	 |Entregas só são feitas no raio de ação da empresa.    |

Casos de Realizar o Pagamento do Pedido – Visão Cliente

|Identificador       |01 |
| --- | --- |                                                                           
|Nome               |Realizar o Pagamento do Pedido                                                                    |
|Atores	            |Cliente (principal)                                                             |
|Sumário            |Permitir o cliente realizar o pagamento do pedido, escolhendo o meio de pagamento desejado|
|Complexidade       |média                                                                            |
|Regras de Negócio  |RN1                                                                 |
|Pré-condições	    |O pedido a ser pago pelo cliente deve ser um pedido que foi realizado pelo próprio cliente.                                         |
|Pós-condição	    |São exibidos para o cliente informações sobre o status do pagamento, se ele foi concluído com sucesso ou não.                         |
|Pontos de Inclusão |Não há                                                                          |
|Pontos de Extensão |Pagamento com cartão ou dinheiro                                                                         |

<h4>Fluxo Principal:</h4>

|Fluxo Principal||
|---|---|
|Ações do Ator|	Ações do Sistema|
|1. Cliente realiza o pagamento de acordo com a opção configurada.     |2. Sistema busca as informações do cliente. <br> 3. Sistema exibe as informações do cadastro do cliente. <br> Sistema pede para o cliente informar a opção de pagamento.|
|5. Cliente informa a opção de pagamento e os dados se for cartão.            |7. Sistema valida as informações do pagamento (se for cartão se os dados estão corretos) e pede para que o cliente confirme o pagamento.|
|8. Cliente confirma o pagamento.     |9. Sistema informa que o pagamento foi realizado com sucesso.|


<h4>Fluxos alternativos: </h4>

|Fluxos alternativos  – Passo 2 –  Cartão cadastrado não válido.| |
|---|---|
|Ações do Ator              | Ações do Sistema|
|1. Cliente pode cadastrar novo cartão |2. Sistema informa que cartão selecionado não é válido.|
  

|Fluxo Alternativo – Passo 3 - Cliente sem dinheiro| |
|---|---|
|Ações do Ator | Ações do Sistema|
|1. Cliente informa não ter dinheiro |2. Sistema informa que o pedido será cancelado|
	

Casos de Realizar o Pagamento do Pedido – Visão Entregador

|Identificado       |02                                                                              |
|---|---|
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

|Fluxo Principal||                                                                              
|---|---|
|Ações do Ator|	Ações do Sistema|
|1. Entregador chega ao destino e informa a opção de pagamento que o cliente optou.   |2. Sistema busca as informações do cliente. <br> 3. Sistema exibe a informação de pagamento escolhida pelo cliente           |
|4. Entregador pede para o cliente confirmar o pagamento         |5.Sistema notifica que o pedido foi pago com sucesso.|

|Fluxo Alternativo – Passo 5 – Cliente sem dinheiro  ||
|---|---|
|Ações do Ator | Ações do Sistema|
|1. Entregador informa que Cliente não possui dinheiro |2. Sistema informa que o pedido deve ser cancelado.|

|Fluxo Alternativo – Passo 5 – Cartão inválido ou sem saldo suficiente ||
|---|---|
|Ações do Ator | Ações do Sistema|
|1. Entregador informa que o cartão é inválido ou não possui saldo suficiente. |2. Sistema informa que o pedido deve ser cancelado.|
	
	
<br>
<br>
<br>















