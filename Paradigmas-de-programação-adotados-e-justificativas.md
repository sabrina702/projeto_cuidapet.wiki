## 1. Visão Geral

O projeto segue boas práticas de engenharia de software, utilizando:
- **Orientação a Objetos:** classes, encapsulamento, herança e polimorfismo.
- **Modularização:** separação de responsabilidades em arquivos e funções específicas.
- **MVC conceitual:**  
  - **Models:** representam os dados e regras de negócio.  
  - **Controllers:** lidam com a lógica de operação do sistema.  
  - **Views:** apresentam interface para o usuário.  

---

## 2. Diagrama de Classes (Models)
### Classes Principais:
- **Item (abstract)** → Pai de Produto e Servico  
- **Produto** → herda Item  
- **Servico** → herda Item  
- **Carrinho** → contém itens do tipo Item  
- **Cliente** → possui um Carrinho  
- **Funcionario** → controla vendas  
- **Sessao** → registra clientes atendidos e faturamento total  
- **FormPagamento** → aplica desconto de acordo com a forma de pagamento  

### Relacionamentos importantes:
- **Herança:** `Item <|-- Produto`, `Item <|-- Servico`  
- **Composição:** `Cliente *-- Carrinho`  
- **Agregação:** `Carrinho o-- Item`  
- **Dependência:** `Cliente` e `Funcionario` utilizam `FormPagamento` e `Sessao`

<img width="1062" height="628" alt="Diagrama de Classe 1" src="https://github.com/user-attachments/assets/50b6f3e3-3998-4bdb-850c-2089c6ed5f3b" />
