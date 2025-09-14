## Registro de decisões técnicas

Durante o desenvolvimento do projeto **CuidaPet**, algumas escolhas técnicas foram feitas para garantir organização, clareza e aderência aos conceitos de **Programação Orientada a Objetos (POO)**. As principais decisões foram:

- **Adoção do padrão MVC (Model-View-Controller):**  
  Optou-se por estruturar o projeto em três camadas principais: *Models* (dados e regras de negócio), *Controllers* (lógica e mediação) e *Views* (interação com o usuário).  
  Essa separação facilita a manutenção e amplia a clareza do código.

- **Uso de classes abstratas e herança:**  
  A classe `Item` foi definida como abstrata, permitindo que `Produto` e `Servico` herdem seus atributos e comportamentos básicos.  
  Essa decisão reduziu duplicação de código e favoreceu reutilização.

- **Aplicação de composição e agregação:**  
  O relacionamento de `Cliente` com `Carrinho` foi implementado por composição, enquanto o `Carrinho` com `Item` foi modelado como agregação.  
  Essa escolha reflete melhor a natureza dos relacionamentos no domínio.

- **Implementação de limite no carrinho:**  
  Definiu-se um limite de 3 itens no carrinho para simplificar a lógica de negócio e adequar-se às regras propostas no trabalho.

- **Centralização do cálculo de desconto:**  
  A lógica de desconto baseada na forma de pagamento foi encapsulada na classe `FormPagamento`.  
  Isso garante coesão, evitando repetição da lógica tanto em `Cliente` quanto em `Funcionario`.

- **Uso de sessões para controle de vendas:**  
  A classe `Sessao` foi criada para registrar clientes atendidos e o faturamento total.  
  Essa decisão permitiu uma visão consolidada da atividade do sistema.
