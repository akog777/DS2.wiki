## Cenário de negócio / Concepção:

### Problema / Oportunidade
Clientes reclamam de falta de informação de estoque, erros no tamanho/cor na hora do pedido e demora para saber o status da compra. A loja física atende bem, mas perde vendas online por processos manuais.

### Justificativa da demanda
Um sistema web centraliza catálogo, estoque, pedido e pagamento, reduz erros, aumenta conversão e permite acompanhar as vendas em tempo real.

### Descrição sucinta do produto
Aplicação web responsiva onde o cliente navega pelo catálogo, filtra por tamanho/cor, adiciona itens ao carrinho e finaliza a compra. Funcionário cadastra produtos, controla estoque e gerencia pedidos. Integra com um gateway de pagamento.

### Clientes, usuários e envolvidos

	•	Cliente (usuário final)
	•	Funcionário (cadastro de produto/estoque e atendimento)
	•	Gerente (relatórios e promoções)
	•	Gateway de Pagamento (sistema externo)
	•	Transportadora (opcional, para status de entrega)

### Principais critérios de qualidade

	•	Usabilidade: navegação simples, filtros claros, checkout em poucos passos.
	•	Desempenho: páginas < 2s em condições normais; busca de produtos rápida.
	•	Confiabilidade: não perder pedidos; logs de auditoria.
	•	Segurança: LGPD, senhas com hash, dados de cartão só no gateway.
	•	Disponibilidade: 99% no horário comercial; recuperação em falhas.
	•	Portabilidade/Responsividade: funciona bem em celular e desktop.
	•	Manutenibilidade: código modular; integração via API para pagamentos.


## Modelo de caso de uso:
### Atores
* Cliente
* Funcionário
* Gerente
* Gateway de Pagamento (ator externo)

### Casos de uso por ator (resumo)

**Cliente**
1. Cadastrar-se – informa dados básicos e cria conta.
1. Autenticar-se – faz login.
1. Navegar Catálogo – lista/filtra por categoria, tamanho, cor, preço.
1. Adicionar ao Carrinho – escolhe variação (tamanho/cor).
1. Remover/Alterar Quantidades – ajusta itens no carrinho.
1. Finalizar Compra (Checkout) – confirma endereço, frete, pagamento.
1. Acompanhar Pedido – vê status (processando, enviado…).
1. Solicitar Troca/Devolução – abre solicitação pós-venda (opcional).

**Funcionário**
1. Cadastrar Produto – nome, descrição, preço, fotos, variações.
1. Atualizar Estoque – entrada/saída por variação (tamanho/cor).
1. Gerenciar Pedidos – muda status, registra observações.
1. Aprovar Troca/Devolução – analisa solicitação e executa.

**Gerente**
1. Gerar Relatórios – vendas por período, produtos mais vendidos.
1. Gerenciar Promoções – cupons, descontos, campanhas.

**Gateway de Pagamento (externo)**
1. Processar Pagamento – autoriza/nega transações.
1. Relações <<include>> e << extend >> (idéia geral).
* Finalizar Compra << include >> Calcular Frete, Calcular Total, Processar Pagamento.
* Finalizar Compra << extend >> Aplicar Cupom (opcional).
* Gerenciar Pedidos << extend >> Aprovar Troca/Devolução (quando houver solicitação).

### Caso de Uso Crítico(Completo) 
[Baixar planilha](https://github.com/akog777/DS2/raw/main/usercase_critico.xlsx)

Regras de negócio (essenciais e simples)
* RB1: Cada produto possui variações por tamanho e cor; o estoque é por variação.
* RB2: Cupom pode ter validade, uso único por cliente e valor mínimo de compra.
* RB3: Dados de cartão não são armazenados pelo sistema; apenas pelo gateway.
* RB4: Pedido só muda para “Processando” com pagamento autorizado.

### Diagrama de Caso de Uso
<img width="728" height="1147" alt="diagrama_usercase" src="https://github.com/user-attachments/assets/6f54f22c-6f0c-4e1b-b682-6285001c4790" />
