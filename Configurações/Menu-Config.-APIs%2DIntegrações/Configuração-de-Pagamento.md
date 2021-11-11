- [**Introdução**](#introdução)

# **Introdução**

O sistema permite que seja cadastrado vários Gateways de Pagamento (se necessário), com chaves diferentes para cada filial. Trata-se da conta do Gateway de Pagamento para utilização no app dos pagamentos via Cartão de Crédito.  
  
Temos também o Gateway de pagamento Pagar.me onde você administrador entra em contato com eles para se cadastrar e depois disso nos passa o login e senha para configurarmos sua plataforma.

Primeiramente é necessário ter um conta Cielo, caso ainda não possua, verifique [a documentação, clicando aqui](https://github.com/devbasetecnologia/devservicos/wiki/Recebimento-via-App-com-Cart%C3%A3o-de-Cr%C3%A9dito).
Caso já tenha uma conta Cielo, você precisará das informações que constam no e-mail de "Boas Vindas".  

Ou se for o Gateway Pagar.me precisamos que nos envie por e-mail o login e senha da conta que colhemos as informações na conta e configuramos sua plataforma.

Para configurar, acesse o menu: **"Configurações > APIs/Integrações > API Pagamentos"**

![image](https://user-images.githubusercontent.com/73498763/141345795-9fba478d-d30c-4d96-b47a-a08745aa804c.png)
  



## Gravar Configuração de Pagamento 

 Tela para configuração das chaves do Gateway de Pagamento Cielo ou Pagar.me, inclusive com chaves diferentes para cada filial, se configuradas. 

Após acessar o menu, será apresentada uma tela conforme a imagem abaixo, com os tipos de APIs. Para alterar ou incluir para uma nova filial, clique no ícone de "Editar", trata-se do ícone que representa uma "pequena caneta", na linha da API desejada (nesse caso Cielo).

<img src="./.attachments/image-92f40fd1-f0ec-4661-b357-242ddf46f199.png">

Após clicar no icone de editar, será apresentado a tela conforme imagem abaixo. Com isso você pode editar o registro da Cielo e incluir uma conta para cada filial.

<img src="./.attachments/image-0812da1e-fbd7-430d-bb37-4ac89a24170e.png">

**Atenção: Para a Cielo e Pagar.me, somente os campos "Gateway Merchant" e "Gateway ApiKey" serão necessários. 
Os outros campos somente estão disponíveis para outros gateways quando estiverem liberados na plataforma futuramente (sem previsão).**

1- **"Configurações de Pagamento"**: Nos campos "superiores" é possivel cadastrar as configurações referente ao pagamento que será utilizado na plataforma. Mais abaixo será possivel cadastrar as configurações de Filiais separadamente (caso seja necessário).

2- **"Gateway_ Merchant"**: Informe nesse campo o **Merchant ID** que foi fornecido pela Cielo, após ter feito a conta com eles. Normalmente essa informação é enviada no email de "Boas Vindos" da Cielo. Veja exemplo abaixo.

3- **"Gateway_ Api Key"**: Informe nesse campo o **Merchant Key** que foi fornecido pela Cielo, após ter feito a conta com eles. Normalmente essa informação é enviada no email de "Boas Vindos" da Cielo. Veja exemplo abaixo.

Exemplo das informações da Cielo enviada por email:
<img src="./.attachments/image-1fbd8e4d-cadc-49be-b286-6a657c8a1c39.png">

4- **"Configuração por Filial"**: Caso queira utilizar contas diferentes para cada filial, basta preencher os campos dessa "caixa" e informar qual é a filial correspondente. Igual explicado acima, apenas com o campo "Filial" adicional.

5- **"Gateway_ Merchant"**: Informe nesse campo o **Merchant ID** que foi fornecido pela Cielo, após ter feito a conta com eles. Normalmente essa informação é enviada no email de "Boas Vindos" da Cielo.

6- **"Gateway_ Api Key"**: Informe nesse campo o **Merchant Key** que foi fornecido pela Cielo, após ter feito a conta com eles. Normalmente essa informação é enviada no email de "Boas Vindos" da Cielo.

7- **"Filial"**: Selecione aqui a qual filial essas informações pertencem.

8- **"Adicionar"**: Após preencher os campos informados acima, clique no botão "adicionar", para salvar as informações dessa filial.

9- **"Gravar"**: Após informar os campos necessários, clique em "Gravar", para salvar as informações referente ao pagamento.

10- **"Cancelar"**: Caso queira cancelar as alterações e informações recem digitadas, clique em Cancelar.


.
.

