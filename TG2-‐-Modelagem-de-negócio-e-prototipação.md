## Modelo de Domínio

### Entidades Principais:

**Cliente**
* idCliente, nome, email, senha, endereço
* Relacionamento: faz Pedidos, solicita Troca/Devolução

**Produto**
* idProduto, nome, descrição, preço, categoria
* Relacionamento: possui Variações (tamanho/cor)

**VariaçãoProduto**
* idVariação, tamanho, cor, quantidadeEstoque
* Relacionamento: pertence a Produto

**Carrinho**
* idCarrinho, dataCriação
* Relacionamento: contém ItensCarrinho

**ItemCarrinho**
* idItem, quantidade
* Relacionamento: vincula Carrinho a VariaçãoProduto

**Pedido**
* idPedido, data, status, valorTotal
* Relacionamento: pertence a Cliente; contém ItensPedido; gera Pagamento

**ItemPedido**
* idItemPedido, quantidade, subtotal
* Relacionamento: vincula Pedido a VariaçãoProduto

**Pagamento**
* idPagamento, status (autorizado/negado), formaPagamento
* Relacionamento: associado a Pedido, processado via GatewayPagamento

**Troca/Devolução**
* idTroca, motivo, status
* Relacionamento: pertence a Pedido, aprovado por Funcionário

**Funcionário**
* idFunc, nome, login
* Relacionamento: gerencia Produtos, Estoque, Pedidos

**Gerente**
* idGerente, nome, login
* Relacionamento: cria Relatórios e Promoções

**Promoção**
* idPromo, tipo (desconto/cupom), validade, valor

**GatewayPagamento (externo)**
* Responsável por autorizar transações.

***
![dominio](https://github.com/user-attachments/assets/89ff0089-6a8e-44f8-8d0e-34d8222cfb65)
***

### Descrição da modelagem
A construção do modelo de domínio foi um processo que combinou diferentes técnicas para garantir que os conceitos do negócio, definidos no TG1, fossem representados de forma fiel e robusta.


**1. Análise dos Casos de Uso e Regras de Negócio:**


A principal fonte de inspiração foram os artefatos do TG1. Realizamos uma análise cuidadosa dos substantivos presentes nos casos de uso, na descrição do cenário e, principalmente, nas regras de negócio para identificar as classes candidatas.
* Dos casos de uso do Cliente (Finalizar Compra, Acompanhar Pedido), extraímos as classes Cliente, Pedido, Endereco e Pagamento.
* Dos casos de uso do Funcionário (Cadastrar Produto, Atualizar Estoque), derivamos as classes Produto e Usuario (uma abstração para Funcionário e Gerente).
* As Regras de Negócio foram cruciais para o refinamento. A RB1 ("Cada produto possui variações por tamanho e cor; o estoque é por variação") foi a diretriz principal para criarmos a classe VariacaoProduto, ligada a Produto, e alocarmos o atributo quantidadeEstoque nela.


**2. Aplicação de Padrões de Análise:**


Identificamos que a estrutura do nosso problema se encaixava em padrões de análise conhecidos, o que nos permitiu adotar soluções já testadas e consolidadas.
* **Padrão "Transaction" (Transação):** Para representar a venda de um produto, criamos a classe associativa ItemPedido. Ela armazena informações específicas do momento da transação, como a quantidade e o precoUnitario, garantindo a integridade histórica dos dados mesmo que o preço do produto mude no futuro.
* **Padrão "Type-Object" (Tipo-Objeto):** O conceito de um Produto genérico que possui diferentes VariacoesProduto é uma aplicação deste padrão, permitindo grande flexibilidade no catálogo.





## Prototipação:

1. Tendo em vista as interações que os usuários terão com o sistema proposto, elabore a prototipação das telas e navegabilidade;
2. Vocês podem construir wireframes (baixa fidelidade);
3. Façam essa atividade utilizando a ferramenta Figma;
4. Na Wiki do projeto apresentem imagens das telas e descrevam quais seus principais elementos e os seus objetivos. Vocês podem enviar o link interativo do protótipo.
***
