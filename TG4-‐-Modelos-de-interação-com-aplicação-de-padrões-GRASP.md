## Diagrama de Sequência de Projeto

O diagrama de sequência abaixo representa o caso de uso principal “Finalizar Compra”, que descreve o fluxo de interação entre o cliente e os componentes do sistema durante o processo de checkout.

<img width="1944" height="684" alt="diag_seq" src="https://github.com/user-attachments/assets/e216137e-1c19-4083-836a-015af14c25b6" />

O diagrama evidencia as interações principais entre os componentes do sistema:

1. O **Cliente** inicia a finalização da compra.
2. O **ControladorCompra** atua como coordenador do caso de uso, validando dados, consultando estoque, processando o pagamento e gerando o pedido.
3. Classes de domínio como `Carrinho`, `Estoque`, `Pedido` e `Pagamento` executam suas respectivas responsabilidades.
4. O **GatewayPagamento** representa a integração com um serviço externo.

# Aplicação dos Padrões GRASP

A seguir, os principais padrões GRASP (General Responsibility Assignment Software Patterns) aplicados no design do sistema "Finalizar Compra".

## Resumo da Aplicação dos Padrões

| Padrão GRASP | Classe / Objeto | Descrição da Aplicação | Justificativa / Benefício |
| :--- | :--- | :--- | :--- |
| **Controller** | `ControladorCompra` | Coordena o fluxo do caso de uso “Finalizar Compra”. | Centraliza a lógica de aplicação, separando a interface da lógica de negócio. |
| **Information Expert** | `Carrinho`, `Estoque`, `Pedido`, `Pagamento` | Cada classe executa tarefas relacionadas às informações que ela possui (ex: `Carrinho` conhece seus itens; `Estoque` conhece as quantidades). | Promove coesão alta e delega responsabilidades a quem tem os dados. |
| **Creator** | `ControladorCompra` cria `Pedido` e `Pagamento`. | O controlador recebe os dados necessários e é responsável por criar os objetos que agregam essas informações. | Facilita a criação centralizada e coerente de objetos complexos. |
| **Low Coupling** | Todas as classes | As dependências são bem delimitadas: o controlador se comunica com classes de domínio e serviços externos sem dependência direta entre elas. | Reduz impacto de mudanças e facilita manutenção. |
| **High Cohesion** | `Carrinho`, `Pedido`, `Pagamento`, `Estoque` | Cada classe possui uma responsabilidade única e bem definida. | Melhora clareza, reutilização e facilidade de evolução do sistema. |
| **Pure Fabrication** | `GatewayPagamento` | Classe de serviço que representa integração externa (não faz parte direta do domínio). | Mantém baixo acoplamento com serviços de terceiros e separa infraestrutura da lógica de negócio. |
| **Indirection** | `ControladorCompra` | Atua como intermediário entre interface (`Página de Checkout`) e objetos de domínio. | Evita dependência direta entre a interface e as classes de negócio. |
| **Protected Variations** | `GatewayPagamento` (via interface) | A variação de provedores de pagamento é protegida através de abstração. | Facilita substituição de meios de pagamento sem afetar o resto do sistema. |

---

## Descrição e Justificativas dos Padrões

### Controller
O padrão **Controller** foi aplicado na classe `ControladorCompra`, responsável por receber e coordenar todas as mensagens do caso de uso “Finalizar Compra”.

* **Aplicação:** Ele intermedia a comunicação entre a camada de interface (`PáginaCheckout`) e as classes de domínio (`Carrinho`, `Estoque`, `Pedido`, `Pagamento`).
* **Benefício:** Evita-se que a interface assuma responsabilidades de negócio, mantendo uma arquitetura mais limpa e modular.

### Information Expert
Cada entidade conhece e gerencia suas próprias informações:

* `Carrinho` sabe quais itens contém.
* `Estoque` conhece a disponibilidade.
* `Pedido` conhece os itens, valores e status.
* `Pagamento` conhece o valor e o método de pagamento.

* **Benefício:** Atribuir as responsabilidades aos experts naturais das informações aumenta a coesão e reduz a duplicação de lógica.

### Creator
O `ControladorCompra` aplica o padrão **Creator** ao criar objetos `Pedido` e `Pagamento`.

* **Aplicação:** O controlador possui todas as informações necessárias (itens, cliente, total, método de pagamento) para a criação.
* **Benefício:** Essa escolha simplifica o processo de criação e garante a integridade dos dados desde o início.

### Low Coupling / High Cohesion
O sistema foi desenhado para que cada classe execute um papel específico e independente.

* **Low Coupling (Baixo Acoplamento):** Facilita futuras modificações (por exemplo, trocar o serviço de pagamento sem impactar a classe `Pedido`).
* **High Cohesion (Alta Coesão):** Garante que cada componente seja focado em sua responsabilidade (ex: `Pedido` gerencia apenas dados do pedido).

### Pure Fabrication
O `GatewayPagamento` é uma classe artificial (não faz parte direta do domínio da compra), criada para encapsular a comunicação com o serviço externo de pagamentos.

* **Aplicação:** É uma "fabricação pura" que serve como um tradutor entre o domínio e um serviço de infraestrutura.
* **Benefício:** Isso protege o restante do sistema de detalhes técnicos externos e mantém o acoplamento baixo.

### Indirection
O `ControladorCompra` serve como um ponto de **Indirection** (mediação) entre as camadas.

* **Aplicação:** Evita que a interface (`Página de Checkout`) tenha que interagir diretamente com o modelo de domínio (ex: `Estoque` ou `Pedido`).
* **Benefício:** Segue o princípio de inversão de dependência e melhora a manutenibilidade.

### Protected Variations
O processo de pagamento pode variar (ex: cartões, Pix, PayPal).

* **Aplicação:** O padrão **Protected Variations** é usado através do `GatewayPagamento`, que provavelmente implementa uma interface comum.
* **Benefício:** O sistema define uma camada de abstração, protegendo o restante da aplicação de mudanças nos provedores externos.

---

## Conclusão

A aplicação dos padrões GRASP no caso de uso “Finalizar Compra” resultou em um design flexível, coeso e com baixo acoplamento, permitindo a evolução do sistema sem comprometer sua integridade. A arquitetura demonstra claramente a importância da separação entre controle, domínio e serviços externos.