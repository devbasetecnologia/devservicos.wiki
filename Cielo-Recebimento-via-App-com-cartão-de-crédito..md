 **ATENÇÃO: Abaixo segue orientação para clientes que ainda utilizam a Cielo nos Recebimentos via App com cartão de crédito.**

- [**Introdução**](#introdução)
  * [**Qual a taxa da Cielo?**](#qual-a-taxa-da-cielo)
  * [**Como faço para criar uma conta na Cielo?**](#como-faço-para-criar-uma-conta-na-cielo)
  * [**Após criar a conta o que devo fazer?**](#após-criar-a-conta-o-que-devo-fazer)
  * [**Como faço para calcular o saldo do prestador levando em consideração recebimentos em cartão e dinheiro?**](#como-faço-para-calcular-o-saldo-do-prestador-levando-em-consideração-recebimentos-em-cartão-e-dinheiro)
  * [**Mensagem "Credenciais Inválidas" ao usar pagamento Cartão de Crédito**](#mensagem-credenciais-inválidas-ao-usar-pagamento-cartão-de-crédito)
  * [**Caso a Cielo solicite algum "Comprovante de Transação" e/ou "Autorização de Pagamento"**](#caso-a-cielo-solicite-algum-comprovante-de-transação-eou-autorização-de-pagamento)  
  * [**Orientação para a Cielo sobre o funcionamento do sistema.**](#orientação-para-a-cielo-sobre-o-funcionamento-do-sistema)

# **Introdução**

**Essas informações são apenas para clientes "antigos" que utilizam o Gateway de Pagamento da Cielo.**
Atualmente o sistema não opera mais com esse Gateway da Cielo, somente o Gateway da BF Pay (veja documentação sobre a BF Pay nessa wiki).

Obs: a conta deve ser criada a partir de um CNPJ, **contas de pessoa física podem não funcionar corretamente no sistema**.

Obs: uma conta bancária deve ser vinculada à conta da Cielo, onde você irá receber o saldo das corridas que foram feitas no cartão de crédito. **Esta conta deverá estar vinculada ao CNPJ da sua conta Cielo**.


## **Qual a taxa da Cielo?**
R: Essa contratação é feita entre você a Cielo, nesse caso a DevBase não tem interferência no valor da sua taxa, nem com outras questões relacionadas a sua conta.
Você pode verificar a taxa diretamente no site da Cielo **E** até mesmo tentar uma negociação para obter taxas melhores. No link abaixo você pode conferir as taxas padrões e verificar os números para contato telefônico diretamente com a Cielo:
https://www.cielo.com.br/e-commerce/api/

## **Como faço para criar uma conta na Cielo?**
R: **Atenção: conforme orientado mais acima, essas informações são apenas para clientes "antigos" que utilizam o Gateway de Pagamento da Cielo.**
Atualmente o sistema não opera mais com esse Gateway da Cielo, somente o Gateway da BF Pay (veja documentação sobre a BF Pay nessa wiki).

https://www.cielo.com.br/e-commerce/api/

- **"API Cielo e-Commerce NEW COMMERCE"** (veja imagem mais abaixo).

## **Após criar a conta o que devo fazer?**
R: A Cielo pode levar alguns dias para aprovar sua conta. Quando aprovada você receberá um e-mail de boas vindas, que deverá conter o seu número de estabelecimento, Merchant ID e Merchant Key, parecido com a imagem abaixo: 

- **ATENÇÃO:** Você deverá encaminhar este e-mail para **suporte@devbase.com.br.**


<img src="./.attachments/image-d79eaace-0eb5-4f8c-b194-f6b3b546d295.png">

Ao receber o e-mail, a equipe da DevBase fará a configuração dessas chaves da conta Cielo no sistema, e ele passará a aceitar pagamento em cartão de crédito via App.

## **Como faço para calcular o saldo do prestador levando em consideração recebimentos em cartão e dinheiro?**
R: Você não precisa calcular o saldo, o sistema faz este cálculo. O prestador poderá verificar o seu saldo no menu do aplicativo **Menu > Finaceiro > Saldo**: 

<img src="./.attachments/image-de66a04c-6add-4ed9-a18a-c19b9eba54d3.png" width="225">

Uma breve descrição sobre os valores do resumo apresentado na tela do app do prestador:
**Saldo** = Diferença entre os valores para receber da plataforma e os valores para repassar para a plataforma

O relatório financeiro do painel adm apresenta o saldo utilizando o mesmo conceito.


E como administrador você poderá encontrar este mesmo saldo no painel administrativo pela tela **Menu > Prestadores > Financeiro Prestadores**:

<img src="./.attachments/image-974bdd2d-9597-4ca6-9d1b-4d8ef6af3495.png">

Este relatório calcula o saldo de acordo com o filtro exibido na tela (todos os campos). Ex: se o período **DE** dia 01/09 **ATÉ** 25/09 for selecionado, o valor do saldo por prestador será somente deste período.

Obs: o saldo negativo significa que o prestador deve repasses à plataforma (por corridas feitas em dinheiro ou outro meio de pagamento que ficou sob os cuidados do prestador). O saldo positivo significa que a plataforma deve repasses ao prestador (por corridas feitas em cartão de crédito via APP ou Faturado).

Para efetuar uma baixa do saldo, selecione o período que deseja acertar, o motorista ou qualquer outro filtro que desejar e pressione o botão **Efetuar Baixa/Acerto** localizado abaixo da Grid nesta mesma tela (canto inferior esquerdo):
<img src="./.attachments/image-eb22d8bf-41aa-4c25-ba04-54e529454c42.png">


## **Mensagem "Credenciais Inválidas" ao usar pagamento Cartão de Crédito**

Caso o app do passageiro, apresente a seguinte mensagem **"Credenciais Inválidas"** (veja imagem abaixo), ao tentar usar a forma de pagamento Cartão de Crédito, trata-se de algum bloqueio na sua conta da Cielo. É necessário entrar em contato com eles (cielo) e verificar o que houve para solicitar a normalização.

Tenha em mãos os dados do seu estabelecimento no momento do contato.
**Canais para contato Cielo:**

- 4002-5472 (Capitais e regiões metropolitanas)

- 0800 570 8472 (Demais regiões)

<img src="./.attachments/image-55350eab-10e0-4eea-ba3d-5fe9b69bcdd0.png" width="250">
.

## **Caso a Cielo solicite algum "Comprovante de Transação" e/ou "Autorização de Pagamento"**

Após algum tempo que a conta Cielo esteja cadastrada e sendo utilizada no sistema, a cielo pode solicitar um "comprovante de transação" ou uma "autorização de pagamento" do sistema, para verificação.
Caso isso aconteça, sugerimos montar um documento word, com o print do "detalhe da solicitação", um print do conteúdo do "análisar rota realizada" dessa solicitação, e o print do "orderID" da mesma solicitação (dentro dos detalhes da solicitação, parte "Pagamento", veja mais abaixo o exemplo)

Além disso, um print da "consulta desse OrderID" direto do painel da Cielo, também pode ser necessário e ajudar.

**Como pegar a "Order ID" de uma solicitação** 
Dentro do detalhe da solicitação, no campo "Pagamento", tem uma coluna "Order ID" que registra essa informação para chamadas em cartão de crédito. 
Com essa "Order ID" é possível ver/consultar essa transação dentro de sua conta Cielo.

<img src="./.attachments/image-a10a3c35-c143-4339-8079-79ed0aa92d0a.png">

## **Orientação para a Cielo sobre o funcionamento do sistema.**

Caso a Cielo solicite alguma explicação, sobre como o sistema funciona, segue algumas orientações abaixo com um exemplo:

- Trata-se de um sistema de Mobilidade Urbana, portanto realiza muitas transações de autorização sem e com captura, e a maiorias das nossas transações são de valores monetários baixos e muitas vezes repetidos, por conta da tarifagem mínima, e quando o cliente solicita o cancelamento de um serviço, será realizado a devolução do valor para ele.

### Segue uma explanação básica de como funciona o sistema de cobrança do aplicativo:

- O usuário pede a corrida, informa o pagamento, o sistema faz a transação de autorização, aí se ocorre o cancelamento pelo lado do motorista ou do cliente, temos que cancelar a autorização, para sumir da fatura da pessoa. Essa pré-autorização é só para ver se o cartão tem fundos e liberar a corrida.

- Se a corrida for finalizada, faz a captura (cobrança efetiva). Pode ocorrer também o cancelamento da autorização e a criação de outra, quando no final da corrida o valor for maior que o estimado.
Por exemplo: fazemos uma autorização de R$ 10,00, mas no final da corrida o valor é de R$ 15,00. O sistema cancela a autorização de R$ 10,00 e faz uma nova de R$ 15,00.
