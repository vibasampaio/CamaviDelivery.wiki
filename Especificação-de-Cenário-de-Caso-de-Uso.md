Especificação do Cenário – Fazer Pedido
<h4>Regras de Negócio Casos de Uso</h4>

|Número	 |Descrição da Regra de Negócio                                                 |
|:---:   | --- |
|RN1	 |O Cliente deve estar cadastrado no sistema para conseguir Fazer o Pedido.     |
|RN2	 |O Cliente deve possuir um cartão válido para conseguir Fazer o Pedido.        |
|RN3	 |O Cliente deve estar em um raio de no máximo 20Km.                            |

Casos de Fazer pedido – Visão Cliente
|                   |                                                                                |
|---|---|
|Identificado       |01                                                                              |
|Nome               |Fazer Pedido                                                                    |
|Atores	            |Cliente (principal)                                                             |
|Sumário            |Permitir o cliente realizar o pedido através da plataforma do restaurante CAMAVI|
|Complexidade       |Alta                                                                            |
|Regras de Negócio  |RN1, RN2, RN3                                                                   |
|Pré-condições	    |Cliente deve estar cadastrado no sistema                                        |
|Pós-condição	    |Informa ao cliente que o Pedido foi Criado com Sucesso!                         |
|Pontos de Inclusão |Não há                                                                          |
|Pontos de Extensão |Não há                                                                          |

<h4>Fluxo Principal:</h4>

|Fluxo Principal|                                                                                     |
|---|---|
|Ações do Ator|	Ações do Sistema|
|1. Cliente acessa o sistema de acordo com seu cadastro.     |2. O Sistema verifica o Cadastro do Cliente.                |
|3. Cliente acessa ao cardápio e escolhe seu pedido.         |4. Sistema valida se o pedido é valido (se está disponível). <br> 5. Sistema Calcula o valor final do pedido e informa para o usuário.|
|6. Cliente confere o valor e confirma o Pedido.             |7. Sistema armazena os dados do Pedido. <br> 8. Sistema pede a confirmação do endereço a ser entregue o Pedido.|
|9. Cliente confirma o endereço a ser entregue o Pedido.     |10. Sistema armazena o endereço a ser entregue o pedido. <br> 11. Sistema atualização do pedido para “Pedido Criado”, onde o pedido já está disponível para o próximo passo (ser preparado). <br> 12. Sistema retorna uma mensagem de feedback para o cliente, mostrando que o pedido foi criado!|


<h4>Fluxos alternativos:</h4>

| |Fluxo Alternativo – Passo 2 – Cliente não possui cadastro no sistema |
|---|---|
|Ações do Ator              | Ações do Sistema|
| |1. Sistema informa que o cliente não possui cadastro no sistema. <br> 2.Sistema pede para o cliente realizar o seu cadastro no sistema. <br> 3. Sistema abre a tela de cadastro.|
  

| |Fluxo Alternativo – Passo 4 - Pedido não está disponível no momento  |
|---|---|
|Ações do Ator | Ações do Sistema|
| |1. Sistema informa que o pedido não está disponível por determinado motivo no momento. <br> 2. Sistema mostra uma mensagem de “Desculpa pelo incomodo” e abre uma tela de sugestão de pedidos semelhantes ao que está indisponível. |
	

| |Fluxo Alternativo – Passo 10 – Cliente não confirmou endereço (pois será um endereço diferente a ser enviado)|
|---|---|
|Ações do Ator | Ações do Sistema|
| |1. Sistema verifica se o novo endereço é valido de acordo com a regra de 20km de distância máximo. <br> 2. Sistema pede a confirmação do novo endereço.|
	
<br>
<hr>
<br>

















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
|Pré-condição	    |Pedido exibido ao cliente.                                                                               |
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







