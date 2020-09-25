# Diagrama de casos de uso

![](https://raw.githubusercontent.com/Gukozo/Gamko/master/Casos%20de%20Uso%20V2.png)

# Atores participativos
## Vendedor : Vende peças de computador novas ou usadas
## Comprador : Compra peças de computador novas ou usadas e caso precise de ajuda, pode pedir para comunidade
## Comunidade : Pode auxiliar os compradores mais inexperientes à conseguir peças melhores para suas máquinas, ganhando em troca benefícios na **Gamko**

# Dicionário de dados

Ação |	Atores |	Descrição
-----|---------|-----------------
Anuncia Produtos |	Vendedor	|"Anuncia um produto, com informações bases como preço, local do produto, condição. Para identificação do produto será usada um banco de dados de Tags, essas tags pré salvas contarão com todas as informações do produto, evitando inconsistências ou falta de informações sobre o produto"
Aceita Propostas|	Vendedor|	"Caso haja uma proposta sobre um produto deste vendedor este poderá aceitar ou recusar a proposta feita, caso aceita prosseguirá ao pagamento"
Recebe Pagamentos |	Vendedor |	O vendedor recebe o pagamento pelo produto vendido 
Acessa/Insere dados do banco de Tags|	Vendedor|	"Para registrar o produto será necessário acessar o banco de Tags e assimilar uma tag ao produto, mas para o caso de um  produto novo ou especial, poderá também criar uma tag para esse produto"
Procura Produtos |	Comprador |	"O comprador poderá acessar os produtos á venda pelo aplicativo"
Acessa dados do banco de Tags|	Comprador|	"Caso o comprador já saiba qual produto queira, pode procurar especificamente por sua Tag para ver suas informações"
Faz propostas pelos produtos|	Comprador|	"Caso o comprador se interesse pelo produto, ele então poderá fazer uma oferta de preço e negociar com o vendedor"
Executa pagamentos|	Comprador|	"Caso a oferta seja aceita, o comprador então executará o pagamento pelo produto"
Solicita ajuda|	Comprador|	"O comprador nem sempre será muito bem informado na área, para isso ele podera solicitar ajuda da comunidade para solucionar seus diferentes problemas"
Dá notas á assistências|	Comprador|	Após ele ser assistido, ele dara nota ao membro que lhe ajudou, para que este membro receba uma reconpensa pela efetividade da ajuda 
Visualiza assistências anteriores|	Comprador|	Caso não queira abrir uma solicitação de ajuda, o comprador poderá visualizar questões de outras pessoas para encontrar sua resposta
Auxilia compradores|	Membro da comunidade|	Se houver um comprador com uma solicitação de ajuda, o membro poderá dispor de sua experiência para ajudá-lo e com isso, receber benefícios
Recebe benefícios|	Membro da comunidade|	Quando a ajuda do membro se mostrar eficiente e o comprador auxiliado dê uma boa nota a ele, ele receberá benefícios como cupons de descontos para serem usados no site
