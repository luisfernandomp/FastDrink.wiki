## Modelo de domínio
### Como a modelagem foi realizada?
1. Padão de análise "Carrinho de Compras":
> Durante o processo de modelagem, tornou-se evidente que o padrão de análise "Carrinho de Compras" se encaixaria de maneira ideal no caso de uso denominado "Gerenciar Carrinho" do sistema. Assim, ele foi incorporado com algumas adaptações específicas, como a introdução da classe "Categoria" e a exclusão das classes "Profile" e "Membro", que se mostraram desnecessárias no contexto da situação.
2. Caso de uso "Realizar pagamento"
> Para abranger o cenário do caso de uso "Realizar Pagamento", foi introduzida a classe "Pagamento" com uma associação direta à classe "Fatura". Neste caso, o ator principal é o "Cliente", e foi estabelecido que cada cliente pode estar associado a um ou mais pagamentos. Além disso, este caso de uso inclui a etapa "Escolher Método de Pagamento", o que levou à associação com a classe abstrata "Pagamento", que, por sua vez, possui três tipos distintos: "Cartão de Crédito", "Cartão de Débito" e "PIX".
3. Caso de uso "Consultar Menu":
> No contexto do caso de uso "Consultar Menu", a fim de permitir que os clientes visualizem e naveguem facilmente pelos produtos disponíveis, foi introduzida a classe "Categoria" na estrutura dos produtos. Isso possibilita a organização dos produtos em grupos, facilitando a apresentação e busca por parte dos clientes.
4. Para contemplar o caso de uso "Finalizar Pedido":
> O caso de uso "Finalizar Pedido" é executado pelo ator "Funcionário". Para suportar essa funcionalidade, foi criada a classe "Funcionário" com uma associação direta com a classe "Pedidos". Cada funcionário pode visualizar um ou mais pedidos, e, inversamente, um pedido pode ser visualizado por um ou vários funcionários. Isso permite que os funcionários monitorem e atualizem o status dos pedidos, encaminhando-os para o estado "Finalizado" quando apropriado.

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
