## **Diagrama de Pacotes (Modelo em MVC Estendido)**

A arquitetura do sistema de E-commerce segue o padrão **MVC estendido**, incorporando as camadas de **Serviços** e **Infraestrutura**.


O modelo foi projetado para garantir **baixo acoplamento (Low Coupling)**:  
- A *View* não conhece a *Infraestrutura*.  
- O *Domínio* é completamente independente da forma como os dados são persistidos.

![Image](https://github.com/user-attachments/assets/ba93cfa7-5204-450d-8618-fc1174cd20c9)


---

## **Visão Geral dos Pacotes (Camadas)**
A arquitetura é organizada em quatro pacotes principais:


## 1. **Pacote: `com.ecommerce.view` (Camada de Apresentação)**

### **Responsabilidade**
* Interagir com o usuário final (Cliente, Funcionário, Gerente).  
* Não contém regras de negócio complexas.

### **Conteúdo**
- **Pages:** Telas do protótipo definido no TG2  
  (Página Inicial, Detalhes do Produto, Carrinho, Checkout)
- **Assets:**  
  - Estilos (CSS)  
  - Imagens  
  - Scripts de frontend

### **Dependência**
* Envia requisições para o pacote **controller**.

---

## 2. **Pacote: `com.ecommerce.controller` (Camada de Controle/Aplicação)**

### **Responsabilidade**
* Funciona como o *orquestrador* do sistema.  
* Implementa o padrão **GRASP Controller**.

### **Ações**
- Recebe dados da *View*  
- Valida informações  
- Encaminha para o *Domínio* ou *Infraestrutura*

### **Conteúdo**
- `ControladorCompra` – Coordena o fluxo de checkout  
- `ControladorProduto` – Gerencia cadastro/edição de produtos  
- `ControladorRelatorio` – Atende solicitações do Gerente  
- **DTOs** – Objetos simples para troca de dados View ↔ Controller

---

## 3. **Pacote: `com.ecommerce.model` (Camada de Domínio)**

### **Responsabilidade**
* Contém as **entidades** e **regras de negócio essenciais**.  
* Implementa o padrão **GRASP Information Expert**.

### **Conteúdo**
**Entidades:**
- Cliente  
- Produto  
- VariacaoProduto  
- Carrinho  
- Pedido  
- Pagamento  

**Regras de Negócio:**
- Validação de estoque (RB01)  
- Cálculo do total do pedido  
- Regras de cupom (RB02)

### **Característica Chave**
* **Não depende de nenhum outro pacote**  
(Isolamento completo do domínio)

---

## 4. **Pacote: `com.ecommerce.infrastructure` (Camada de Infraestrutura e Dados)**

### **Responsabilidade**
* Conexão com serviços externos como **BD** e **APIs**.  
* Usa os padrões **Pure Fabrication** e **Protected Variations**.

### **Conteúdo**
- **Repositories (DAO):**  
  - `PedidoRepository`  
  - `ProdutoRepository`
- **GatewayPagamentoImpl:**  
  Implementação concreta para gateways externos (Stripe, PayPal)
- **ServicoEmail:**  
  Envio de e-mails transacionais

---

## **Fluxo de Dependência entre as Camadas**

| Fluxo | Descrição | Exemplo |
|-------|-----------|---------|
| **View → Controller** | A interface chama o controlador. | Usuário clica em *Finalizar Compra*. |
| **Controller → Model** | Criação/manipulação de entidades do domínio. | Controller cria `Pedido`. |
| **Controller → Infrastructure** | Serviço externo ou persistência. | Chama Gateway de Pagamento ou Repository. |
| **Infrastructure → Model** | Banco salva/recupera objetos do modelo. | `ProdutoRepository` salva `Produto`. |

---

## **Resumo**
A arquitetura em camadas garante:
- Baixo acoplamento  
- Organização lógica clara  
- Fácil manutenção  
- Independência do domínio  
- Facilidade para troca de infraestrutura (BD, gateway, etc.)

