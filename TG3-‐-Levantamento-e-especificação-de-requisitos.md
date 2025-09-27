## Levantamento de requisitos:
### Artefatos usados:
* Casos de uso detalhados (Cliente, Funcionário, Gerente)
* Modelo de domínio
* Regras de negócio
* Prototipação das telas
* Documento complementar enviado


### Principais Requisitos Identificados:
* Cadastro e autenticação de clientes
* Navegação por catálogo com filtros
* Adição de produtos ao carrinho
* Finalização de compra com cálculo de frete e integração com gateway de pagamento
* Cadastro e gerenciamento de produtos e estoque por funcionários
* Acompanhamento e alteração de status de pedidos
* Geração de relatórios por gerentes
* Aplicação de promoções e cupons
* Segurança de dados e conformidade com LGPD


## Especificação de requisitos:
[especificacao_complementar.docx](https://github.com/user-attachments/files/22574632/especificacao_complementar.docx)

### Regras de Negócio:
* **RB01** – Estoque é controlado por variação de tamanho e cor.
* **RB02** – Cupom pode ter validade, uso único e valor mínimo de compra.
* **RB03** – Dados de cartão não são armazenados pelo sistema.
* **RB04** – Pedido só muda para “Processando” após pagamento autorizado.