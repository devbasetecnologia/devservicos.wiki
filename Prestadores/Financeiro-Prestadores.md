- [**Financeiro Prestadores**](#financeiro-prestadores)
- [**Funcionalidades**](#funcionalidades)
  * [**Realizando acertos de múltiplos prestadores**](#realizando-acertos-de-múltiplos-prestadores)

# **Financeiro Prestadores**

Nesta tela é possível ver o valor necessário a pagar ou receber de cada motorista, conforme filtrado no período selecionado.
Para acessar esta tela basta ir em **Profissionais > Financeiro Prestadores > Financeiro **.

![image](https://user-images.githubusercontent.com/73498763/119863789-51e01300-bef0-11eb-983d-222a78bac8f1.png)


# **Funcionalidades**

<img src="./.attachments/image-92c1e360-7741-4553-af66-6ee6ee54d589.png">

1- **Exportar para Excel:** Esse botão permite que o relatório seja exportado para um arquivo do Excel, conforme o período e os filtros que estiverem definidos na tela.

2- **Período:** É possível utilizar o filtro de datas para filtrar quais são as movimentações que serão confirmadas como acertadas, 

3- **Selecionar Todos:** Ao marcar esse campo "Selecionar Todos", será selecionado (marcado) todos os prestadores, para que seja realizado o acerto deles, 

4- **Menor que a tolerância negativa:** Ao marcar esse campo, será mostrado apenas os prestadores que estão abaixo da tolerância negativa no período.

5- **Maior que tolerância positiva:** Ao marcar esse campo, será mostrado apenas os prestadores que estão com valor maior que a tolerância positiva no período. 
- Ambos os campos são configurados na tela [Configurar Acertos](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/56/Menu-Financeiro?anchor=configurar-acertos).

6- **Selecionar Individualmente:** Marque esse campo, caso queira selecionar individualmente cada prestador, que queria realizar o acerto, utilizando as opções no final da tela (explicado mais abaixo).

7- **Botão Ações:** Clicando no botão ações, como mostrado na imagem abaixo, será aberto um menu com as opções: 

<img src="./.attachments/image-99a47d3a-6551-41a2-88d7-ed2db14c5669.png">

- Realizar Acerto Período e Realizar Acerto Total: que direciona o administrador para a tela de **[Acerto](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/49/Acerto-Prestador)** do prestador. Lembrando que o "acerto por período", levará em consideração o período informado na tela, e o "Acerto total", ignorará o período informado, e realizará o acerto total.
- Prestador: Para analisar o detalhe do prestador; 
- Histórico do saldo: Será direcionado para a tela "Movimentações Financeiras - Motorista" (menu: Financeiro >[Histórico do Saldo do Prestador](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/36/Hist%C3%B3rico-de-Saldo?anchor=painel-do-administrador)).

## **Realizando acertos de múltiplos prestadores**

Para efetuar o Acerto de múltiplos prestadores, basta selecionar cada prestador que deseja realizar o acerto (conforme mostrado mais acima, na opção "Selecionar Individualmente"), e pressionar uma das opções, conforme imagem abaixo:

<img src="./.attachments/image-7a118221-3052-4423-b7ce-d7c6ed424fab.png">

1- **Efetuar Baixa/Acerto Período:** Utilize essa opção para efetuar o acerto conforme o período que foi informado na tela (parte superior).

2- **Efetuar Baixa/Acerto Total:** Utilize essa opção para efetuar o acerto do período total, ignorando o que foi informado na tela (parte superior).

Uma mensagem de confirmação aparecerá, para prosseguir basta confirmar que deseja realizar o acerto.

- **Acerto Total:**

<img src="./.attachments/image-c90a316e-60fe-46e6-80e0-2ad1a5299239.png">

- **Acerto por Período:**

<img src="./.attachments/image-f6811040-d81b-479e-81d8-3f89584bdde3.png">

