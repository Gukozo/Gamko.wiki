# ESPECIFICAÇÃO DO CASO DE USO PARA A COMUNIDADE ASSISTIR O COMPRADOR

##  Aluno: Patrick Parizotti Nabhan

**Processo de Negócio - Assistir Comprador**

![](https://github.com/Gukozo/Gamko/blob/master/images/UC003/UC003.png?raw=true)

**Casos de Assistir Comprador - Visão da Comunidade**

|              |              |
| ------------ | ------------ |
|**Identificador**| UC003 |
|**Nome**|Assistir Comprador|
|**Atores**|Comunidade(Principal) e Comprador|
|**Sumário**|Permitir que indivíduos participantes do Fórum tenham capacidade de sanar as dúvidas de determinado comprador|
|**Complexidade**|Média|
|**Pré-Condições**|Ambos os atores precisam ter cadastro na GAMKO; Para que haja a resposta por parte da Comunidade, primeiro o Comprador precisa enviar sua dúvida|
|**Pós-Condições**|Avaliar assistência; Recebimento de benefícios de acordo com a satisfação do Comprador ajudado|
|**Pontos de Inclusão**|Não há|
|**Pontos de Extensão**|Ganha benefícios por ajudar um comprador|

# Fluxo Principal

| **Ações do Ator** | **Ações do Sistema** |
| ------------- | ---------------- |
| 1. Comprador solicita ajuda | 2. Solicitação de ajuda é enviada para alguém da Comunidade |
| 3. Indivíduo pertencente à Comunidade responde à questão | 4. As respostas da pergunta são computadas no Fórum |
| 5. Comprador lê as respostas que lhe foram enviadas |
| 6. Comprador avalia as respostas de acordo com sua satisfação | 7. Avaliação é computada no aplicativo |
| 8. As pessoas do Fórum são recompensadas de acordo com a satisfação do comprador auxiliado |

# Fluxo Alternativo

**Fluxo Alternativo - Passo 1 - Comprador não encontra ajuda**
| **Ações do Ator** | **Ações do Sistema** |
| ----------------- | -------------------- |
| 1. Espera até alguém da Comunidade responder sua pergunta |


**Fluxo Alternativo - Passo 6 - Ajuda não foi satisfatória**
| **Ações do Ator** | **Ações do Sistema** |
| ----------------- | -------------------- |
| 6.Comprador avalia de forma negativa |
| 7. Espera até alguém da Comunidade responder sua pergunta novamente |