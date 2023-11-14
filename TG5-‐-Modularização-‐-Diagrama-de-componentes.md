# Diagrama de Componentes
![FastDrink-comp](https://github.com/luisfernandomp/FastDrink/assets/53625024/f1f3fad8-0a90-492a-9ca0-f2f0b88de55c)

* O componente InterfaceToten se conecta com o componente CarrinhoCompra para fornecer os dados de entrada do carrinho, como itens, quantidade, dados do cliente, dados de pagamento.

* O componente CarrinhoCompra se conecta com o componente GerenciamentoPedido para fornecedor os dados do pedido, depois que o mesmo foi finalizado pelo cliente.

* O componenete GerenciamentoPedido se conecta com o componente GerenciadorEstoque para executar todas as operações relacionadas ao estoque no sistema. Isso inclui a atualização das quantidades de produtos disponíveis após a conclusão de um pedido.

* O componente GerenciamentoPedido se conecta com o componente de Pagamento, pois esse componente que processa o pagamento de um pedido.

* O componente GerenciadorCliente se conecta com o componente GerenciamentoPedido, para gerenciar as contas dos clientes.

* Os componentes GerenciamentoPedido, GerenciadorEstoque e GerenciadorCliente se conectam com o componente SGBD para persistir os dados.

* O componente GeradorRelatorio se conecta com o componente SGBD para realizar consultas em tabelas variadas e gerar relatórios.