<h1> Especificação do caso de uso de compra de produtos por parte do comprador </h1>

<h2> Aluno : Gustavo Kozonoe Maricato Rodrigues </h2>

<h3> Processo de negócio Compra de produtos </h3>

![](https://github.com/Gukozo/Gamko/blob/master/images/UC001/UC001.png?raw=true)

<h3> Casos de Compra de produto – Visão do comprador </h3>

|   |    |
| ------------------- | ------------------- |
|  Identificador |  UC002 |
|  Nome |  Compra produto |
|  Atores |  Comprador(principal), Vendedor |
|  Sumário |  Conceder a possibilidade de compra de produtos por um usuário do Gamko |
|  Complexidade |  Alta |
|  Pré-condições |  Comprador deve ter uma conta no sistema; |
|  Pós-condições |  Receber o produto corretamente |
|  Pontos de inclusão |  Procurar o produto; |
|  Pontos de exclusão |  Não há  |

<h3> Fluxo Principal </h3>

| Ações do Ator  |  Ações do Sistema  |
| ------------------- | ------------------- |
|  1.	**Comprador** entra no sistema com sua conta |  2.	Verifica os dados do comprador |
|  |  3.	Notifica o vendedor  |
|  4.	**Comprador** escolhe o produto |   |
|  5.	**Comprador** Realiza o pagamento |  6.	Registra o pagamento no sistema |
|   |  7.	Calcula a porcentagem da venda para o sistema |
|   |  8.	Transfere o pagamento para o vendedor |
|  9.	O **vendedor** recebe o pagamento |   |
|  10.	O **vendedor** envia o produto |   |
|  11.	O **comprador** recebe o produto |   |
|  12.	O **comprador** avalia o produto |   |
|   |  13.	Recebe e registra as avaliações  |



<h3> Fluxo Alternativo </h3>

**Fluxo alternativo – Passo 4 – Vendedor não confirma a venda**

| Ações do Ator  |  Ações do Sistema  |
| ------------------- | ------------------- |
|   |  4. O sistema notifica o comprador que o vendedor não confirmou a negociação |
|   |  5. Sistema pede para o comprador procurar outro produto que lhe interessa |
|   |  6. Sistema volta para a página de compra inicial |

**Fluxo alternativo – Passo 5 – Pagamento não foi aceito**

| Ações do Ator  |  Ações do Sistema  |
| ------------------- | ------------------- |
|   |  4. O sistema notifica o comprador que o pagamento não foi aceito |
|   |  5. Sistema pede para o comprador tentar novamente |



