# 🧱 Arquitetura – Diagrama de Componentes (Visão de Alto Nível)

Este documento apresenta o **diagrama de componentes de alto nível** do sistema **DS2**, baseado nos artefatos anteriores (TG1 a TG4).  
A arquitetura segue o padrão **3 camadas (N-Tier)**:  
**Interface do Usuário → Lógica de Negócio → Gerenciamento de Dados**

---

## 📊 Visão Geral da Arquitetura

### **Diagrama de Componentes**
![Imagem do WhatsApp de 2025-11-16 à(s) 22 49 24_c49683f9](https://github.com/user-attachments/assets/d4e7e059-c7a3-44d6-9f46-fc2cd2f5a9e7)

---

## Descrição dos Componentes

### 1. **Interface do Usuário (UI)**  
Responsável por **exibir informações** e **capturar ações** do usuário.

- **Depende de:** Lógica de Negócio  
- **Motivo:**  
  A UI não deve implementar regras de negócio.  
  Ela apenas solicita operações e recebe dados para exibição.

---

### 2. **Lógica de Negócio**  
Camada central onde ficam as **regras de negócio**, validações e processamento.  
Segue princípios GRASP (Baixo Acoplamento, Alta Coesão etc.).

- **Depende de:** Gerenciamento de Dados  
- **Motivo:**  
  A Lógica define *o que* deve ser persistido, sem conhecer *como* isso é persistido.

---

### 3. **Gerenciamento de Dados**  
Responsável pela **persistência** e **recuperação** de dados (ex.: banco de dados).

- **Usado por:** Lógica de Negócio  
- **Motivo:**  
  Isola detalhes técnicos como SQL, ORM, drivers etc.  
  Permite trocar o SGBD sem alterar outras camadas.

---

## Tabela Resumo dos Componentes

| Componente                 | Função Principal                                                | Conexão/Dependência               | Motivo da Conexão |
|---------------------------|------------------------------------------------------------------|-----------------------------------|--------------------|
| **Interface do Usuário**  | Exibir dados e coletar ações do usuário                          | Depende → Lógica de Negócio       | UI não possui lógica; apenas chama serviços |
| **Lógica de Negócio**     | Implementa regras, validações e fluxo do sistema                 | Depende → Gerenciamento de Dados  | Camada central decide o que salvar/carregar |
| **Gerenciamento de Dados**| Persistência e recuperação dos dados                             | Usado pela Lógica de Negócio      | Isola tecnologia do repositório de dados |

---

## Justificativa das Conexões

### **UI → Lógica de Negócio**
- Mantém a interface limpa e sem regras de negócio.  
- Permite reutilização da lógica por outras interfaces (mobile, API etc.).

### **Lógica de Negócio → Gerenciamento de Dados**
- A lógica determina quais dados devem ser persistidos, mas não como.  
- Mantém baixo acoplamento entre regras e tecnologia de banco.

---

## Princípios de Design Aplicados

- **Alta Coesão:** cada camada possui uma responsabilidade clara.
- **Baixo Acoplamento:** alterações em uma camada não quebram as demais.
- **Separação de Responsabilidades (SoC):** divisão clara entre apresentação, regras e dados.
- **Reutilização:** a camada de negócio pode ser usada por múltiplas interfaces.

