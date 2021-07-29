- [APP](#app)
- [Painel do Administrador](#painel-do-administrador)

É possível fazer a recarga para o Cliente tanto pelo aplicativo quanto pela área do administrador. Abaixo encontra-se um passo a passo de como se adicionar um valor ao saldo do cliente através da recarga.
# APP
---
Para que a opção **"Adicionar Saldo"** esteja presente no app do passageiro (conforme mostrado mais abaixo), primeiramente é necessário acessar o menu **"Financeiro > Tipo de pagamento acerto"**, e marcar a opção **"Utiliza Recarga Cliente" dentro do tipo "Cartão de Crédito"**.

<img src="./.attachments/image-cf6fd1e2-8c79-4369-b8ee-b28336f94981.png">

- Com essa opção marcada, no menu do cliente, é necessário tocar na opção **Forma de Pagamento** como demonstra a imagem abaixo.

<img src="./.attachments/image-9d923d80-89f1-405c-b925-f10b75e41781.png" width="240">

- Na tela que irá abrir, o cliente dever clicar em **"Adicionar Saldo"**

<img src="./.attachments/image-e6855cbc-c90e-4c10-9630-c70957374d15.png" width="240">

- Uma nova tela será aberta onde ele poderá escolher o valor e a forma de pagamento (cartão) que ele usará para pagar pelo saldo que será creditado a ele.

- **Atenção: os valores que são apresentados na tela de "adicionar saldo", são definidos na plataforma, dentro do menu "Financeiro > Valores Recarga".** Nessa tela, além de definir os valores para recarga, é possivel definir também os descontos em cada valor, se desejar.

<img src="./.attachments/image-77f5d30f-7abc-4e0b-bce8-6c8c5413713b.png" width="240">   <img src="./.attachments/image-2850a781-6f2b-484e-96ff-3e1477169d3a.png" width="240">  <img src="./.attachments/image-879a4563-2c3d-4466-8cf7-4dfc4f69394b.png"  width="240">

# Painel do Administrador
---
Através do painel do administrador, no menu **Clientes > Listar** utilize os filtros para encontrar o cliente desejado, e clicando no botão **Ações** escolha a opção **Realizar Acerto**.
Escolha o Tipo de pagamento desejado (não é possível realizar um pagamento por cartão de crédito no painel do administrador), o valor e a operação. Para **ADICIONAR** um saldo a cliente, escolha a operação **Adicionar ao Saldo**.
Após gravar o cliente terá este valor adicionado ao seu saldo.

Caso o saldo esteja negativo anteriormente, a tela irá trazer automaticamente a operação preenchida como **Adicionar ao Saldo** e o valor suficiente para **zerar** o saldo, podendo ser alterado para o valor que o administrador desejar

Esta movimentação ira criar um registro na tabela de saldo do cliente com o Motivo Saldo: **2 - Recarga**, mais informações podem ser encontradas no link a seguir: [Histórico de Saldo](https://github.com/devbasetecnologia/devservicos/wiki//Hist%C3%B3rico-de-Saldo?anchor=painel-do-administrador)