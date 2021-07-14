- [**Introdução**](#introdução)
- [**Acesso: Menu - Promoção**](#acesso-menu---promoção)
- [**Detalhamento dos Filtros**](#detalhamento-dos-filtros)
- [**Geração cupom em lote**](#geração-cupom-em-lote)
- [**Alterando uma Promoção**](#alterando-uma-promoção)
- [**Excluindo uma Promoção**](#excluindo-uma-promoção)
- [**Exemplo**](#exemplo)

## **Introdução**

Tela destinada a criação de promoções (cupons de descontos) para clientes.
<br></br>  

## **<center>Acesso: Menu - Promoção</center>**

Para acessar a tela de cadastro de promoção, menu "Marketing > Promoções.  

<img src="https://user-images.githubusercontent.com/73498763/99675955-a17fe680-2a56-11eb-9b76-883e6ab097a6.png" width="200">

**Detalhamento dos Campos**

<img src="./.attachments/image-8f1b1ef5-7cb7-41a1-8970-e1b66c62f92f.png">

1- **ID**: Código do Registro preenchido pelo sistema;  

2- **Data/Hora**: Data/Hora de criação do registro, gerado pelo sistema;  

3- **Cupom**: Texto do cupom que será utilizado, **caso não preenchido será gerado pelo sistema ou o usuário poderá criar seu cupom.**  

4- **Tipo Desconto**: **(obrigatório)** Campo para selecionar o tipo de desconto, se fixo (será dado um desconto no valor fixo informado no campo "Desconto"), percentual (será calculado o percentual de desconto conforme percentual informado no campo de desconto) 
 
5- **Desconto**: **(obrigatório)** Valor do desconto a ser aplicado, se selecionado o tipo fixo este valor é o valor do desconto, se selecionado tipo percentual neste campo deverá ser informado o percentual de desconto.  

6- **Data Início**: **(obrigatório)** Data de início do uso do cupom, somente a partir desta data que poderá ser aplicado o cupom.  

7- **Hora do Início**: Horário de inicio que poderá ser utilizado o cupom, somente a partir da data e desta hora que será aplicado o cupom.  

8- **Data Validade**: **(obrigatório)** Data de validade do uso do cupom, após esta data não poderá mais ser aplicado o cupom.  

9- **Hora do Fim**: Horário de validade de uso do cupom, após a data e este horário não poderá mais ser aplicado o cupom.  


![image](https://user-images.githubusercontent.com/73498763/125679044-f4a26d2e-5f2c-405c-a7f4-28ff2e4078d1.png)

1- **Quantidade de Uso**: Campo para definir quantidade de vezes que o cupom gerado poderá ser utilizado. Caso este campo seja informado o mesmo cupom poderá ser utilizado a quantidade de vezes informado neste campo.  

2- **Hora Inicio Vigência**: Horário de inicio da vigência do uso do cupom. Este horário define a partir de que hora do "dia" que aquele cupom poderá ser aplicado.  

3- **Hora Fim Vigência**: Horário do fim da vigência do uso do cupom. Este horário define até que hora do "dia" que aquele cupom poderá ser aplicado.
**Obs: OS campos de vigência definem o intervalo de tempo de inicio e fim durante aquela dia ao qual poderá ser aplicado o cupom. Ex: No cupom cadastrado na imagem se fosse utilizar o cupom hoje ele só seria valido se eu o utiliza-se após as 4 da manha até as 22 da noite fora este horário o cupom não seria mais valido. (Esta vergência somente é valida dentro das datas e horários de validade do cupom.)**  

4- **Permitir que o cupom seja reutilizado pelo mesmo cliente**: Se marcado este campo e ter uma quantidade de uso preenchido o cupom poderá ser utilizado novamente pelo mesmo cliente respeitando a quantidade de uso.  

5- **Ignorar tarifa mínima ao aplicar desconto na solicitação**: Se o campo for marcado na criação do cupom, ao calcular o desconto sobre o valor da solicitação e este valor for menor que o definido na **"Tarifa Mínima"** na tela de configuração de [Serviços Por Região](https://github.com/devbasetecnologia/devservicos/wiki/Servi%C3%A7os-Por-Regi%C3%A3o) o sistema ira ignorar a tarifa mínima configurada e cobrará o valor que foi calculado com desconto. Se não for marcado ele cobrará a tarifa mínima definida.  
**Exemplo**

- **Tarifa Mínima: R$ 5,00** 
- **Desconto fixo de R$ 2,00** 
- **Valor da solicitação R$ 6,50**

**Marcado "Ignorar tarifa mínima ao aplicar desconto na solicitação":**
- **Seria cobrado R$ 4,50 do cliente e no detalhe iria mostrar um desconto aplicado de R$ 2,00;**

**Não Marcado "Ignorar tarifa mínima ao aplicar desconto na solicitação":**
- **Seria cobrado R$ 5,00 do cliente e no detalhe iria mostrar um desconto aplicado de R$ 1,50;**

6- **Campanha**: Campo para informar em forma de texto uma descrição para uma campanha, campo informativo e só é necessário informar na geração em lote exemplificado abaixo nesta documentação.  


7- **"Listar Cupom No APP"**: Marque esse campo, para que quando alguém for tentar utilizar um cupom, ele aparecerá na tela de cupom do app como disponível para utilização. Bastando apenas clicar no cupom (sem precisar digitar). Isso desde que o cupom esteja apto para o cliente (região, horario, etc).  

Veja exemplo:  
  
<img src=https://user-images.githubusercontent.com/73498763/99678300-6c28c800-2a59-11eb-9fab-7d8c84781e05.png>
  

<br></br>

## **<center>Detalhamento dos Filtros</center>**
<img src="./.attachments/image-c670825d-2a65-4e12-bc89-2048a18c93c1.png">

1- **Filial**: Campo para definir o filtro de filial para aplicação do cupom. **Se campo for selecionado o cupom só será aplicado para clientes nesta filial**;  

2- **Região**: Campo para definir o filtro de região para aplicação do cupom, **caso selecionado o cupom só será aplicado para clientes nesta região**. Para selecionar região necessário que campo de filial tenha sido selecionado anteriormente;  

3- **Cidade**: Campo para definir o filtro de cidade para aplicação do cupom, **caso selecionado o cupom só será aplicado para clientes nesta cidade**. Para selecionar uma cidade necessário que campo de região tenha sido selecionado anteriormente;  

4- **Tipo de pagamento**: Campo para definir um tipo de pagamento para aplicação do cupom. Ex: Se selecionado dinheiro o cupom só será aplicado se ao iniciar uma solicitação o cliente escolher a forma de pagamento dinheiro, caso contrário ira dar mensagem informando cliente que não poderá usar o cupom para aquele tipo de pagamento no aplicativo.  

5- **CPF/CNPJ**: Campo para filtrar um cliente pelo CPF/CNPJ, ao preencher esta campo ele irá filtrar o campo de selecionar cliente mostrando somente os clientes que possuírem aquele documento. Caso não saiba o documento poderá ser selecionado diretamente o campo de cliente. **Obs: Campo somente para filtrar o cliente ele não afeta o uso do cupom.**  

6- **Cliente**: Campo para definir um cliente especifico para uso do cupom criado. **Caso informado um cliente o cupom só será aplicado aquele cliente respeitando demais regras de uso.**  


Exemplo Uso do filtro de cliente:

Após informado o documento ele irá carregar somente aquele cliente que possuir o documento informado, conforme abaixo na imagem.

<img src="./.attachments/image-aed9f85f-6239-4ede-a6d8-83985d524a52.png">

Se não informado CPF/CNPJ ele mostrará todos os clientes cadastrados no sistema, conforme imagem abaixo.

<img src="./.attachments/image-90be9446-865f-48c4-a4e6-b5e48251fa22.png">

<br></br>

## **<center>Geração cupom em lote</center>**

Nesta tela existe a opção de geração de cupom em lote para geração de campanha, para geração em lote existe alguns campos a serem preenchidos e algumas delas só ficam visíveis após iniciado o processo. Abaixo será descrito o passo a passo para esta geração de forma exemplificada para facilitar o entendimento.

1. Necessário o preenchimento dos campos obrigatórios, conforme abaixo:

<img src="./.attachments/image-297ad47a-3ed1-4315-885f-37b27a1c2aa3.png">

_**Obs: Para geração em lote o campo de cupom não deve ser preenchido, ele será gerado pelo sistema tornando-os únicos.**_

2. Clicar no botão de "Geração campanha em lote", após clicar neste campo o sistema irá ocultar filtros que não podem ser utilizados e exibira novos campos, abaixo imagem de como ficará a tela.

 - Imagem da tela antes de clicar no botão "Geração campanha em lote":
<img src="./.attachments/image-dd313311-67d7-4501-9e51-23cb03c6e682.png">

 - Imagem da tela após de clicar no botão "Geração campanha em lote":
<img src="./.attachments/image-b0b1b3c6-0d95-4f9f-826e-3897078a09e7.png">

_**Obs: Verifique que os filtros de cliente, quantidade de uso e opção de marcar reutilização foram ocultados, estes filtros não podem ser utilizados nesta geração em lote.**_


3. Após clicar no botão de "Geração campanha em lote" o sistema irá habilitar os campos e botão de confirmação da geração, e também passará a tornar o campo de lote um campo obrigatório preenchimento senão não irá deixar gerar em lote. Abaixo imagem com os campos e detalhamento dos mesmos.

<img src="./.attachments/image-f7d62d4c-1fc6-4963-b460-5f2507a6e59e.png">

1. Campo para informar uma breve descrição da campanha. Nos cupons normais pode ser usado como um campo informativo porém para geração em lote ele se torna obrigatório ser preenchido.
2. Campo para informar quantidade de cupons que serão gerados em lote, no exemplo o sistema ira gerar 10 cupons com esta campanha e com números de cupons distintos e únicos.

4. Para geração em lote basta clicar no botão "Gerar" e o sistema gerará os cupons conforme o preenchimento.
<img src="./.attachments/image-3619400e-d49a-4c74-8db2-b28ee36597d3.png">

 - Caso queira abortar a geração é só clicar no botão "Cancelar" que o sistema irá ocultar os campos e exibir os filtros ocultos novamente
 
<img src="./.attachments/image-30e274a7-708f-4704-9ace-1bd467e1676e.png">

5. Após clicar em "Gerar" poderá verificar na listagem a geração do lote, conforme imagem abaixo:

<img src="./.attachments/image-08fa536f-de5d-473e-a0a5-c0898b952cb1.png">

<br></br>

## **<center>Alterando uma Promoção</center>**

Para alterações da promoção basta ir na parte inferior da tela onde é exibida uma listagem com todos os registros criados, achar o registro que será alterado e clicar na botão <img src="./.attachments/image-d0e0ff5f-e800-4a4e-b6de-5c7aa0666834.png">. Após carregado basta alterar o campo desejado e gravar novamente.
**Obs: Caso queira alterar uma promoção gerada em lote terá que fazer um registro por vez.**

<br></br>

## **<center>Excluindo uma Promoção</center>**

Para exclusões basta ir na parte inferior da tela onde é exibida uma listagem com todos os registros criados, achar o registro que será excluído e clicar na botão <img src="./.attachments/image-1c6d2323-db4d-4ea6-8ce3-cdfb1765a262.png">. 
**Obs: Caso esta promoção já tenha sido utilizado por algum cliente o sistema não deixará a mesma ser excluída, em caso de tentativa ira dar mensagem informando o usuário.**  

<br></br>

## **Exemplo**
Abaixo é um exemplo de como cupom é utilizado no app:

![image](https://user-images.githubusercontent.com/73498763/125681016-a4a96872-dd16-4cba-a61f-0a4ebe36aa1e.png)  

Após clicar no botão cupom, será aberta uma tela, onde o cliente poderá digitar o cupom desejado no campo "Cupom desconto" e depois clicar em aplicar.
Caso, o cupom tenha sido criado na plataforma, marcando a opção **"Listar Cupom No APP"** (como explicado mais acima), o cliente conseguirá visualizar o cupom disponível nessa tela, bastando apenas clicar sobre ele, para que ele seja aplicado. Veja imagem abaixo:    

<img src="https://user-images.githubusercontent.com/73498763/125681168-8e658469-c6de-4a4f-9efc-8762384de003.png" width="350">

Ao clicar em aplicar o sistema ira fazer as validações dos filtros e datas/horas de validade e as vigências.