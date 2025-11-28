## 3.2 Descrição geral do diagrama
O diagrama de componentes abaixo representa a modularização do sistema, mostrando os principais componentes de software, suas interfaces e as dependências entre eles.

A visão é de alto nível e foca em como o **frontend**, o **API Gateway**, os **serviços de negócio** (Catálogo, Pedido, Autenticação, Pagamentos, Notificações), os **adapters externos** e a **camada de persistência** colaboram para entregar as funcionalidades da plataforma.

---

<img width="1320" height="1156" alt="diag_comp" src="https://github.com/user-attachments/assets/781e847f-6310-494d-9770-63cb2396eeb2" />

## 3.3 Descrição dos Componentes

### 1. Web UI / Mobile UI (Front-end)
Responsável pela interação com o usuário, exibindo páginas e capturando ações (busca, login, checkout, visualização de produtos).

- *Interfaces utilizadas:* API Gateway (REST/GraphQL)
- *Depende de:* API Gateway
- *Motivo:* todo estado e regras de negócio estão nos serviços; a UI apenas consome APIs.

---

### 2. API Gateway
Ponto de entrada unificado do sistema. Realiza roteamento, autenticação leve, rate limit e redirecionamento das chamadas para cada serviço.

- *Interface exposta:* API REST/GraphQL
- *Interfaces utilizadas:* Auth Service, Catalog Service, Order Service, Checkout/Payment Service
- *Motivo:* centraliza autenticação, versionamento e desacopla o frontend dos serviços internos.

---

### 3. Auth Adapter / Auth Service
Responsável pela autenticação e autorização: validação de tokens, emissão/renovação e integração com Identity Providers externos.

- *Interface exposta:* Serviço de Autenticação
- *Usado por:* API Gateway
- *Motivo:* concentrar regras de segurança, evitando que cada serviço implemente autenticação por conta própria.

---

### 4. Catalog Service
Responsável pelo gerenciamento do catálogo de produtos: busca, filtros, categorias e detalhes.

- *Interface exposta:* Serviço de Catálogo
- *Interfaces utilizadas:* Database
- *Motivo:* isolamento do domínio de produtos e possibilidade de escalar independentemente.

---

### 5. Order Service
Gerencia pedidos, histórico e status. Centraliza toda a lógica relacionada ao ciclo de vida dos pedidos.

- *Interface exposta:* Serviço de Pedidos
- *Interfaces utilizadas:* Database, Checkout/Payment Service
- *Motivo:* organizar a lógica de pedidos usada por checkout, notificações e relatórios.

---

### 6. Checkout / Payment Service
Executa o fluxo de finalização do pedido, cálculo, confirmação e comunicação com meios de pagamento.

- *Interface exposta:* Serviço de Pagamento
- *Interfaces utilizadas:* Order Service, Payment Gateway Adapter
- *Motivo:* encapsular lógica financeira sensível e abstrair integrações externas de pagamento.

---

### 7. Payment Gateway Adapter
Adaptador para provedores externos como Stripe, PayPal etc.

- *Interface exposta:* API de Pagamento Externo
- *Usado por:* Checkout / Payment Service
- *Motivo:* troca de provedores sem alterar a lógica do serviço interno.

---

### 8. Notification Service
Responsável por envio de e-mail, SMS ou push (confirmação de pedido, alerta de falha, recibos).

- *Interface exposta:* Serviço de Notificações
- *Interfaces utilizadas:* Email/SMS Provider Adapter
- *Motivo:* desacoplar lógica de mensagens do restante dos serviços.

---

### 9. Email/SMS Provider Adapter
Implementação concreta de provedores de mensagens externas.

- *Interface exposta:* API de Envio de Mensagens
- *Usado por:* Notification Service
- *Motivo:* possibilitar troca de fornecedores sem alterar o serviço de notificações.

---

### 10. Reporting Service
Executa consultas analíticas, processamento de dados e geração de relatórios.

