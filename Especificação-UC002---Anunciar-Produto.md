<h1> Especificação do caso de uso de venda de produtos por parte do vendedor </h1>

<h2> Aluno : Giancarlo Ponte Gamberi </h2>

<h3> Processo de negócio Venda de produtos </h3>

![](https://github.com/Gukozo/Gamko/blob/master/images/UC002/Blank%20diagram.png?raw=true)

<h3> Casos de Venda de produto – Visão do vendedor </h3>

| Identificador  | UC002   |
| ------------------- | ------------------- |
|  Nome |  Anunciar produto |
|  Atores |  Vendedor(principal) |
|  Sumário |  Cadastrar um novo produto a venda no site |
|  Complexidade |  Baixa |
|  Pré-condições |  Vendedor deve ter uma conta no sistema |
|  Pós-condições |  Não há |
|  Pontos de inclusão |  Não há |
|  Pontos de exclusão |  Não há  |

<h3> Fluxo Principal </h3>

| Ações do Ator  |  Ações do Sistema  |
| ------------------- | ------------------- |
|  1.	**Vendedor** entra no sistema com sua conta  |  2.	Verifica os dados do vendedor |
|  3.   **Vendedor** solicita criação de novo anuncio|  4.      Solicita os dados do produto  |
|  5.	**Vendedor** informa os dados sobre o produto|  6.      Solicita a TAG do produto     |
|  7.	**Vendedor** registra uma TAG                |  8.      Registra o novo produto no banco de dados|

<h3> Fluxo Alternativo - Passo 7 - Não encontrou a Tag do produto </h3>

| Ações do Ator  |  Ações do Sistema  |
| ------------------- | ------------------- |
|  8. Solicita criação de nova TAG | 9. Sistema solicita informações da nova TAG |
| 10. Passa as informações necessárias | 11. Registra nova TAG |
| | 12. Registra o novo produto no banco de dados|

