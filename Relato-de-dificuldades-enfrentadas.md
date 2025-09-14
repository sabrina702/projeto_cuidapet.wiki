## Relato de dificuldades enfrentadas e soluções adotadas

Durante o desenvolvimento do projeto **CuidaPet**, a principal dificuldade encontrada foi a **separação de responsabilidades entre as camadas do padrão MVC (Model-View-Controller)**.  
No início, havia confusão sobre em qual parte do código deveriam ficar determinadas lógicas, como por exemplo o cálculo de descontos, o controle de sessão e a interação com o usuário.

**Solução adotada:**  
Essa dificuldade foi superada com a reorganização do código, distribuindo de forma mais clara as responsabilidades:
- **Models** passaram a conter apenas os dados e regras de negócio (ex.: Carrinho, Cliente, Sessao, FormPagamento).  
- **Controllers** ficaram responsáveis pela lógica do sistema e pela mediação entre Models e Views (ex.: ClienteController, FuncionarioController).  
- **Views** ficaram restritas à interação com o usuário por meio de menus e opções no terminal.  

Essa decisão trouxe maior clareza, facilitou a manutenção e deixou o código mais próximo das boas práticas de Programação Orientada a Objetos.
