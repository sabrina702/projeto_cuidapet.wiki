## Padrões de Projeto Aplicados

No desenvolvimento do Sistema CuidaPet, foram aplicados padrões de projeto de forma conceitual para organizar a estrutura do código e facilitar a manutenção. O projeto segue principalmente o **padrão MVC (Model-View-Controller)**, separando claramente os **Models**, que armazenam e manipulam os dados do sistema; os **Controllers**, que gerenciam a lógica de negócio, como adicionar itens ao carrinho e registrar vendas; e as **Views**, que apresentam a interface para o usuário por meio de menus. Além disso, foram adotadas práticas de **orientação a objetos**, incluindo encapsulamento, herança e polimorfismo, e a **modularização**, dividindo funcionalidades em classes e funções específicas, promovendo reutilização de código e clareza estrutural. Embora não tenha sido utilizado um framework específico, a aplicação desses conceitos segue os princípios de padrões de projeto para sistemas de pequeno a médio porte.

## Diagrama de Classes (Controllers e Views)
- **Controllers:**  
  - `ClienteController` → lógica de produtos, serviços e carrinho  
  - `FuncionarioController` → lógica de registro de vendas e total do dia
- **Views / Menus:**  
  - `MenuCliente`  
  - `MenuFuncionario`  
  - `MenuItem`  

<img width="1062" height="628" alt="Diagrama de Classe 2" src="https://github.com/user-attachments/assets/fa175fc9-e402-4a0c-8717-63178e801504" />
