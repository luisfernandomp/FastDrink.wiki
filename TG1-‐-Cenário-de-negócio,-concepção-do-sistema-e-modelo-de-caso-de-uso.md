## Cenário de negócio
**1 - O problema ou oportunidade percebida:**
> R: Pessoas em festas em casas noturnas muitas vezes possuem problemas para pedir com agilidade suas bebidas, visto que são poucas pessoas para atender todos os pedidos. Logo, percebeu-se a oportunidade de aumentar a eficiência desse processo, implementando totens nesses locais, para que cada cliente faça seu pedido e já realize o pagamento, sem ter que passar por grandes filas e, consequentemente, não desperdiçar muito tempo no pagamento do que consumiu no evento.

**2 - A razão ou justificativa para esta demanda**
> R: A justificativa para esta demanda é facilitar o pagamento de pedidos de bebidas em estabelecimentos de eventos com grande movimentação de pessoas.

**3 - A descrição sucinta do produto de software que será produzido**
> R: O software será pensado para terminais de atendimento semelhante aos de fast foods, porém, o produto principal do terminal serão bebidas e drinks. O programa terá uma tela com o menu do recinto dividido em categorias, após escolher os produtos, eles irão á um carrinho de compras, que por sua vez mostra o preço total a ser pago. O pagamento será por cartão de débito e crédito, emitindo uma nota para o cliente apresentar aos funcionários. Os funcionários receberão os pedidos por cliente em uma tela, e poderão executare e finalizar os pedidos nessa tela.

**4 - Identifique os clientes, usuários e demais envolvidos/impactados com o produto**
> R: pessoas na festa/evento em questão. 
Envolvidos com o produto: bartenders e funcionários do estabelecimento. 

**5. Identifique os principais critérios de qualidade para o produto.**
> R: O principais critérios para a qualidade do sistema serão:
> * Escalabilidade: o sistema deve ser capaz de escalar a medida que mais pessoas acessam a plataforma sem perder a qualidade.
> * Segurança: o sistema deve guardar de forma segura os dados dos usuários como dados pessoais, dados de crédito e etc.
> * Disponibilidade: o sistema deve ser rápido no processamento do pedido e ter alta disponibilidade.
> * Usabilidade: o sistema deve desenvolvido para ser o mais intuitivo possível, o usuário não deve ter dúvidas quanto a como realizar um pedido pela plataforma.

## Modelo de caso de uso

![image](https://github.com/luisfernandomp/FastDrink/assets/53625024/3bdfa122-0f29-42a4-96ce-fc1623b3373e)

**Ator Cliente**
> * Realizar Pedido: Esse caso de uso inicia quando o cliente já adicionou os itens no carrinho e clica em Comprar. O sistema solicita que o cliente confira o pedido. O cliente clica em Finalizar Pedido. O Sistema solicita o pagamento. Cliente realiza pagamento. O Sistema verifica o pagamento. O Sistema salva o pedido e envia o pedido para preparo. O sistema imprimi o recibo com o valor e o número do pedido. O caso de uso se encerra.

> * Realizar pagamento: Esse caso de uso inicia quando o cliente clica em Pagar. O sistema lista as opções de pagamento. O cliente escolhe um  método de pagamento. O sistema habilita a opção de pagamento e solicita que o cliente entre com os dados necessários para a opção. O cliente realiza o pagamento. O sistema processa pagamento. O caso de uso se encerra. 

> * Consultar Menu: Esse caso de uso inicia quando o cliente clica em Realizar Pedido. O sistema exibe as categorias e os produtos disponíveis. O caso de uso encerra.

> * Gerenciar Carrinho: Esse caso de uso inicia quando o cliente clica em Adicionar/Remover algum item. O sistema adiciona/remove o item no carrinho. O cliente pode adicionar, remover ou alterar a quantidade de algum item no carrinho. O sistema atualiza o carrinho. O caso de uso encerra. 

> * Escolher Método de Pagamento: Esse caso de uso inicia quando o cliente está realizando o pagamento do pedido. O sistema lista as opções de pagemento. O cliente escolhe a opção de pagamento. O caso de uso encerra. 

**Ator Funcionário**

> * Receber Pedido: Esse caso de uso inicia quando o cliente realiza um pedido. O sistema lista os pedidos em ordem de chegada no painel para os funcionários. O funcionário acessam o pedido com as informações dos itens solicitados pelos clientes. O caso de uso encerra.

> * Finalizar Pedido: Esse caso de uso inicia quando o funcionário finaliza o preparo do pedido. O funcionário confima a finalização do pedido. O sistema atualiza o status do pedido para finalizado e exibe o pedido no painel. O cliente retira o pedido mostrando o recibo. O sistema atualiza o painel e o pedido para de ser listado. O caso de uso encerra.

## Especificação Caso de Uso
[Especificação Caso de Uso](https://docs.google.com/spreadsheets/d/1Y42NmA3SJC72auViJx9VSJygfrHdrqCQjityXsfXwDg/edit?usp=sharing)

## Modelo de Caso de Uso - Inicial 
![image](https://github.com/luisfernandomp/FastDrink/assets/53625024/42a2e9b2-18db-4d12-a500-1d324fa15de4)

















![realizarPedido - inicial](https://github.com/luisfernandomp/FastDrink/assets/80864991/2469b9fb-15a7-4f11-9f66-9f9874433a55)



