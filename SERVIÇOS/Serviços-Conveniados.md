- [Serviços Conveniados](#serviços-conveniados)
  * [1. Introdução](#1-introdução)
  * [2. Cenários de Uso](#2-cenários-de-uso)
  * [3. Configuração do Serviço Conveniado](#3-configuração-do-serviço-conveniado)
  * [4. Autorização de Prestadores para o Atendimento do Serviço Conveniado](#4-autorização-de-prestadores-para-o-atendimento-do-serviço-conveniado)
  * [5. Vínculo do Serviço Conveniado com Clientes](#5-vínculo-do-serviço-conveniado-com-clientes)
  * [6. Cadastro de Empresas Conveniadas](#6-cadastro-de-empresas-conveniadas)
  * [7. Vínculo do Serviço Conveniado com Empresas](#7-vínculo-do-serviço-conveniado-com-empresas)
  * [8. Vínculo De Clientes com Empresas Conveniadas](#8-vínculo-de-clientes-com-empresas-conveniadas)
  * [9. Centros de Custos](#9-centros-de-custos)
  * [10. Acesso de Clientes Conveniados ao Painel Web](#10-acesso-de-clientes-conveniados-ao-painel-web)

# Serviços Conveniados

## 1. Introdução

No sistema Dev Mobility, serviços conveniados são uma categoria especial de serviços que possibilitam o uso de funcionalidades normalmente não disponíveis para os tipos de serviços convencionais. 

Um serviço conveniado pode ser vinculado a uma empresa cadastrada no sistema, ou pode ser associado diretamente aos clientes; permite que as corridas sejam cobradas na modalidade faturada; possibilita a entrada de solicitações através do painel de acesso de Clientes – Web; além de permitir o agendamento de corridas para um horário futuro (ou até mesmo outra data);

## 2. Cenários de Uso

<img src="./.attachments/image-e0b309ba-69e6-42d8-8fcf-50254c232c42.png">

<img src="./.attachments/image-49ed5da3-e3d2-4e91-a037-33c36a17d86a.png">

## 3. Configuração do Serviço Conveniado


A criação do serviço conveniado é feita na função padrão de criação de Serviços. Localizada em **Configurações > Serviços > Serviços**

<img src="./.attachments/image-d4819c6d-26c9-44d4-b7aa-14158efd840b.png" width="200">

Após definir as configurações do tipo de serviço, é necessário marcar o indicador de **Serviço Conveniado**, conforme demonstrado:

<img src="./.attachments/image-7c49d5a4-418f-4d6d-a8e0-56e4d34ca1ae.png">


Para concluir a configuração, clique no botão **Gravar**.


Em seguida, deve ser criado/alterado o **Serviço por Região**. Localizada em **Configurações > Serviços > Serviços por Região**.

<img src="./.attachments/image-0c7bbc28-94bc-49cd-844f-caf0d7bc1c56.png" width="200">

A configuração dos valores e outros parâmetros deve ser feita da mesma forma que um serviço convencional. Dúvidas sobre esse procedimento podem ser esclarecidas na documentação específica para configuração de serviços por região.

Existe entretanto uma configuração importante a ser feita neste cadastro, caso exista intenção de usar a modalidade de solicitação por agendamento: **Minutos Antecedência Agendamento**.

<img src="./.attachments/image-314e6d6f-efeb-4476-af79-fa3c8b0f0125.png">

Esse parâmetro define quantos minutos antes do horário agendado, será iniciado o processo de chamada dos prestadores. No exemplo, as chamadas começariam 10 minutos antes do horário definido para a corrida.


É aqui também que se define se o tipo de serviço será cobrado na modalidade Faturado:
<img src="./.attachments/image-9cfbb6d3-0af6-474e-b1f0-45ac1822c0c2.png">

## 4. Autorização de Prestadores para o Atendimento do Serviço Conveniado

Após configurar o serviço conveniado, é necessário autorizar os prestadores que farão o atendimento. Isso é feito em **Prestadores - > Listar**.

<img src="./.attachments/image-510d95f3-335a-43a5-98fe-1aebab2e7eb5.png">

Será exibida uma lista dos prestadores. Essa lista pode ser filtrada através dos campos acima da Grid. 

Após encontrar o prestador desejado, o usuário deve acionar o menu **Ações - > Aprovar/Detalhe**.

<img src="./.attachments/image-d886d2cc-ea2a-4b4a-80ef-073c383f101a.png">


Na tela de detalhe do cadastro do prestador, existe o grupo de informações **Tipos de Serviço**.

_Obs: Este grupo de informações só é exibido na consulta caso o prestador esteja aprovado, e com filial e região definidos (e existam serviços configurados para esta filial/região)_

O usuário deve então ativar o tipo de serviço conveniado desejado, e clicar no botão **Gravar Serviços**.

<img src="./.attachments/image-4d65a21a-ed2c-4f36-8c6e-074aa3967701.png">

## 5. Vínculo do Serviço Conveniado com Clientes

Uma das opções para liberar o serviço conveniado para clientes é fazer o vínculo direto de cada um desses clientes com os serviços conveniados desejados.

Existe uma função específica para essa finalidade. Localizada em **Clientes - > Vincular Serviço por Região**
<img src="./.attachments/image-0dcaf0d5-2fa4-470d-aa34-9bc79b5816ad.png">


Na tela apresentada, devem ser informados primeiro a **Filial e Região**, para que sejam preenchidas na tela as opções **Serviço** e **Cliente**, com os serviços disponíveis.

Após encontrar o serviço e cliente desejados, o usuário deve clicar no botão Gravar para concluir a configuração.

<img src="./.attachments/image-1352548f-2b29-4df2-a1c4-8256359e0fa1.png">


## 6. Cadastro de Empresas Conveniadas

Outra forma de liberar serviços conveniados para clientes é fazendo primeiro o vínculo dos serviços conveniados com uma empresa cadastrada, e depois vinculando os clientes com essa empresa. 

O cadastro das empresas. Localizada em **Empresas - > Cadastrar**.

<img src="./.attachments/image-bcd382bb-89b6-4220-9db6-73242335affc.png">

Devem ser preenchidos os campos do cadastro de empresa normalmente. Podem ser definidos aqui, opcionalmente, limites mensais de quantidade e/ou valor para criação de solicitações. 

<img src="./.attachments/image-507b99ce-2e21-4667-88d3-9a880913694a.png">


Já devem ser populados também os campos de endereço:

<img src="./.attachments/image-2407e27e-d234-4d19-b098-9c9795d87b8f.png">

Para mais orientações e informações sobre o **cadastro de empresas**, verifique em nossa wiki ["Cadastrar Empresa" ou **clique aqui**.](/Empresas/Cadastrar-Empresa)

## 7. Vínculo do Serviço Conveniado com Empresas

O vínculo dos tipos de serviço com a empresa é feito na função localizada em **Empresas - > Vincular Serviço por Região**.

<img src="./.attachments/image-6e28cefc-493e-4697-8222-a4a7f8985377.png">

Na tela apresentada, devem ser informados primeiro a **Filial** e **Região**, para que sejam preenchidas na tela as opções **Serviço** e **Empresa**, com os dados disponíveis para a filial e região.

Após encontrar o serviço e empresa desejados, o usuário deve clicar no botão **Gravar** para concluir a configuração.

<img src="./.attachments/image-0d59a406-d8b8-43db-a19d-83673fa280db.png">

## 8. Vínculo De Clientes com Empresas Conveniadas

Por fim, é necessário associar os clientes a essa empresa. Para tanto existe a função localizada em **Empresas - > Vincular Clientes/Empresas**.

<img src="./.attachments/image-e39ef275-1809-4593-aab4-5c953268b217.png">

Na tela apresentada, devem ser informados primeiro a 1) **Filial** e 2) **Região**.

Em seguida, o usuário deve posicionar o cursor no campo 3) **CPF/CNPJ** e digitar a informação do cliente desejado; com isso, tal cliente passará a ser uma opção disponível no combo 4) **Cliente**.

A **Empresa** deve ser definida no combo 5). Os limites mensais de 6) quantidade e 7) valor de solicitação podem ser informados com os valores desejados (opcionalmente, se houver interesse em se trabalhar com esses limites).

Para concluir a configuração, o usuário deve acionar o botão 8) **Gravar**.

<img src="./.attachments/image-171bdce7-a479-40c0-977a-17c38eed91a8.png">

## 9. Centros de Custos

É possível fazer o cadastro de centros de custos para as empresas cadastradas. Essa funcionalidade é localizada em **Empresas -> Centros de Custo**.

<img src="./.attachments/image-2c9a04ab-0cd0-4192-a847-c9a193ea00a7.png">


Após feito o cadastro dos centros de custos, existem duas formas de associá-los às solicitações:

1 -Informando os centros de custos durante a criação da solicitação, na função **Solicitações -> Novo Pedido** do painel admin:

<IMG  src="https://i.imgur.com/tlPcTC9.gif" style="width: 538px;height: 252px"/>


2 - Associando o centro de custo na tela de detalhe da solicitação (obs: o grupo de informações **Centro De Custo** só é visível na tela de detalhe de solicitações de serviços/empresas conveniadas e com vínculo ao cliente da solicitação):

<IMG  src="https://i.imgur.com/8s5xLGT.gif" style="width: 822px;height: 266px"/>

Em **Relatórios -> Relatórios**, é possível listar as solicitações que têm centros de custos associados . Conforme demonstrado no exemplo:

<img src="./.attachments/image-64ab8db1-e093-4712-8e74-5f1abda81853.png">


## 10. Acesso de Clientes Conveniados ao Painel Web

Após habilitar serviços conveniados para um cliente, somente serviços conveniados estarão disponíveis para este usuário, no app do passageiro. (Obs. exceção é quando está ativa a flag "**Lista serviço comum para cliente conveniado**" nas configurações do sistema.)

Clientes conveniados também passam a ter acesso ao painel admin do sistema, em uma área de login exclusiva para clientes. Para ter acesso a essa área de login, o usuário deve clicar no link **Área de Login para Clientes**, conforme ilustrado:

<img src="./.attachments/image-bf3360c3-e109-4750-a767-93a176e32cb6.png" width="400">


Na tela de login para clientes, o usuário deve informar as mesmas credenciais que usa para logar no aplicativo:

<img src="./.attachments/image-0e04ae9a-fa5b-485b-a38e-d58ead16cb4e.png" width="400">

Na área de clientes do painel admin, são oferecidas várias funcionalidades, incluindo:

- Solicitações de Viagem e Entrega;
- entrada de solicitações e agendamentos através do navegador de internet; 
- acompanhamento das solicitações (viagem e entrega) em andamento;
- consulta ao histórico de solicitações;
- consulta/alteração dos dados cadastrais;
- Relatório analítico de solicitações.

Ao realizar o acesso, será apresentado ao usuário um menu com diversas opções. 
Para incluir uma nova solicitação, o usuário deverá acionar a opção **Nova Viagem** (ou "Nova Entrega" se for um serviço de coleta e entrega), no menu:

<img src="./.attachments/image-e39bcd43-b8dc-427e-8bf9-b684ef2bd61f.png" width="250">

Será apresentada uma tela com os seguintes campos a serem preenchidos:

<img src="./.attachments/image-12351b99-73af-4cee-872b-d02d8e538cfe.png">

1- **Endereço**: Informar o endereço de partida

2- **Confirmar**: Botão para confirmar o endereço de partida

3- **Endereço**: Campo para informar o(s) endereço(s) de destino da corrida

4- **Observação**: Preenchimento livre, opcional.

5- **Incluir**: Usuário deve clicar nesse botão para incluir o endereço informado. Após incluir cada endereço de destino, os campos **Endereço** e **Observação** podem ser preenchidos novamente, para inclusão de outros destinos.

6- **Ícone de Lixeira**: Para ser acionado para remover um destino da lista de destinos

7- **Agendamento**: Acionar esse botão faz serem revelados na tela os campos referentes a agendamento. Deve ser acionado caso a solicitação sendo criada seja um agendamento.

8- **Agendar Para**: Escolher a data para o atendimento da solicitação agendada

9- **Horário**: Campo para informar o horário exato do início da solicitação agendada.

10- **Avançar**: Esse botão deve ser acionado após o preenchimento dos campos anteriores, para concluir o processo.

Na tela seguinte, serão listados os serviços disponíveis para esse usuário/raio de atendimento. Para escolher o serviço desejado, deve ser acionado o botão **Selecionar** logo abaixo do serviço:

<img src="./.attachments/image-9ee0a398-cc1b-430b-9f28-df10ed826378.png">

A tela seguinte mostra a confirmação de criação da solicitação:

<img src="./.attachments/image-a8710603-c705-40c6-ae2c-f469218f24d2.png">

O número da solicitação exibido abaixo do rótulo "**Número do Pedido**" é um link, que ao ser clicado direciona o usuário para uma tela que mostra um detalhamento dos dados da solicitação.
