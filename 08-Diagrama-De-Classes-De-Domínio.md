<img src="https://raw.githubusercontent.com/vibasampaio/CamaviDelivery/master/DiagramaDeClasse.png">

  <h3>Descrição Resumida de Cada Classe</h3>

- [X] Cliente (consumidor) ➙ Para realizar um pedido, o cliente deve informar suas informações pessoais para um cadastro, como Telefone, CPF, Endereço, com estes dados o aplicativo irá gerar um ID do cadastro do cliente. Além de realizar o pedido, o cliente pode cancelar o pedido, avaliá-lo ou visualizá-lo.

- [X] Entregador (motoboy) ➙ O entregador é terceirizado pelo aplicativo. Para realizar entregas, o entregador necessita informar seu nome e CPF para gerar um ID. Ele é responsável pelo transporte seguro do pedido até seu destino.

- [X] Cozinheiro ➙ O cozinheiro também possui um ID gerado pelo seu nome e CPF, ele é responsável por cozinhar exatamente o que foi pedido pelo cliente.

- [X] Pedido ➙ O pedido possui algumas informações necessárias para facilitar a entrega e identificação do pedido. A data em que o pedido foi realizado, o status geral do pedido, os itens presentes nele, o valor total e um ID gerado a partir dessas informações.

- [X] ItemPedido ➙ Aqui o sistema identifica qual é o produto solicitado e a sua quantidade.

- [X] Produto ➙ O produto possui um valor específico, seguido de uma breve descrição para ajudar na escolha do cliente, e também a sua disponibilidade.

- [X] Pagamento ➙ Para o pagamento são necessárias a data, o valor total do pedido, a forma de pagamento e a verificação se o pagamento foi ou não pago.
