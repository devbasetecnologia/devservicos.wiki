- [**Filiais e Regiões**](#filiais-e-regiões)
  * [**Filial**](#filial)
  * [**Região**](#região)
- [**Replicação de Serviços**](#replicação-de-serviços)
  * [**Administradores da Filial / Região**](#administradores-da-filial--região)

Se preferir, [clique aqui para ver um video sobre FILIAIS](https://youtu.be/7NOzCEBCtoM), ou [clique aqui para ver um video sobre REGIÕES](https://youtu.be/NMcJoE7yhdo).


# **Filiais e Regiões**

O sistema permite a configuração de uma ou várias filiais e regiões, possibilitando delegar a administração de uma determinada região para uma pessoa ou grupo, que terá seu papel restrito aos dados daquela filial ou região. A configurações de inúmeras regiões por sua vez, permite a configuração de uma tabela de preços e condições para cada cidade.

## **Filial**

Acesse o menu: "Cadastros > Filiais".


![image](https://user-images.githubusercontent.com/73498763/119728842-4a662e80-be4a-11eb-9b5a-3690a0b6806d.png)


Para criar uma filial basta informar um nome ou descrição para a filial que deseja criar:
<img src="./.attachments/image-86bf80e1-ad3a-4390-8a2e-c50eecd1ae10.png">


## **Região**

Acesse o menu: "Cadastros > Regiões".

<img src="./.attachments/image-bc431a31-49cb-4aaa-8e7e-fbfc515bcaf4.png" width="200">  

![image](https://user-images.githubusercontent.com/73498763/119728975-7c779080-be4a-11eb-8989-5756ae258906.png)

Para criar uma região é necessário seguir os seguintes passos:
 - 1 - Informar um nome ou descrição para a região que deseja criar;
 - 2 - Selecionar uma filial para qual a região em questão deverá pertencer;
 - 3 - Escolher um Estado, depois uma Cidade desse Estado, e clicar em "Adicionar";
 - 4 - E finalmente clicar em "Gravar".

**Atenção: uma cidade não pode estar cadastradas em duas regiões.**
 Caso tente incluir uma cidade que já foi cadastrada em uma outra Região, por segurança, o sistema não apresentará essa cidade.

<img src="./.attachments/image-44a4089d-b63d-44a3-96b1-3f8cd8a484ba.png">

- **Região atendida exclusivamente por prestadores locais**:

Com esta opção marcada, quando houver uma solicitação em uma cidade da região, somente os prestadores aprovados para esta região serão chamados. Caso tenha algum prestador aprovado em outra região nesta cidade, e no raio de atendimento das chamadas ele será ignorado pelo sistema, até que ele seja o prestador mais próximo do endereço de origem de uma solicitação cujo destino seja a cidade para a qual está aprovado.

**Exemplo:** O prestador "Fulano" aprovado para a região "Central de São Paulo", que contém apenas a cidade de São Paulo vai levar um cliente para Guarulhos, onde há a região "Central de Guarulhos" configurada, que está com a opção **Região atendida exclusivamente por prestadores locais** marcada. Enquanto o prestador fulano estiver em Guarulhos o sistema não irá enviar chamadas para ele, mesmo estando mais próximo dos endereços de origem das solicitações. Ele só será chamado caso seja o mais próximo do endereço de origem **E** o endereço de destino da solicitação seja para a "Central de São Paulo";


# **Replicação de Serviços**
Quando uma região é criada, o sistema replica todos os serviços atuais para esta nova região, para facilitar o cadastro, bastando apenas a configuração dos valores e condições, sem necessidade de criar os registros "do zero".
Quando um serviço novo é criado, essa replicação também ocorre, porém é do serviço para todas as regiões existentes.

Caso queira criar um novo serviço, verifique o tópico [SERVIÇOS (clique aqui)](/SERVIÇOS).

A partir dai, basta apenas configurar os serviços por região, conforme explicado no tópido [Serviços Por Região (clique aqui)](/SERVIÇOS/Serviços-Por-Região).

Após a configuração dos [Serviços por Região](/SERVIÇOS/Serviços-Por-Região) seus valores e condições, é necessário aprovar os prestadores para atuarem nesta nova filial/região, através da tela **Menu > Prestadores > Listar > Aprovar >**, seguindo a ordem numérica conforme imagem abaixo ou seguindo a documentação específica de [Cadastro e Aprovação de Prestadores](/Cadastro-e-Aprovação-de-Prestadores):

<img src="./.attachments/image-fe976a11-0ae3-4e06-9816-6e3f3435eccf.png">

## **Administradores da Filial / Região**

Após filial e região criadas, se necessário, é possivel criar o(s) usuário(s) administrador(es) que será(ão) responsável(is) por esta filial;
É possível criar o(s) administrador(es) através do menu **Cadastros > Administradores**, preenchendo os campos como na imagem abaixo:

<img src="./.attachments/image-e7c2bce2-2f0e-41bc-9f94-8f15c4f2d60a.png">

Assim que o administrador for criado, receberá um e-mail para cadastrar uma senha e assim também poder acessar o painel web.


