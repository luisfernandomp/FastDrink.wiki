# Padrões de Software aplicados

***

**1. Controladora**
* O padrão controlador foi usado para atingir os seguintes objetivos: 
> * Possibilitar mais oportunidades de reuso, uma vez que o controlador delega a objetos o serviço que precisa ser feito.
> * Evitar que a interface de usuário tenha a lógica da aplicação.
> * Ter interfaces plugáveis, como a lógica não está na camada de interface, fica mais fácil “desconectar” uma interface da controladora sem que afete outros elementos, pois a controladora está funcionando como uma espécie de fachada na camada de domínio.
