- [**Publicidade**](#publicidade)
- [**1 - Cadastro de Anunciantes**](#1---cadastro-de-anunciantes)
  * [**Alterando Anunciante**](#alterando-anunciante)
  * [**Excluindo Anunciante**](#excluindo-anunciante)
- [**2 - Cadastro de Anúncios**](#2---cadastro-de-anúncios)
  * [**Alterando um Anúncio**](#alterando-um-anúncio)
  * [**Excluindo Anúncio**](#excluindo-anúncio)
    + [**Exemplo**](#exemplo)
- [**3 - Relatório**](#3---relatório)

# **Publicidade**

Destinada a criação de publicidade, para que esta possa fazer parte de estratégias de marketing para conectar consumidores e marcas através do aplicativo. Sendo possível cadastro dos anunciantes, tela de cadastro dos anúncios e relatórios com dados do alcance desta publicidade.

<br></br>

# **1 - Cadastro de Anunciantes**

Abaixo como acessar a tela de cadastro de Anunciantes.
Menu: "Marketing > Publicidade > Anunciantes"

<img src="./.attachments/image-02b74614-ce21-470c-a6e7-66580f3a0f1a.png" width="200">

**Detalhamento dos Campos**

<img src="./.attachments/image-2127d7c0-7c3b-48d8-b987-af89e44d997c.png">

1. Código do Registro preenchido pelo sistema;
2. Documento que identifique o anunciante, ex. CPF, CNPJ e etc.
3. Nome do Anunciante que será exibido na tela de anuncio para seleção.

## **Alterando Anunciante**

Para alterações do anunciante basta ir na parte inferior da tela de cadastro onde é exibida uma listagem com todos os registros criados, achar o registro que será alterado e clicar na botão <img src="./.attachments/image-d0e0ff5f-e800-4a4e-b6de-5c7aa0666834.png">. Após carregado basta alterar o campo desejado e gravar novamente.

## **Excluindo Anunciante**

Para exclusões do anunciante basta ir na parte inferior da tela onde é exibida uma listagem com todos os registros criados, achar o registro que será excluído e clicar na botão <img src="./.attachments/image-1c6d2323-db4d-4ea6-8ce3-cdfb1765a262.png">. 
**Obs: Caso este anunciante tenha sido utilizado na criação de algum anuncio o sistema não deixará ser excluído, em caso de tentativa ira dar mensagem informando o usuário.**  


<br></br>

# **2 - Cadastro de Anúncios**

Abaixo como acessar a tela de cadastro de anúncio.
Menu: "Marketing > Publicidade > Anuncios"

<img src="./.attachments/image-1fc997b7-3064-4cb4-ad8e-b49b52cf05e9.png" width="200">

**Detalhamento dos Campos**

<img src="./.attachments/image-5ef57f73-c91c-4424-80a8-211b101fa8e8.png">
<img src="./.attachments/image-6d34b2d2-b0ae-4f7f-b4b3-4f17d078bedb.png">

1. Código do Registro preenchido pelo sistema;
2. Data/Hora de criação do registro, gerado pelo sistema;
3. **(obrigatório)** Campo para selecionar Anunciante ao qual se refere o anúncio. Obs: Este anunciante deve ser previamente cadastrado no "Cadastro de Anunciante" para ser exibido neste campo.
4. **(obrigatório)** Campo para selecionar o publico alvo deste anúncio se será exibido no aplicativo dos clientes ou prestadores.
5. Campo para selecionar o gênero do cliente/prestador ao qual se destina o anúncio. 
6. Campo para definir o filtro de filial para exibição. **Se campo for selecionado o anúncio será exibido somente para os usuários desta filial;**
7. Campo para definir o filtro de região para exibição, **caso selecionado o anúncio será exibido somente para os usuários desta região**. Para selecionar região necessário que campo de filial tenha sido selecionado anteriormente;
8. Campo para definir o filtro de cidade para exibição, **caso selecionado o anúncio será exibido somente para os usuários desta cidade**. Para selecionar uma cidade necessário que campo de região tenha sido selecionado anteriormente;
9. Campo para definição do valor cobrado por vezes que os usuários dos aplicativos visualizem o anúncio.
10. Campo para definição do valor cobrado por clique dado no anúncio pelos usuários dos aplicativos.
11. **(obrigatório)** Data de inicio da exibição do anúncio para os usuários do aplicativos.
12. **(obrigatório)** Data do fim da exibição do anúncio para os usuários do aplicativos.
13. **(obrigatório)** Horário que será iniciado a exibição do anúncio durante o "dia", somente será exibido o anúncio após este horário.
14. **(obrigatório)** Horário que será finalizado a exibição do anúncio durante o "dia", somente será exibido o anúncio até este horário.
15. **(obrigatório)** Tempo (em segundos) que o anuncio ficará na tela dos usuário dos apps, após decorrer este tempo mudará de anúncio na tela dos apps caso tenha outro cadastrado e ativo. Esse tempo é relacionado a troca de imagens, caso não tenha mais de um anúncio, o sistema manterá o unico anuncio existente. Funciona para o anúncio do Rodapé e o do Tela Cheia. Lembrando que o usuário tem a opção de fechar o anúncio.
16. Campo para definir o saldo para exibição do anúncio, este saldo serve para que sistema faça uma validação com a soma dos valores dos cliques e visualizações e não ultrapasse o saldo definido. Assim que atingido este saldo o anuncio deixará de ser exibido.
17. **(obrigatório)** O tipo de tela que será exibido o anúncio se rodapé ou tela cheia. **Após preenchido o sistema exibe informações de tamanho e proporção da imagem caso a mesma seja utilizada para que fique da melhor forma possível no aplicativo.**

<img src="./.attachments/image-2841eb61-4a47-41b7-9c42-5531194e958b.png">
<img src="./.attachments/image-6a4c920e-f3a0-4818-937a-c491d5d47032.png">

18. **(obrigatório)** Campo para selecionar em qual tela será exibido o anúncio, assim que aberto a tela no app o anúncio será exibido.
19. Campo para carregar imagem para este anúncio caso possua.
20. Campo para definir um texto que será exibido no anúncio.
21. Campo para colocação de um link do site ou rede social vinculado ao anúncio que será feito e que será colocado ou no texto ou na imagem do anúncio que ao clicar levará o usuário ao endereço definido neste link.
22. Campo para definir se este anúncio esta ativo ou não, caso queira parar a exibição do mesmo no aplicativo basta deixar desmarcado este campo.

## **Alterando um Anúncio**

Caso a plataforma queira altera o anúncio basta ir na parte inferior da tela onde é exibida uma listagem com todos os registros criados, no registro que será alterado e clicar na botão <img src="./.attachments/image-d0e0ff5f-e800-4a4e-b6de-5c7aa0666834.png">. Após carregado os campos alterar as informações necessária e gravar.
**Obs: Para inativação do anúncio para que mesmo deixe de ser exibido após carregado basta desmarcar o campo de ativo.** <img src="./.attachments/image-4774fc07-6571-4f48-9f1e-d9482db1eb50.png">

## **Excluindo Anúncio**

Para exclusões basta ir na parte inferior da tela onde é exibida uma listagem com todos os registros criados, no registro que será excluído e clicar na botão <img src="./.attachments/image-1c6d2323-db4d-4ea6-8ce3-cdfb1765a262.png">.

### **Exemplo**
Abaixo exemplos de como anúncio podem ser exibido exibido no app:

<img src="./.attachments/image-dc542e5d-997c-487c-928b-5306e55752c6.png">

<img src="./.attachments/image-81230305-191a-43a2-84db-87622b70d22b.png">

<img src="./.attachments/image-f1294689-8c97-4b32-8f9f-ac1ea5f61d6a.png">

<img src="./.attachments/image-3ab36b1c-23ff-465e-b806-7bd07d46febc.png">

<br></br>

# **3 - Relatório**

Abaixo como acessar a tela de relatórios dos anúncios.
Menu: "Marketing > Publicidade > Relatório"

<img src="./.attachments/image-6b2e4432-3135-4e82-b6a0-fdde2f166563.png" width="200">

<img src="./.attachments/image-21cf0267-7e74-4af1-b3ff-82b3e77520a3.png">

Foi criado um relatório referente aos anúncios para que seja possível o acompanhamento da plataforma quanto ao alcance da mesma com valores de quantidade de visualizações e cliques assim como os valores referentes a esses dados se devidamente preenchidos na criação destas publicidades.

