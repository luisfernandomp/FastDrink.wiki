## Requisitos Funcionais

**Identificação do Usuário**
> * O sistema deve permitir que os usuários se identifiquem usando seu  CPF e nome.
> * O sistema deve garantir que apenas usuários identificados possam realizar pedidos e acessar determinadas funcionalidades. 

**Histórico de Pedidos**
> * O sistema deve manter um registro histórico de todos os pedidos feitos pelos clientes. 
> * O sistema deve permitir que os administradores acessem o histórico de pedidos para fins de relatórios e análise. 

**Administração de Pedidos**
> * O sistema deve permitir que os funcionários cancelem pedidos, se necessário, e notifiquem os clientes afetados. 

**Cupom de desconto**
> * O sistema deve permitir que usuários administradores criam cupons de desconto para os produtos.
> * O sistema deve permitir incluir uma data de validade para os cupons.
> * O sistema deve permitir cancelar ou excluir um cupom. 

**Relatórios e Análises**
> * O sistema deve gerar relatórios periódicos sobre o desempenho do negócio, incluindo vendas, tendências de produtos e satisfação do cliente. 

**Realizar Pagamento**
> * O sistema deve listar as opções de pagamento disponíveis. 
> * O sistema deve permitir que o cliente escolha um método de pagamento. 
> * O sistema deve habilitar a opção de pagamento escolhida e solicitar os dados necessários para essa opção. 
> * O sistema deve processar o pagamento. 
> *  sistema deve imprimir o recibo com os dados do pedido e cliente.

**Consultar Menu**
> * O sistema deve ser capaz de exibir as categorias e os produtos disponíveis no menu. 

**Gerenciar Carrinho**
> * O sistema deve permitir que o cliente adicione itens ao carrinho. 
> * O sistema deve permitir que o cliente remova itens do carrinho. 
> * O sistema deve permitir que o cliente altere a quantidade de itens no carrinho. 
> * O sistema deve atualizar o carrinho de acordo com as ações do cliente. 

**Escolher Método de Pagamento**
> * O sistema deve exibir uma lista de opções de pagamento disponíveis.
> * Cada opção de pagamento deve ser identificada por um nome e um ícone.
> * O cliente deve poder selecionar uma opção de pagamento da lista.

**Receber Pedido**
> * O sistema deve listar os pedidos recebidos em ordem de chegada em um painel que poderá ser acessado pelos funcionários. 
> * Os funcionários devem ter acesso aos detalhes do pedido, incluindo informações sobre os itens solicitados pelos clientes. 
> * Os funcionários devem ser capazes de marcar o pedido como "em preparo" ou "recebido" após revisarem as informações.

**Finalizar Pedido**
> * Os funcionários devem confirmar a finalização do pedido no sistema. Após a confirmação, o sistema deve atualizar o status do pedido para "finalizado". 
> * O sistema deve exibir o pedido finalizado no painel, indicando que está pronto para ser retirado pelo cliente. 
> * O cliente deve mostrar o recibo ao retirar o pedido. Após a retirada do pedido pelo cliente, o sistema deve atualizar o painel e remover o pedido da lista de pedidos pendentes. 

## Requisitos não Funcionais
Este documento é o repositório de todos os requisitos do Totem “FASTDRINKS” não documentados nos casos de uso.

**Segurança e Privacidade**
> * O sistema deve implementar medidas de segurança robustas para proteger os dados dos clientes, incluindo informações de pagamento e pessoais. 
> * O sistema deve estar em conformidade com regulamentações de privacidade, como o GDPR (Regulamento Geral de Proteção de Dados) ou leis locais aplicáveis. Esses requisitos são uma extensão dos já mencionados e abrangem aspectos adicionais para garantir a funcionalidade, segurança e conformidade do sistema de pedidos. Certifique-se de que todos esses requisitos sejam considerados durante o desenvolvimento do sistema.
> * O sistema deve estar atualizado com os últimos patchs de segurança.
> * O sistema deve ser resistente a ataques de hackers e malware.

**Usabilidade**
**Fatores Humanos**
> * A tela de listagem de opções de pagamento deve ser fácil de entender e usar.
> * O cliente deve ser capaz de escolher a opção de pagamento desejada rapidamente.
> * O cliente será capaz de ver o que está escrito em um grande monitor de vídeo no totem. Dessa forma: O texto deve ser facilmente visível a uma distância de um metro. Cores associadas com formas comuns de daltonismo devem ser evitadas.
> * Velocidade, facilidade e processamento isento de erros são de importância primordial no processamento de vendas, pois o comprador deseja ir embora rapidamente, senão ele perceberá, de forma menos positiva a experiência de compra (bem como quem está vendendo).

**Desempenho**
> * Os clientes querem poder realizar um pedido muito rapidamente. Um gargalo em potencial é a autorização externa de pagamento. Nosso objetivo é obter uma autorização em menos de um minuto, em 90% das vezes.
> * O sistema deve ser capaz de lidar com um grande número de pedidos simultâneos.

## Regras de negócio
**Regra de cupom de desconto**
 > * O cupom de desconto pode ser aplicado a somente um pedido, sendo limitado a apenas um cupom por pedido.
 > * Os cupons de desconto não podem ter porcentagem de desconto acima de 15%.
 > * O desconto sobre o pedido será aplicado antes do cálculo de impostos sendo exibido para o cliente.
_Mutabilidade - baixa_

**Regra de desconto para a compra de 3 itens do mesmo produto**
 > * A partir da adição do terceiro item do mesmo produto no carrinho o pedido receberá um desconto de 10% sobre o valor do terceiro item adicionado.
_Mutabilidade - alta, cada estabelecimento poderá definir o uso ou não da regra de desconto._

**Regra sobre gorjeta**
 > * Será adicionado uma taxa de R$0,55 centavos em cada pedido sobre a gorjeta imposta para os bartenders.
 > * Para pedidos que tiverem um valor superior a R%80,00 será isentos da taxa.
_Mutabilidade - baixa, porém cada estabelecimento poderá definir o valor da gorjeta a ser cobrada._

**Regra sobre o preparo de pedidos**
 > * Um funcionário só poderar preparar pedidos na ordem da fila do sistema, assim um pedido não pode ser finalizado antes de outro que esteja à sua frente.
 > * Somente um funcionário pode preparar um pedido.
 > * O pedido só pode ser entregue se os items estiverem prontos.
_Mutabilidade - baixa._

**Regra sobre cancelamento de pedidos**
 > * Um pedido poderá ser cancelado após sua finalização somente por funcionários autorizados.
 > * O cliente será reembolsado no valor integral da sua compra mediante estorno.
_Mutabilidade - baixa._

**Regra sobre manuseio de sistema**
 > * Manter um controle rigoroso do estoque de bebidas para garantir que as quantidades disponíveis estejam sempre precisas.
 > * Ter um plano de comunicação de emergência em caso de problemas técnicos ou situações de segurança.
