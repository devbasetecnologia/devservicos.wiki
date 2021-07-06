- [**Introdução**](#introdução)
- [**Acesso: Menu - Banner Notificação**](#acesso-menu---banner-notificação)
- [**Exemplo**](#exemplo)
- [**Atenção**](#atenção)
- [**Inativando um Banner**](#inativando-um-banner)
- [**Excluindo Banner**](#excluindo-banner)

## **Introdução**

Tela destinada a criação de notificações em forma de banner para o aplicativo de cliente e prestador. Os banners cadastrados serão exibidos nos aplicativos quando forem abertos. 

<br></br>

## **Acesso: Menu - Banner Notificação**

Abaixo como acessar a tela de cadastro de banner de notificação. Menu: "Marketing > Banner de notificações".

<img src="./.attachments/image-cfc11e20-3661-46fb-b875-6e3410196834.png" width="200">

**Detalhamento dos Campos**

<img src="./.attachments/image-79863007-0dcd-408d-b957-ab7ab9f6c250.png">

1. Código do Registro preenchido pelo sistema;
2. **(obrigatório)** Campo para informar o texto que será exibido para o usuário como banner no aplicativo;
3. **(obrigatório)** Data que será iniciado a exibição deste banner no aplicativo;
4. **(obrigatório)** Data que será encerrado a exibição do banner;
5. **(obrigatório)** Tipo de usuário ao qual se destina o banner se será para cliente ou prestador;
6. Campo para definir se este banner esta ativo ou não, caso queira parar a exibição do mesmo no aplicativo basta deixar como inativo.
7. Campo para definir o filtro de filial para exibição. **Se campo for selecionado o banner será exibido somente para os usuários desta filial;**
8. Campo para definir o filtro de região para exibição, **caso selecionado o banner será exibido somente para os usuários desta região**. Para selecionar região necessário que campo de filial tenha sido selecionado anteriormente;
9. Campo para definir o filtro de cidade para exibição, **caso selecionado o banner será exibido somente para os usuários desta cidade**. Para selecionar uma cidade necessário que campo de região tenha sido selecionado anteriormente;

## **Exemplo**
Abaixo é possível visualizar um exemplo de como um banner de notificação é exibido:

<img src="https://user-images.githubusercontent.com/73498763/124623004-f6d7ff00-de51-11eb-87c0-4b0567a03e6e.png"> <img src="https://user-images.githubusercontent.com/73498763/124623703-93020600-de52-11eb-8191-68cf38e06112.png">

<br></br>

## **<center>Atenção</center>**

**Somente é exibido no aplicativo um banner ativo por vez. Se houver mais de um banner ativo, o sistema segue a seguinte regra para definir a prioridade de exibição dos banners:**

- **Banners cadastrados para uma cidade específica tem a maior prioridade.**
- **Em seguida, os banners por região e por filial.** 
- **Por fim, são exibidos os banners que não tiveram preenchidos nenhum dos campos citados anteriormente, sendo estes banners classificados pela data de expiração (da mais recente para a mais distante).**

<br></br>

## **<center>Inativando um Banner</center>**

<img src="./.attachments/image-4eb785d5-9f06-4c6a-a82b-1da33f77e327.png">

Caso a plataforma queira que um banner deixe de ser exibido antes de sua expiração, poderá inativar ou alterar sua data de expiração. Para alterações basta ir na parte inferior da tela onde é exibida uma listagem com todos os registros criados, achar o registro que será alterado e clicar na botão <img src="./.attachments/image-d0e0ff5f-e800-4a4e-b6de-5c7aa0666834.png">.
Após carregado basta alterar o campo desejado ou selecionando o campo abaixo e selecionar como inativo.
 <img src="./.attachments/image-81e15349-068e-4baf-8d14-f84cece124aa.png">

## **<center>Excluindo Banner</center>**

Para exclusões basta ir na parte inferior da tela onde é exibida uma listagem com todos os registros criados, achar o registro que será excluído e clicar na botão <img src="./.attachments/image-1c6d2323-db4d-4ea6-8ce3-cdfb1765a262.png">. 

