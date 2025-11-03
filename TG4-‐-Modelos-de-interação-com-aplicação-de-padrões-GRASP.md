TG4 – Modelos de interação com aplicação de padrões GRASP

Disciplina: Desenvolvimento de Sistemas II
Sistema: E-commerce – Processo de Finalização de Compra

1. Diagrama de Sequência de Projeto

O diagrama de sequência abaixo representa o caso de uso principal “Finalizar Compra”, que descreve o fluxo de interação entre o cliente e os componentes do sistema durante o processo de checkout.

@startuml
title Diagrama de Sequência: Finalizar Compra

actor Cliente as Cliente
participant "Página de Checkout" as PaginaCheckout
participant "ControladorCompra" as ControladorCompra
participant "Carrinho" as Carrinho
participant "Estoque" as Estoque
participant "GatewayPagamento" as GatewayPagamento
participant "Pedido" as Pedido
participant "Pagamento" as Pagamento

Cliente -> PaginaCheckout: 1. Iniciar finalização da compra
PaginaCheckout -> ControladorCompra: 2. Finalizar compra com dados do cliente e itens do carrinho
ControladorCompra -> Carrinho: 3. Obter itens do carrinho
Carrinho --> ControladorCompra: 4. Retornar itens do carrinho
ControladorCompra -> Estoque: 5. Verificar disponibilidade de estoque para os itens
Estoque --> ControladorCompra: 6. Confirmar que o estoque está disponível
ControladorCompra -> Cliente: 7. Validar dados do cliente
Cliente --> ControladorCompra: 8. Retornar dados do cliente validados
ControladorCompra -> GatewayPagamento: 9. Processar pagamento com total e forma de pagamento
GatewayPagamento --> ControladorCompra: 10. Confirmar que o pagamento foi processado com sucesso
ControladorCompra -> Pedido: 11. Criar pedido com itens e dados do cliente
Pedido -> Pagamento: 12. Criar pagamento com total e forma de pagamento
Pagamento --> Pedido: 13. Confirmar que o pagamento foi criado
Pedido --> ControladorCompra: 14. Retornar pedido criado
ControladorCompra -> PaginaCheckout: 15. Confirmar compra com ID do pedido e status
PaginaCheckout -> Cliente: 16. Exibir confirmação de que a compra foi finalizada com sucesso
@enduml


O diagrama evidencia as interações principais entre os componentes do sistema:

O Cliente inicia a finalização da compra.

O ControladorCompra atua como coordenador do caso de uso, validando dados, consultando estoque, processando o pagamento e gerando o pedido.

Classes de domínio como Carrinho, Estoque, Pedido e Pagamento executam suas respectivas responsabilidades.

O GatewayPagamento representa a integração com um serviço externo.

2. Aplicação dos Padrões GRASP

A seguir, os principais padrões GRASP (General Responsibility Assignment Software Patterns) aplicados no design do sistema e observados no diagrama:

Padrão GRASP	Classe / Objeto	Descrição da aplicação	Justificativa / Benefício
Controller	ControladorCompra	Coordena o fluxo do caso de uso “Finalizar Compra”.	Centraliza a lógica de aplicação, separando a interface da lógica de negócio.
Information Expert	Carrinho, Estoque, Pedido, Pagamento	Cada classe executa tarefas relacionadas às informações que ela possui (ex: Carrinho conhece seus itens; Estoque conhece as quantidades; Pedido conhece o total e o status).	Promove coesão alta e delega responsabilidades a quem tem os dados.
Creator	ControladorCompra cria Pedido e Pagamento.	O controlador recebe os dados necessários e é responsável por criar os objetos que agregam essas informações.	Facilita a criação centralizada e coerente de objetos complexos.
Low Coupling	Todas as classes	As dependências são bem delimitadas: o controlador se comunica com classes de domínio e serviços externos sem dependência direta entre elas.	Reduz impacto de mudanças e facilita manutenção.
High Cohesion	Carrinho, Pedido, Pagamento, Estoque	Cada classe possui uma responsabilidade única e bem definida.	Melhora clareza, reutilização e facilidade de evolução do sistema.
Pure Fabrication	GatewayPagamento	Classe de serviço que representa integração externa (não faz parte direta do domínio).	Mantém baixo acoplamento com serviços de terceiros e separa infraestrutura da lógica de negócio.
Indirection	ControladorCompra	Atua como intermediário entre interface (Página de Checkout) e objetos de domínio.	Evita dependência direta entre a interface e as classes de negócio.
Protected Variations	GatewayPagamento (via interface ou API externa)	A variação de provedores de pagamento é protegida através de abstração.	Facilita substituição de meios de pagamento sem afetar o resto do sistema.
3. Descrição e Justificativas dos Padrões
Controller

O padrão Controller foi aplicado na classe ControladorCompra, responsável por receber e coordenar todas as mensagens do caso de uso “Finalizar Compra”.
Ele intermedia a comunicação entre a camada de interface (PáginaCheckout) e as classes de domínio (Carrinho, Estoque, Pedido, Pagamento).
Com isso, evita-se que a interface assuma responsabilidades de negócio, mantendo uma arquitetura mais limpa e modular.

Information Expert

Cada entidade conhece e gerencia suas próprias informações:

Carrinho sabe quais itens contém;

Estoque conhece a disponibilidade;

Pedido conhece os itens, valores e status;

Pagamento conhece o valor e o método de pagamento.
Atribuir as responsabilidades aos experts naturais das informações aumenta a coesão e reduz a duplicação de lógica.

Creator

O ControladorCompra aplica o padrão Creator ao criar objetos Pedido e Pagamento, pois ele possui todas as informações necessárias (itens, cliente, total, método de pagamento).
Essa escolha simplifica o processo de criação e garante integridade dos dados.

Low Coupling / High Cohesion

Cada classe do sistema executa um papel específico e independente.
O baixo acoplamento facilita futuras modificações (por exemplo, trocar o serviço de pagamento).
A alta coesão garante que cada componente seja focado em sua responsabilidade (ex: Pedido gerencia apenas dados do pedido).

Pure Fabrication

O GatewayPagamento é uma classe artificial (não faz parte direta do domínio da compra), criada para encapsular a comunicação com o serviço externo de pagamentos.
Isso protege o restante do sistema de detalhes técnicos externos e mantém o acoplamento baixo.

Indirection

O ControladorCompra serve como ponto de mediação entre camadas, evitando que a interface (Página de Checkout) tenha que interagir diretamente com o modelo de domínio.
Isso segue o princípio de inversão de dependência e melhora a manutenibilidade.

Protected Variations

Como o processo de pagamento pode variar (ex: cartões, Pix, PayPal), o padrão Protected Variations é usado através do GatewayPagamento.
O sistema define uma interface ou camada de abstração, protegendo o restante da aplicação de mudanças nos provedores externos.

4. Conclusão

A aplicação dos padrões GRASP no caso de uso “Finalizar Compra” resultou em um design flexível, coeso e com baixo acoplamento, permitindo evolução do sistema sem comprometer sua integridade.
O diagrama de sequência reflete claramente o papel de cada componente e demonstra a importância da separação entre controle, domínio e serviços externos.