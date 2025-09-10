# Modelo de Domínio

## Entidades Principais:

### Cliente
* idCliente, nome, email, senha, endereço
* Relacionamento: faz Pedidos, solicita Troca/Devolução

### Produto 
* idProduto, nome, descrição, preço, categoria
* Relacionamento: possui Variações (tamanho/cor)

### VariaçãoProduto
* idVariação, tamanho, cor, quantidadeEstoque
* Relacionamento: pertence a Produto

### Carrinho
* idCarrinho, dataCriação
* Relacionamento: contém ItensCarrinho

### ItemCarrinho
* idItem, quantidade
* Relacionamento: vincula Carrinho a VariaçãoProduto

### Pedido
* idPedido, data, status, valorTotal
* Relacionamento: pertence a Cliente; contém ItensPedido; gera Pagamento

### ItemPedido
* idItemPedido, quantidade, subtotal
* Relacionamento: vincula Pedido a VariaçãoProduto

### Pagamento
* idPagamento, status (autorizado/negado), formaPagamento
* Relacionamento: associado a Pedido, processado via GatewayPagamento

### Troca/Devolução
* idTroca, motivo, status
* Relacionamento: pertence a Pedido, aprovado por Funcionário

### Funcionário
* idFunc, nome, login
* Relacionamento: gerencia Produtos, Estoque, Pedidos

### Gerente
* idGerente, nome, login
* Relacionamento: cria Relatórios e Promoções

### Promoção
* idPromo, tipo (desconto/cupom), validade, valor

### GatewayPagamento (externo)
* Responsável por autorizar transações.




## Prototipação:

1. Tendo em vista as interações que os usuários terão com o sistema proposto, elabore a prototipação das telas e navegabilidade;
2. Vocês podem construir wireframes (baixa fidelidade);
3. Façam essa atividade utilizando a ferramenta Figma;
4. Na Wiki do projeto apresentem imagens das telas e descrevam quais seus principais elementos e os seus objetivos. Vocês podem enviar o link interativo do protótipo.