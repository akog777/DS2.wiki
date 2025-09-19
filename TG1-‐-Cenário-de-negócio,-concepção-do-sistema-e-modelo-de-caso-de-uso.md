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

### Cliente

### 1.1. Cadastrar-se

**Fluxo Principal:**

1. O cliente acessa a página de cadastro.
1. O cliente preenche o formulário com nome, e-mail, senha, CPF e endereço.
1. O cliente clica em "Criar conta".
1. O sistema valida os dados (formato do e-mail, força da senha, etc.).
1. O sistema cria a nova conta de usuário.
1. O sistema envia um e-mail de confirmação para o cliente.
1. O sistema redireciona o cliente para a página inicial ou para a área logada.

**Cenários Alternativos:**

1. **CA1.1. E-mail já cadastrado:** O sistema exibe uma mensagem de erro informando que o e-mail já está em uso.
1. **CA1.2. Dados inválidos:** O sistema destaca os campos com erros (ex: CPF inválido, senha fraca) e exibe mensagens de orientação.

### 1.2. Autenticar-se

**Fluxo Principal:**

1. O cliente acessa a página de login.
1. O cliente informa o e-mail e a senha.
1. O cliente clica em "Entrar".
1. O sistema valida as credenciais.
1. O sistema autentica o cliente e redireciona para a página inicial ou para a página de onde veio.

**Cenários Alternativos:**

1. **CA2.1. Credenciais incorretas:** O sistema exibe uma mensagem de erro genérica como "E-mail ou senha incorretos".
1. **CA2.2. Senha esquecida:** O cliente clica em "Esqueci minha senha" e o sistema inicia o fluxo de recuperação de senha (envio de e-mail com link para redefinir).

### 1.3. Finalizar Compra (Checkout)

**Fluxo Principal:**

1. O cliente clica em "Finalizar Compra" no carrinho.
1. O sistema solicita a confirmação do endereço de entrega.
1. O cliente confirma o endereço.
1. O sistema calcula as opções de frete (prazo e custo).
1. O cliente seleciona o método de frete.
1. O cliente escolhe o método de pagamento (cartão de crédito, Pix, etc.).
1. O sistema envia a solicitação de pagamento ao Gateway de Pagamento.
1. O Gateway de Pagamento processa a transação e retorna o status.
1. O sistema, após receber a confirmação do pagamento, atualiza o status do pedido para "Pagamento Aprovado".
1. O sistema exibe a página de confirmação de pedido e envia um e-mail com os detalhes da compra.

**Cenários Alternativos:**

1. **CA3.1. Aplicar cupom de desconto:** O cliente digita um código de cupom antes de finalizar a compra e o sistema recalcula o valor total.
1. **CA3.2. Pagamento rejeitado:** O Gateway de Pagamento retorna uma falha e o sistema informa o cliente, oferecendo a opção de tentar outro método de pagamento.
1. **CA3.3. Estoque insuficiente:** O sistema detecta que um item no carrinho não tem mais estoque e avisa o cliente, removendo o item do carrinho ou ajustando a quantidade.


### Funcionário

## 2.1. Cadastrar Produto

**Fluxo Principal:**

1. O funcionário acessa a área de administração e seleciona a opção "Cadastrar Produto".
1. O funcionário preenche os campos com nome, descrição, preço, categoria, e adiciona imagens.
1. O funcionário define as variações (tamanho, cor, etc.) e o estoque inicial para cada uma.
1. O funcionário clica em "Salvar".
1. O sistema valida as informações e registra o novo produto no banco de dados.
1. O sistema exibe uma mensagem de sucesso.

**Cenários Alternativos:**

1. **CA4.1. Dados obrigatórios ausentes:** O sistema impede o salvamento e destaca os campos que precisam ser preenchidos.
1. **CA4.2. SKU duplicado:** Se houver um código de produto (SKU) já existente, o sistema informa o erro e solicita a correção.


## 2.2. Gerenciar Pedidos

**Fluxo Principal:**

1. O funcionário acessa a lista de pedidos.
1. O funcionário seleciona um pedido para visualizar os detalhes.
1. O funcionário embala o pedido e clica em "Alterar status".
1. O funcionário muda o status do pedido de "Pagamento Aprovado" para "Em Separação".
1. O funcionário adiciona o código de rastreamento do envio.
1. O funcionário altera o status do pedido para "Enviado".
1. O sistema atualiza o status do pedido e notifica o cliente por e-mail.

**Cenários Alternativos:**

1. **CA5.1. Cancelar pedido:** O funcionário seleciona a opção de cancelar e informa o motivo, atualizando o status para "Cancelado" e notificando o cliente.
1. **CA5.2. Erro de envio:** O funcionário registra uma observação no pedido sobre o problema e mantém o status como "Em Separação".


### Gerente

## 3.1. Gerar Relatórios

**Fluxo Principal:**

1. O gerente acessa a área de relatórios.
1. O gerente seleciona o tipo de relatório (ex: "Vendas por Período").
1. O gerente define o intervalo de datas.
1. O gerente clica em "Gerar Relatório".
1. O sistema processa os dados e exibe o relatório na tela (ou oferece a opção de download em um formato como PDF ou CSV).

**Cenários Alternativos:**

1. **CA6.1. Dados indisponíveis:** Se não houver dados para o período selecionado, o sistema exibe uma mensagem informando que o relatório está vazio.
1. **CA6.2. Filtros avançados:** O gerente pode selecionar filtros adicionais (ex: "filtrar por categoria de produto" ou "por tipo de frete") para refinar a pesquisa.


### Gateway de Pagamento (Externo)

## 4.1. Processar Pagamento

**Fluxo Principal:**

1. O sistema da loja virtual envia uma solicitação de pagamento para o Gateway, incluindo os detalhes da transação (valor, dados do cartão, etc.).
1. O Gateway valida os dados e se comunica com a instituição financeira.
1. A instituição financeira aprova ou nega a transação.
1. O Gateway retorna o status da transação (sucesso ou falha) para o sistema da loja virtual.

**Cenários Alternativos:**

1. **CA7.1. Pagamento negado:** O Gateway retorna a falha, informando o motivo (ex: "cartão sem limite", "dados inválidos").
1. **CA7.2. Erro de comunicação:** Se a comunicação com a instituição financeira falhar, o Gateway pode retornar um status de erro genérico para que o cliente tente novamente.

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