- *Interface exposta:* Serviço de Relatórios
- *Interfaces utilizadas:* Database e Storage
- *Motivo:* separar o processamento analítico da carga transacional do sistema.

---

### 11. Database / Storage
Responsável pela persistência de dados (SQL/NoSQL) e armazenamento de arquivos estáticos (imagens, relatórios, assets).

- *Interfaces expostas:* Repositórios utilizados por Catalog, Order, User, Reporting
- *Usado por:* Serviços de negócio
- *Motivo:* centralizar persistência e permitir abstração via repositórios/DAOs.

---

### 12. External Providers
Serviços externos necessários para funcionamento da plataforma (pagamento, e-mail, SMS).

- *Usado por:* Payment Gateway Adapter e Email/SMS Provider Adapter
- *Motivo:* fornecer funcionalidades essenciais por meio de integrações terceiras.

---

## 3.4 Tabela Resumo dos Componentes

| Componente                     | Função Principal                                         | Interface(s) Exposta(s)                         | Depende de / Usa                               |
|-------------------------------|-----------------------------------------------------------|--------------------------------------------------|------------------------------------------------|
| Web UI / Mobile UI            | Interação com o usuário                                  | – (consome API Gateway)                         | API Gateway                                    |
| API Gateway                   | Roteamento, autenticação leve, entrada unificada         | API REST/GraphQL                                 | Auth, Catalog, Order, Checkout/Payment         |
| Auth Service                  | Autenticação e autorização                                | Serviço de Autenticação                          | User Service / Identity Provider               |
| Catalog Service               | Regras de catálogo                                       | Serviço de Catálogo                              | Database                                       |
| Order Service                 | Gerenciamento de pedidos                                 | Serviço de Pedidos                               | Database, Payment Service                      |
| Checkout / Payment Service    | Fluxo de pagamento e fechamento de pedido                | Serviço de Pagamento                             | Order Service, Payment Gateway Adapter         |
| Payment Gateway Adapter       | Integração com provedores externos                       | API externa de pagamento                         | Provedores de Pagamento                        |
| Notification Service          | Envio de e-mails / SMS / push                            | Serviço de Notificações                          | Email/SMS Provider Adapter                     |
| Email/SMS Provider Adapter    | Comunicação com provedores de mensagens                  | API de Envio                                     | Provedores de Mensagens                        |
| Reporting Service             | Relatórios e análises                                    | Serviço de Relatórios                            | Database, Storage                              |
| Database / Storage            | Persistência e armazenamento de arquivos                 | –                                                | –                                              |

---

## 3.5 Justificativa das Conexões

- **Frontend → API Gateway**  
  Toda comunicação passa pelo gateway, garantindo segurança, roteamento e isolamento dos serviços internos.

- **API Gateway → Serviços**  
  O gateway não implementa regras de negócio; ele apenas roteia chamadas e centraliza políticas de autenticação e versionamento.

- **Serviços de Negócio → Database / Storage**  
  Serviços acessam a persistência via repositórios/DAOs, mantendo baixo acoplamento com o banco e permitindo troca de tecnologia caso necessário.

- **Checkout/Payment → Payment Gateway Adapter**  
  O pagamento real ocorre por provedores externos; o adapter permite trocar Stripe, PayPal, etc., sem alterar o serviço.

- **Order Service → Notification Service (via eventos)**  
  Quando um pedido é criado/atualizado, o serviço de notificações dispara mensagens ao usuário.

- **Reporting Service → Database/Storage**  
  Mantém consultas analíticas fora da carga transacional.

---

## 3.6 Princípios de Design Aplicados

- **Alta Coesão:** cada serviço resolve um único domínio (Catálogo, Pedidos, Autenticação, Notificações).  
- **Baixo Acoplamento:** UI fala apenas com o Gateway; serviços falam com adapters abstratos.  
- **Separação de Responsabilidades:** clara divisão entre apresentação, orquestração, domínio, integração externa e persistência.  
- **Reutilização:** qualquer cliente (web, mobile, terceiros) pode consumir a API central sem alterar serviços internos.
