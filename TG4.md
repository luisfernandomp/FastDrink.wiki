# Diagrama de Sequência de Proje

![FastDrink drawio](https://github.com/luisfernandomp/FastDrink/assets/53625024/edafa6dc-f76d-4fb7-bd1c-e24b5f85f1e5)

# Padrões de Software aplicados

***

**1. Controladora**
* O padrão controlador foi usado para atingir os seguintes objetivos: 
> * Possibilitar mais oportunidades de reuso, uma vez que o controlador delega a objetos o serviço que precisa ser feito.
> * Evitar que a interface de usuário tenha a lógica da aplicação.
> * Ter interfaces plugáveis, como a lógica não está na camada de interface, fica mais fácil “desconectar” uma interface da controladora sem que afete outros elementos, pois a controladora está funcionando como uma espécie de fachada na camada de domínio.

**2. Criador**
* O padrão criador foi usado para atingir os seguintes objetivos: 
> * Como Carrinho é composto por Itens delegou-se a ele a responsabilidade de criar os Item
> * Como Carrinho possuí os dados iniciais de Pedido delegou-se a ele a responsabilidade de criar Pedido
> * Como Pedido tem uma associação de Pagamento, ele ficou responsável por criar Pagamento
> * Como Pagamento possuí os dados inicias de Fatura, ele ficou responsável por criar Fatura

**3. Especialista na Informação**
* O padrão especialista foi usado para atingir os seguintes objetivos: 
> * Objetos com que possuem a informação devem ser os reponsáveis por manipulá-la
> * Como Pedido possuí as informações necessárias para calcular o total, ele fica com essa responsabilidade
> * Como Item possuí as informações necessárias para calcular o sub-total, ele fica com essa responsabilidade

**4. Baixo Acoplamento**
* O padrão baixo acoplamento foi usado para atingir os seguintes objetivos: 
> * Objetos com baixa dependência
> * Objeto Controller não fica responsável pelas instâncias, isso delegado para outros objetos, como o caso de Carrinho que criou pedido para apoiar o baixo acoplamento
>  * Como Pagamento que criou Fatura apoiando o baixo acoplamento, tirando essa responsabilidade de Pedido

**5. Indireção**
* O padrão indereção foi usado para atingir os seguintes objetivos: 
> * Atuar como intermediário entre Pagamento e sistemas de pagamento (API), ocultando as variações, por exemplo, quando se tem mais de um método de pagamento (PIX, cartão de débito, cartão de crédito) protegendo o projeto contra as variações nas interfaces externas

