## Modelo de Domínio

## Entidades Principais:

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

<img width="447" height="424" alt="diagrama_dominio" src="https://github.com/user-attachments/assets/6dc7397f-e74a-46b2-a0c1-ac2687433a0b" />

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

***

## Prototipação:

### Página Inicial
**Objetivo da tela:** Apresentar os principais produtos da loja para atrair o interesse do usuário logo na entrada.


**Elementos e suas funções:**
* **Produtos em Destaque:**  Exibição de três produtos com imagem, nome, preço e botão “Ver Detalhes”.
* **Botão “Ver Detalhes”:** Leva o usuário à página individual do produto.
* **Filtros (Categoria, Cor, Tamanho):** Permitem ao usuário refinar a busca por produtos.
* **Botões no topo (Catálogo, Carrinho, Finalizar Compra):** Navegação rápida entre seções da loja.

<img width="1225" height="573" alt="home" src="https://github.com/user-attachments/assets/2fe23c34-1fb3-49e6-adea-8dcc0a4153da" />


### Página Produto
**Objetivo da tela:** Permitir ao usuário visualizar detalhes do produto e realizar a seleção de opções antes da compra.


**Elementos e suas funções:**
* **Nome e Preço do Produto:** Informações principais para decisão de compra.
* **Descrição:** Destaca os benefícios e características do produto.
* **Seleção de Tamanho e Cor:** Personalização da escolha do item.
* **Botão “Adicionar ao Carrinho”:** Inicia o processo de compra.
* **Botões de navegação (Catálogo, Carrinho, Finalizar Compra):** Mantêm o fluxo de navegação.

<img width="1222" height="689" alt="produto" src="https://github.com/user-attachments/assets/f43ff852-c849-4f54-9325-e943afbc09e7" />


### Página Carrinho
**Objetivo da tela:** Exibir os itens selecionados e permitir ajustes antes da finalização da compra.


**Elementos e suas funções:**
* **Resumo do Item (Nome, Tamanho, Cor, Preço):** Confirmação do que foi adicionado.
* **Botão “Remover”:** Permite excluir o item do carrinho.
* **Resumo do Pedido (Subtotal, Frete, Descontos, Total):** Transparência nos custos.
* **Botão “Finalizar Compra”:** Avança para o checkout.

<img width="1216" height="531" alt="carrinho" src="https://github.com/user-attachments/assets/06452578-9e0c-4f7a-83de-25e24b302501" />


### Página Checkout
**Objetivo da tela:** Concluir a compra com confirmação de endereço, pagamento e revisão do pedido.


**Elementos e suas funções:**
* **Endereço de Entrega:** Confirmação ou alteração do local de envio.
* **Opções de Pagamento (Cartão, Boleto, Pix):** Flexibilidade para o cliente.
* **Revisão do Pedido:** Recapitulação dos itens e valores.
* **Botão “Confirmar Compra”:** Finaliza a transação.

<img width="1218" height="725" alt="checkout" src="https://github.com/user-attachments/assets/452b7d78-34c0-434c-b7db-967b35b2caad" />


***
