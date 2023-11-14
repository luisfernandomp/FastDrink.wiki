# Diagrama de Componentes
![FastDrink_Componentes](https://github.com/luisfernandomp/FastDrink/assets/53625024/4a28162e-6e64-4b4b-9fd3-5848e87d3128)

**Pedidos:** O módulo de pedidos foi isolado em um componente por ser uma parte muito crítica e sensível do sistema, por isso, isola-lo das outras partes do sistema faz sentido para que 

**Gerenciamento de Estoque:**

> Motivação: O estoque é uma parte crítica e sensível do sistema sistemas, e separá-lo como um componente permite um controle mais granular sobre as operações relacionadas ao estoque.
> Vantagens: Isolando o gerenciamento de estoque, você pode atualizar e aprimorar essa funcionalidade sem afetar outras partes do sistema. Também é mais fácil de entender e testar, facilitando a manutenção.



**Pagamentos:**

> Motivação: A lógica de pagamento pode ser sensível, envolvendo transações financeiras. Isolá-la como um componente proporciona maior segurança e facilita a integração com diferentes gateways de pagamento.
> Vantagens: Atualizações de segurança e conformidade podem ser tratadas de maneira mais eficiente. Além disso, a reutilização do componente de pagamento em diferentes partes do sistema é facilitada.

**Clientes e Produtos:**

> Motivação: O gerenciamento de clientes e produtos geralmente envolve operações independentes. Separar esses componentes permite uma gestão mais eficiente dessas entidades.
> Vantagens: Mudanças nos requisitos relacionados a clientes ou produtos podem ser isoladas e gerenciadas de forma independente. Além disso, a reutilização desses componentes em outros módulos do sistema é mais fácil.

**Relatórios:**

> Motivação: A geração de relatórios geralmente requer acesso a dados de diferentes partes do sistema. Isolar essa funcionalidade simplifica a lógica de apresentação de relatórios.
> Vantagens: Manutenção e expansão da geração de relatórios podem ser feitas sem afetar outras partes do sistema. Além disso, é possível otimizar e escalar essa funcionalidade independentemente.