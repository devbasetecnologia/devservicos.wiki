- [**Menu Places**](#menu-places)
  * [**Como funciona**](#como-funciona)
  * [**Alterando / Corrigindo um endereço**](#alterando--corrigindo-um-endereço)

Se preferir, [clique aqui para ver um video sobre PLACES](https://youtu.be/cDGBI_pzyLU)



- **Atenção: Menu> "Cadastros > Places"**


# **Menu Places**


Places da DevBase. 
Trata-se de um repositório, com os endereços que já foram utilizados em sua plataforma e ficaram gravados em uma base de dados, para otimizar as consultas e diminuir os custos gerados por pesquisas que são mais utilizadas.

## **Como funciona**

Sempre que uma solicitação é realizada, o sistema verifica se esse endereço já está cadastrado no Places. Se sim, ele utiliza a informação cadastrada nesse repositório. 
Caso seja um endereço "novo" (que nunca tenha sido solicitado), o sistema cadastra essas informações nesse repositório para solicitações futuras.

## **Alterando / Corrigindo um endereço**

Se necessário, é possível alterar um endereço que não esteja aparecendo corretamente ao solicitar uma corrida.
Para fazer isso, primeiramente é necessário ter "em mãos" o endereço com a sua latitude e longitude corretos. 
Uma opção para conseguir a Latitude e longitude, é pesquisar através do Google Maps.

Basta clicar com o botão direito do mouse sobre o lugar deseja no mapa do google, e selecionar a opção "O que há aqui?". Feito isso, abrirá uma "caixa" mais abaixo com as informações. (veja o print abaixo de exemplo)

<img src="./.attachments/image-c94b5fab-f57b-4ca3-82b7-cf734f333134.png">

Com essas informações, acesse o menu "Cadastros > Places".

<img src="./.attachments/image-7fa41194-6d59-49eb-9573-37f25f5fd091.png">

![image](https://user-images.githubusercontent.com/73498763/119729321-eabc5300-be4a-11eb-9675-8c14eaa5bd6b.png)

Após acessar essa tela, pesquise/procure o endereço desejado, e clique no ícone para "Editar" o registro (endereço) em questão, conforme exemplo abaixo.

<img src="./.attachments/image-eae98e08-fd60-456a-88da-2692248d8969.png">

Substituir a Latitude e Longitude "errada" pela informação "correta" (conforme pesquisado breveamente), e apagar as informações do campo "PlacesID" (deixar esse campo "em branco/vazio").
Somente após isso clicar em "Gravar". Veja imagem exemplo abaixo.

<img src="./.attachments/image-5e387ff8-07df-4661-a090-606da6ca599a.png">

- **Importante:** SEMPRE que alterar uma "latitude e longitude" de um endereço, é necessário **"apagar" as informações do campo "Places ID" antes de clicar em "Gravar"**, caso contrário a informação não será alterada.

**Quando não devo apagar as informações do campo "Places ID"**

Se quiser apenas alterar o texto de um "endereço", por exemplo, apenas corrigir algo errado que esteja por ventura atrapalhando na pesquisa (ex.: a palavra "Shopin" , corrigir para "Shopping"). 
Basta alterar a informação do campo "Endereço" e clicar em "Gravar". 
Nesse caso, **NÃO se deve apagar as informações do campo "PlacesID"**.

<img src="./.attachments/image-2a077dc1-3f53-4093-8be5-a62146ac3843.png">







.
