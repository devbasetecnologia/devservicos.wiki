# **Introdução**

Atualmente, o sistema está integrado apenas com o Gateway de Pagamento da BF Pay. Para habilitar o recebimento via App com cartão de crédito é necessário ter uma conta na BF Pay.

Obs: uma conta bancária deve ser vinculada à conta da BF Pay, onde você irá receber o saldo das corridas que foram feitas no cartão de crédito.   

## **Qual a taxa da BF Pay?**
R: As taxas de transação de cartão inicialmente são de 3,80%. E a taxa de geração do boleto é de R$ 2,90 por boleto pago.

## **Como faço para criar uma conta na BF Pay?**
R: Caso tenha interesse, basta criar uma conta nesse link abaixo:

https://devbase.bfpay.com.br/criar  

Após criar e se logar, entrar em meus dados e enviar os documentos para análise.

## **Requisitos para utilização do BF Pay**

R: Para utilização do gateway da BF Pay, é necessário que o sistema "Antifraude" esteja cadastrado em sua plataforma.
Para isso, é preciso ter uma conta com a empresa NewDbase, que é a responsável pelo sistema "Antifraude", pois é ela que faz a verificação de CPF junto a "Receita federal".  

O custo é de aproximadamente R$ 0,17 centavos (por consulta), e o Antifraude precisa estar ligado no modo "Severo".
Para saber mais sobre o "antifraude", [verifique o topico sobre esse assunto clicando aqui](https://github.com/devbasetecnologia/devmobility/wiki/Antifraude).

## **Após criar a conta o que devo fazer?**
R: Apenas avisar a gente.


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



## **Caso a BF Pay solicite algum "Comprovante de Transação" e/ou "Autorização de Pagamento"**

Você pode em algum momento precisar de um "comprovante de transação" ou uma "autorização de pagamento" do sistema, para verificação.
Caso isso aconteça, sugerimos montar um documento word, com o print do "detalhe da solicitação", um print do conteúdo do "análisar rota realizada" dessa solicitação, e o print do "orderID" da mesma solicitação (dentro dos detalhes da solicitação, parte "Pagamento", veja mais abaixo o exemplo)

Além disso, um print da "consulta desse OrderID" direto do painel da BF Pay, também pode ser necessário e ajudar.

**Como pegar a "Order ID" de uma solicitação** 
Dentro do detalhe da solicitação, no campo "Pagamento", tem uma coluna "Order ID" que registra essa informação para chamadas em cartão de crédito. 
Com essa "Order ID" é possível ver/consultar essa transação dentro de sua conta BF Pay.

<img src="./.attachments/image-a10a3c35-c143-4339-8079-79ed0aa92d0a.png">


