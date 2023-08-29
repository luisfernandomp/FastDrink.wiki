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

<img width="1335" alt="Screen Shot 2023-08-27 at 23 23 58" src="https://github.com/luisfernandomp/FastDrink/assets/76019084/4baac06d-13b9-4933-a298-0fd0f524e578">

**Ator Cliente**
> * Realizar Pedido: Nesse caso de uso, os clientes têm a capacidade de selecionar os itens que desejam adquirir e adicioná-los ao carrinho de compras. Eles podem escolher entre uma variedade de produtos disponíveis no menu, ajustar quantidades e visualizar o total acumulado antes de prosseguir para o pagamento. 

> * Pagar: Após revisar o pedido e o total a pagar, os clientes iniciam o processo de pagamento. Eles podem optar por diferentes métodos de pagamento, como cartão de crédito, débito ou dinheiro, conforme disponibilizado pelo sistema. 

> * Consultar Menu: Os clientes podem visualizar o menu disponível para escolher os itens que desejam pedir. Essa função permite que eles explorem as diferentes opções, seus preços e descrições antes de fazer uma seleção.

> * Cancelar Pedido: Os clientes têm a opção de cancelar um pedido antes que ele seja finalizado. 

> * Gerenciar Carrinho: Os clientes podem adicionar, remover ou ajustar as quantidades dos itens no carrinho de compras antes de finalizarem o pedido. Isso permite uma revisão final antes do pagamento. 

> * Escolher Método de Pagamento: Os clientes têm a flexibilidade de escolher entre diferentes métodos de pagamento aceitos pelo sistema, como cartões de crédito, débito ou outros métodos eletrônicos. 

**Ator Administrador do Sistema**

> * Imprimir Nota: Após a conclusão do pedido e pagamento, há a opção de imprimir uma nota ou recibo que detalha os itens incluídos no pedido, as quantidades, os preços individuais e o valor total a pagar. 

> * Gerenciar Menu: Os administradores do sistema têm a capacidade de adicionar, editar ou remover itens do menu disponível. Isso envolve a definição de descrições, preços e possíveis categorias para os itens, garantindo que o menu esteja sempre atualizado. 

**Ator Funcionário**

> * Receber Pedido: Funcionários responsáveis pelo preparo e entrega dos pedidos recebem as informações dos itens solicitados pelos clientes. Eles usam essa função para confirmar os itens a serem preparados e monitorar o status da preparação até a conclusão. 

> * Executar Pedido: Funcionários que estão encarregados de preparar os pedidos utilizam essa funcionalidade para obter informações detalhadas sobre os itens a serem preparados. Isso inclui detalhes sobre modificações, opções de preparo e embalagem, garantindo que o pedido seja atendido de acordo com as especificações do cliente.

> * Finalizar Pedido: Após a preparação dos itens e o pagamento serem concluídos, os funcionários encarregados podem marcar o pedido como finalizado no sistema. Isso sinaliza que o pedido está pronto para entrega ou para ser retirado pelo cliente.

**Ator Sistema**

> * Processar Pagamento: Este caso de uso permite que os funcionários registrem o pagamento do cliente e a transação como paga no sistema. 

> * Imprimir Nota: Este caso de uso é uma inclusão do UC Processar Pagamento. Após a conclusão do processamento do pagamento o sistema irá imprirmir uma cumpom fiscal contendo o número do pedido, a descrição dos itens e o total do pedido. O cliente retira a nota do Toten e o caso de uso é encerrado. 

## Modelo de Caso de Uso - Inicial 
![image](https://github.com/luisfernandomp/FastDrink/assets/53625024/f3505a0e-cf60-4c5f-9aa8-e9aafd915d39)

![realizarPedido - inicial](https://github.com/luisfernandomp/FastDrink/assets/80864991/2469b9fb-15a7-4f11-9f66-9f9874433a55)



