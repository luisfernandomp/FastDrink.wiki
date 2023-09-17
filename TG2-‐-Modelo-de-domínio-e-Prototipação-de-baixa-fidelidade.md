## Modelo de domínio
### Como a modelagem foi realizada?
1. Padão de análise "Carrinho de Compras":
> Durante a modelagem percebeu-se que esse padrão de análise encaixaria perfeitamente no caso de uso descrito no sistema "Gerenciar carrinho", por isso, ele foi introduzido com pequenas alterações como a introdução da classe Categoria e a remoção das clases Profile e Membro que no contexto não teriam utilidade.
2. Caso de uso "Realizar pagamento"
> Para contemplar esse caso de uso foi introduzida a classe Pagamento com uma associação com a classe Fatura, o ator desse caso de uso é o Cliente, e nessa situação um cliente pode ter somente um pagamento associado. Esse caso de uso inclui "Escolher método de pagamento", por isso, foi associado à classe Pagamento abstrata, e tendo 3 tipos CartaoCredito, CartaoDebito e PIX.
3. Caso de uso "Consultar Menu":
> Para contemplar esse caso de uso foi introduzida a classe Categoria aos produtos, para que eles possam ser agrupados por categorias na listagem de produtos para o cliente.
4. Para contemplar o caso de uso "Finalizar Pedido":
> Esse caso de uso é realizado pelo ator Funcionário, por isso, foi introduzida uma classe Funcionario com uma associação com a classe Pedidos, um Funcionario podem visualizar um ou mais Pedidos, e um Pedido pode ser visualizado por um ou vários Funcionários, que posteriormente poderam alterar o status desse pedido o enviando para Finalizado.

![image](https://github.com/luisfernandomp/FastDrink/assets/53625024/28f0f68d-2721-4511-b2a1-1472d8c75b8a)
***

## Protótipo
> https://www.figma.com/file/oMXFowo3bcDAaWzjKGflIe/DEV-team-library?type=design&mode=design&t=JYJG2TFsw6QkH3eQ-1

### Tela 1
> ![Tela 1](https://github.com/luisfernandomp/FastDrink/assets/53625024/228fe43d-d7fe-4c4e-942a-887afa58094f)
***

### Tela 2
> ![Tela 2](https://github.com/luisfernandomp/FastDrink/assets/53625024/aaa0d82a-c809-4a06-a55b-342a6da9e842)
***

### Tela 3
> ![Tela 3](https://github.com/luisfernandomp/FastDrink/assets/53625024/88019263-eb52-4574-b259-f853fa755fe1)
***

### Tela 4
![Tela 4](https://github.com/luisfernandomp/FastDrink/assets/53625024/bebd2118-66cd-4b7c-9880-97d3830e471d)
***

### Tela 5
> ![Tela 5](https://github.com/luisfernandomp/FastDrink/assets/53625024/6b3cb643-7495-415e-999a-e87b9fd58a00)
***

### Tela 6
> ![Tela 6](https://github.com/luisfernandomp/FastDrink/assets/53625024/2cff4470-71bf-4012-b290-4488f2fe0c28)
***
