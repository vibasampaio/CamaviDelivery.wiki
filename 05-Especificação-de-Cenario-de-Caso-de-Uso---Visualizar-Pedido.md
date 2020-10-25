




Especificação do Cenário – Visualizar Pedido
<h4>Regras de Negócio Casos de Uso</h4>

|Número	 |Descrição da Regra de Negócio                                                 |
|:---:   | --- |
|RN1	 |O status do pedido só poderá ser exibido se o pedido for feito e finalizado pelo cliente|

Caso de Uso Visualizar pedido – Visão Cliente
|                   |                                                                                						  |
|---|---|
|Identificado       |02                                                                             						  |
|Nome               |Visualizar Pedido                                                          						      |
|Ator Envolvido     |Cliente (principal)                                                        						      |
|Descrição          |Permitir ao cliente a visualização do status do pedido em tempo real       						      |
|Complexidade       |Média                                                                          						  |                                                                   
|Pré-condição	    |Pedido deve existir e caso seja acessado pelo cliente, o pedido deve ser do próprio cliente.                                                                             |
|Pós-condição	    |Informações ao cliente sobre o status pedido apresentadas pelo cozinheiro e/ou entregador responsáveis.  |

<h4>Fluxo Principal:</h4>

|Fluxo Principal|                                                                                     |
|---|---|
|Ações do Ator|	Ações do Sistema|
|1. Cliente acessa o pedido.                                 |2. Sistema verifica o status do pedido com o restaurante CAMAVI<br> 3. Sistema apresenta o status do pedido ao cliente|                                                            
|4.	Cliente visualiza o status do pedido                     |5. Sistema possibilita que o Cliente envie mensagens relacionadas ao andamento do pedido|


<br>

Caso de Uso Visualizar pedido – Visão Cozinheiro
|                   |                                                                                						  |
|---|---|
|Identificado       |02                                                                             						  |
|Nome               |Visualizar Pedido                                                          						      |
|Ator Envolvido     |Cozinheiro (principal)                                                        						      |
|Descrição          |Permitir ao cozinheiro a visualização e alteração do status do pedido em tempo real       				  |
|Complexidade       |Média                                                                          						  |                                                                   
|Pré-condição	    |Pedido exibido ao cozinheiro.                                                                            |
|Pós-condição	    |Informações ao cliente sobre o status pedido apresentadas pelo cozinheiro e/ou entregador responsáveis.  |

<h4>Fluxo Principal:</h4>

|Fluxo Principal|                                                                                     |
|---|---|
|Ações do Ator|	Ações do Sistema|
|1. Cozinheiro acessa o pedido                           |2. Sistema possibilita ao Cozinheiro alterar o status do pedido em tempo real<br>3. Sistema apresenta o status do pedido ao cliente|

<br>


Caso de Uso Visualizar pedido – Visão Entregador
|                   |                                                                                						  |
|---|---|
|Identificado       |02                                                                             						  |
|Nome               |Visualizar Pedido                                                          						      |
|Ator Envolvido     |Entregador (principal)                                                        						      |
|Descrição          |Permitir ao entregador a visualização e alteração do status do pedido em tempo real       				  |
|Complexidade       |Média                                                                          						  |                                                                   
|Pré-condição	    |Pedido exibido ao entregador.                                                                            |
|Pós-condição	    |Informações ao cliente sobre o status pedido apresentadas pelo cozinheiro e/ou entregador responsáveis.  |

<h4>Fluxo Principal:</h4>

|Fluxo Principal|                                                                                     |
|---|---|
|Ações do Ator|	Ações do Sistema|
|1. Entregador acessa o pedido                           |2. Sistema possibilita ao Entregador alterar o status do pedido em tempo real<br>3. Sistema apresenta o status do pedido ao cliente|

<br>

<h4>Fluxo alternativo:</h4>

| |Fluxo Alternativo – Pedido inválido|
|---|---|
|Ações do Ator              | Ações do Sistema |
| |1. Sistema possibilita ao cliente entrar em contato com o restaurante responsável<br>2. Sistema possibilita a opção de cancelamento do pedido<br>3. Sistema volta para página do pedido inicial|




