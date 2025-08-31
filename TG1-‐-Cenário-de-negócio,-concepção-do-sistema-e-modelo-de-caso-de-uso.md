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

Identificar casos de uso de negócio por ator (cumprir metas do usuário);
Descrever os casos de uso de forma resumida;
Descrever 1 caso de uso crítico/mais importante do sistema de forma completa;


<img width="728" height="1147" alt="diagrama_usercase" src="https://github.com/user-attachments/assets/6f54f22c-6f0c-4e1b-b682-6285001c4790" />
