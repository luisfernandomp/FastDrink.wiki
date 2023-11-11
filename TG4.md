# Diagrama de Sequência de Projeto
![FastDrink](https://github.com/luisfernandomp/FastDrink/assets/53625024/14e6463d-983b-47c5-aa85-e54a2e3418bb)



# Padrões de Software aplicados

***

**1. Controladora**
* O padrão controlador foi usado para atingir os seguintes objetivos: 
> * Possibilitar mais oportunidades de reuso, uma vez que o controlador delega a objetos o serviço que precisa ser feito.
> * Evitar que a interface de usuário tenha a lógica da aplicação.
> * Ter interfaces plugáveis, como a lógica não está na camada de interface, fica mais fácil “desconectar” uma interface da controladora sem que afete outros elementos, pois a controladora está funcionando como uma espécie de fachada na camada de domínio.

**2. Criador**
* O padrão criador foi usado para atingir os seguintes objetivos: 
> * Como carrinho é composto por Itens delegou-se a ele a responsabilidade de criar os Item
> * Como carrinho possuí os dados iniciais de Pedido delegou-se a ele a responsabilidade de criar Pedido


![TG4 - Diagrama de Sequência Projeto - FastDrinks](https://github.com/luisfernandomp/FastDrink/assets/76019084/036fe518-c481-4ce9-a26f-9619ac546387)


