# TG6 – Descrição da Arquitetura do Sistema  
## Diagrama de Pacotes

A arquitetura do sistema foi representada por meio de um **Diagrama de Pacotes UML**, conforme solicitado no TG6. Esse tipo de diagrama permite visualizar os principais módulos do sistema e as dependências entre eles, fornecendo uma visão clara e organizada da estrutura global do software.

Para este projeto, adotamos uma **Arquitetura em Camadas**, separando o sistema em módulos de responsabilidade distinta. Cada camada foi representada como um **pacote**, contendo internamente os componentes relacionados (classes, interfaces e serviços), mas sem detalhá-los no diagrama, uma vez que o objetivo é mostrar apenas a organização de alto nível.

---

## Camadas (Pacotes) da Arquitetura

### **1. `apresentacao` (UI)**
Responsável pela interação com o usuário.  
Contém as telas, controladores e elementos que realizam a comunicação entre o usuário e o sistema.  
Depende da camada de **servico** para acessar as funcionalidades de negócio.

---

### **2. `servico` (Aplicação)**
Camada intermediária responsável pela orquestração das operações.  
Recebe requisições da camada de **apresentacao** e coordena a execução das regras de negócio presentes no domínio.  
Depende da camada de **dominio**.

---

### **3. `dominio`**
Representa o núcleo do sistema, contendo as regras de negócio, entidades e lógica essencial.  
Nesta arquitetura, o pacote **dominio** realiza chamadas para a camada de **persistencia**, uma vez que precisa armazenar ou recuperar informações do banco de dados.  
Esse fluxo segue o que foi orientado pelo professor.

---

### **4. `persistencia` (Infraestrutura)**
Contém os mecanismos de acesso a dados: repositórios, DAOs e adaptadores de infraestrutura.  
Atende às solicitações do domínio quanto à leitura e gravação de informações.

---

## Dependências entre Pacotes

As dependências da arquitetura seguem o seguinte fluxo:

**apresentacao → servico → dominio → persistencia**

Esse fluxo garante:

- Separação clara de responsabilidades  
- Baixo acoplamento entre as partes  
- Facilidade de manutenção e evolução do sistema  
- Alinhamento com arquiteturas tradicionais em camadas  

---

## Diagrama de Pacotes

Abaixo está o Diagrama de Pacotes representando visualmente a organização descrita acima:

<img width="1985" height="3207" alt="diag_pacotes" src="https://github.com/user-attachments/assets/2b7fc8f1-0422-4bf3-acc2-73c7811e7334" />
