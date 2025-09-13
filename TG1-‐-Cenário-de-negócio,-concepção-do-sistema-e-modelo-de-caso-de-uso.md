## Cenário de negócio / Concepção:

### Problema / Oportunidade
Clientes reclamam de falta de informação de estoque, erros no tamanho/cor na hora do pedido e demora para saber o status da compra. A loja física atende bem, mas perde vendas online por processos manuais.


### Justificativa da demanda
Um sistema web centraliza catálogo, estoque, pedido e pagamento, reduz erros, aumenta conversão e permite acompanhar as vendas em tempo real.


### Descrição sucinta do produto
Aplicação web responsiva onde o cliente navega pelo catálogo, filtra por tamanho/cor, adiciona itens ao carrinho e finaliza a compra. Funcionário cadastra produtos, controla estoque e gerência pedidos. O sistema se integra com um gateway de pagamento para processar as transações.


### Clientes, usuários e envolvidos

* Cliente (usuário final)
* Funcionário (cadastro de produto/estoque e atendimento)
* Gerente (relatórios e promoções)
* Gateway de Pagamento (sistema externo)
* Transportadora (opcional, para status de entrega)

### Principais critérios de qualidade

* Usabilidade: navegação simples, filtros claros, checkout em poucos passos.
* Desempenho: páginas < 2s em condições normais; busca de produtos rápida.
* Confiabilidade: não perder pedidos; logs de auditoria.
* Segurança: LGPD, senhas com hash, dados de cartão só no gateway.
* Disponibilidade: 99% no horário comercial; recuperação em falhas.
* Portabilidade/Responsividade: funciona bem em celular e desktop.
* Manutenibilidade: código modular; integração via API para pagamentos.

## Modelo de caso de uso:
### Atores


**Cliente**
* **Cadastrar-se:** O Cliente informa seus dados pessoais e de contato para criar uma nova conta na loja virtual. O sistema valida as informações e, em caso de sucesso, registra o novo usuário.
* **Autenticar-se:** O Cliente informa seu e-mail e senha para fazer login e acessar sua conta, permitindo que ele gerencie seus dados e acompanhe seus pedidos.
* **Navegar Catálogo:** O Cliente acessa o catálogo de produtos, podendo utilizar filtros como categoria, tamanho e cor para encontrar os itens de seu interesse.
* **Adicionar ao Carrinho:** O Cliente seleciona um produto, escolhe a variação desejada (tamanho/cor) e adiciona o item ao seu carrinho de compras para uma futura finalização.
* **Remover/Alterar Quantidades:** O Cliente ajusta a quantidade de um produto ou o remove do carrinho de compras antes de iniciar o processo de checkout.
* **Finalizar Compra (Checkout):** O Cliente confirma seu endereço de entrega, escolhe o método de frete e efetua o pagamento para concluir o pedido e gerar a compra.
* **Acompanhar Pedido:** O Cliente acessa sua área pessoal no sistema para verificar o status atual de seus pedidos, desde a aprovação do pagamento até a entrega.
* **Solicitar Troca/Devolução (Opcional):** O Cliente preenche um formulário com os detalhes do pedido e o motivo da solicitação para iniciar um processo de pós-venda.


**Funcionário**
* **Cadastrar Produto:** O Funcionário registra um novo produto no sistema, inserindo informações detalhadas como nome, descrição, preço, imagens e variações (tamanho e cor).
* **Atualizar Estoque:** O Funcionário registra a entrada ou saída de produtos no sistema, especificando a quantidade para cada variação, a fim de manter o inventário preciso e atualizado.
* **Gerenciar Pedidos:** O Funcionário acessa a lista de pedidos, altera o status de cada um de acordo com o processo de envio e pode registrar observações relevantes para o rastreamento interno.
* **Aprovar Troca/Devolução:** O Funcionário analisa a solicitação de pós-venda enviada pelo cliente, verificando as informações e decidindo se aprova ou nega a troca/devolução.


**Gerente**
* **Gerar Relatórios:** O Gerente acessa o sistema para selecionar um período e gerar relatórios de vendas, performance de produtos ou outras métricas para análise estratégica.
* **Gerenciar Promoções:** O Gerente cria, edita ou desativa cupons de desconto e campanhas promocionais para incentivar as vendas.


**Gateway de Pagamento (externo)**
* Processar Pagamento: O Gateway de Pagamento recebe uma solicitação de pagamento do sistema e realiza a validação e a autorização da transação.


***

### Relações de Casos de Uso
* Finalizar Compra << include >> Processar Pagamento: A ação de finalizar a compra só é concluída após o pagamento ser processado pelo gateway de pagamento.
* Finalizar Compra << extend >> Aplicar Cupom: O cliente pode, opcionalmente, aplicar um cupom de desconto durante o processo de checkout.
* Gerenciar Pedidos << extend >> Aprovar Troca/Devolução: O funcionário só aprova uma troca ou devolução se houver uma solicitação pendente do cliente.

***

### Caso de Uso Crítico(Completo) 
[Baixar planilha](https://github.com/akog777/DS2/raw/main/usercase_critico.xlsx)

***

### Regras de negócio (essenciais e simples)
* **RB1:** Cada produto possui variações por tamanho e cor; o estoque é por variação.
* **RB2:** Cupom pode ter validade, uso único por cliente e valor mínimo de compra.
* **RB3:** Dados de cartão não são armazenados pelo sistema; apenas pelo gateway.
* **RB4:** Pedido só muda para “Processando” com pagamento autorizado.


### Diagrama de Caso de Uso
<img width="728" height="1147" alt="diagrama_usercase" src="https://github.com/user-attachments/assets/6f54f22c-6f0c-4e1b-b682-6285001c4790" />
