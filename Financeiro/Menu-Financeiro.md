- [Introdução](#introdução)
- [Bancos](#bancos)
- [Tipo Pagamento](#tipo-pagamento)
  * [Relação de Tipos de pagamento](#relação-de-tipos-de-pagamento)
- [Configurar Acertos](#configurar-acertos)
- [Tipo de Pagamento Acerto](#tipo-de-pagamento-acerto)
- [Periodicidade de Acerto](#periodicidade-de-acerto)
- [Pagamentos Acerto](#pagamentos-acerto)
- [Históricos](#históricos)

# Introdução
---
O sistema permite uma série de configurações dentro da área financeira, é possível configurar os dias para a realização do acerto, tipos de pagamentos aceitos para o acerto, os valores da recarga, etc. Leia esta documentação para mais detalhes sobre as configurações possíveis. Todas essas funcionalidades podem ser acessadas através da área **Financeiro** no menu.

![image](https://user-images.githubusercontent.com/73498763/119363873-b139eb00-bc84-11eb-8728-c1363d6605cf.png)

# Bancos
Através do menu **Financeiro > Bancos** é possível cadastrar os bancos que podem ser utilizados para o cadastro de conta bancária do prestador.

# Tipo Pagamento
---
Através do menu **Financeiro > Tipo de Pagamento**, é possível configurar quais são os tipos de pagamento aceitos pelo sistema para a realização de solicitações.
Ao acessar a função, será apresentada uma tela em modo de inclusão de novo registro, com todos os campos em branco:

![image](https://user-images.githubusercontent.com/73498763/126367273-2ce08b91-268f-400f-ad4e-1ddafb31a4d8.png)  


1- **Descrição:** A Descrição aparecerá no aplicativo indicando qual é a forma de pagamento.

2- **Taxa Fixa:** É um valor que será **repassado para a plataforma**, adicionalmente ao já configurado no serviço. Não pode ser utilizado em serviços do tipo "entrega".
- **Atenção:** o valor informado nesse campo, **NÃO** será adicionado ao valor da corrida. Trata-se apenas do valor que será repassado para a plataforma, "a mais" do que o valor já configurado nos serviços que utilizem essa forma de pagamento. **O valor da corrida não será alterado.**
- **Exemplo:** Uma corrida de **R$20,00** onde o repasse é de **25%**, O valor da corrida seria dividido em **R$15,00** para o prestador e **R$5,00** para a plataforma. Ao colocar uma taxa fixa de **R$2,00**, além dos **R$5,00**, a plataforma receberá mais **R$2,00**. Ficando **R$13,00** para o prestador e **R$7,00** para a plataforma.
- O valor definido aqui é somado ao repasse que é feito para a plataforma. Caso queira que esse valor não seja repassado para a plataforma, e ao invés disso, seja "somado" ao valor do prestador, é necessário definir o valor como "negativo" (ex.: "-3,00"). 
Dessa forma a plataforma "deixará" de receber esse valor (no caso receberá "a menos"), e com isso o valor ficará para o prestador (no caso ele receberá esse valor "a mais" já que não foi para a plataforma). Veja exemplo abaixo:

<img src="./.attachments/image-003a9015-0469-4747-a5e8-9a6f815867d1.png">

3- **Taxa Percentual**: funciona da mesma forma que a **Taxa Fixa**, porém o valor não será fixo e sim um valor percentual da corrida. Pode ser utilizado em tipos de solicitações de "Entrega".

4- **Posse Pagamento:** define quem terá a posse do pagamento (e precisará fazer o  repasse, caso ele exista) quando o cliente realizar o pagamento.

- **Exemplo:** O pagamento em **dinheiro** fica em **posse do prestador**, então quando existe repasse, o prestador que tem posse do pagamento repassa o valor da plataforma para ela. O pagamento em **cartão de crédito** fica em **posse da plataforma**, então quando o cliente paga pelo cartão de crédito através do aplicativo, a plataforma precisa repassar o valor do prestador para ele. 

5- **Ativo:** define se o tipo de pagamento aparecerá ou não como opção de pagamento.

6- **Depende do Prestador:** Marcando essa opção, define se o pagamento aparece para todos os prestadores ou não.
- Se este indicador **estiver marcado**, o tipo de pagamento estará disponível apenas para os prestadores que estiverem selecionados. Se **NÃO estiver marcado**, todos os prestadores terão este tipo de pagamento ativo.

**Campo Desativado** - **Calcular Retorno Para Pagamento:** Opção desativada do DevServiços.

7- **Serviços Profissionais:** Marque essa opção se esse deseja habilitar este meio de pagamento para os Serviços Profissionais.  

8- **Permitir Desabilitar o Tipo de Pagamento Pelo Prestador:** Selecionando esta opção como o nome já diz você permite que o Prestador desabilite o Tipo de pagamento que não deseja atender no momento, diretamente no App do Prestador.
Ex: Atendimentos Noturnos o prestador quer receber apenas em Cartão App ou Máquininha de Cartão, ele pode desabilitar a opção Tipo de pagamento Dinheiro, caso esta opção estava marcada.

9- **Gravar:** Para incluir um novo registro, basta popular cada um dos campos, e **Gravar**.


## **Relação de Tipos de pagamento**
No final da tela, existe uma Grid que lista os Serviços por Região já cadastrados. 
- **Atenção:** Os registros que não tem o ícone de excluir, são obrigatórios no sistema, eles não devem ser editados, apenas inativados caso o administrador do sistema não queira utilizar esse tipo de pagamento.

![image](https://user-images.githubusercontent.com/73498763/126344524-a7114102-d15a-43c7-aec2-0a78861b6944.png)  

1- **Editar:** Clique nesse ícone, para editar um tipo de pagamento.

2- **Excluir:** Clique nesse ícone, para excluir um tipo de pagamento. 
- **Lembrando:** Conforme informado acima, os registros que não tem o icone de excluir, não devem ser editados também, pois são obrigatórios para o funcionamento do sistema. Apenas podem ser "inativados" se necessário.

# Configurar Acertos
---
Através do menu **Financeiro > Configurar Acertos**, é possível acessar a tela que configura em quais dias o acerto pós pago será cobrado, e qual o limite negativo para o acerto pré pago.

![image](https://user-images.githubusercontent.com/73498763/126368414-a2b4c89a-0169-4985-998d-9dd94af1d14c.png)  

1- **Dia Acerto Semanal:** Dia da semana em que os prestadores **pós pagos** que tiverem com opção **Semanal** configurada na **Periodicidade** devem ser cobrados. O dia da semana deverá ser informado. Ex: 1 Domingo, 2 Segunda, 3 Terça, 4 Quarta, 5 Quinta, 6 Sexta e 7 Sábado.

2- **Acerto Primeira Quinzena:** Dia em que os prestadores **pós pagos** que tiverem com opção **Quinzenal** configurada na **Periodicidade** - devem ser cobrados na primeira metade do mês. 

3- **Acerto Segunda Quinzena:** Dia em que os prestadores **pós pagos** que tiverem com opção **Quinzenal** configurada na **Periodicidade** - devem ser cobrados na segunda metade do mês. 

4- **Dia Acerto Mensal:** Dia em que os prestadores pós pagos que estiverem com opção **Mensal** configurada na **Periodicidade** devem ser cobrados

5- **Dias Verificação Pagamento:** (legado - sem utilidade).

6- **Limite Negativo:** Limite que o saldo do prestador que estiver configurado como **Pré Pagos** pode ficar negativado até que ele pare de receber chamadas em que o valor fique em **posse do prestador**.

- **Exemplo:** Se o limite configurado estiver em **-50,00**, e o saldo do prestador for **-R$35,00**, ele ainda continuará recebendo chamadas no dinheiro, quando passar deste limite, ele receberá apenas chamadas que o pagamento fique em **posse da plataforma** como as chamadas de **cartão de crédito** ou **saldo**.

7- **Pós Pago - Tolerância Negativo:** A tolerância negativa faz com que se o prestador esteja devendo um valor que esteja entre a tolerância e zero tenha seu pagamento postergado para a próxima data de vencimento e não fique inadimplente. Este campo também pode ser usado como filtro na tela [**Prestadores > Financeiro Prestadores**](https://github.com/devbasetecnologia/devservicos/wiki/Financeiro-Prestadores) para filtrar os prestadores que tem o valor a pagar abaixo desta tolerância.

8- **Pós Pago - Tolerância Positivo:** Este campo pode ser usado como filtro na tela [**Prestadores > Financeiro Prestadores**](https://github.com/devbasetecnologia/devservicos/wiki/Financeiro-Prestadores) para filtrar os prestadores que tem o valor a pagar a cima desta tolerância.

9- **Vencimento Dias Depois Deixar Para Próximo:** Quantidade de dias que o prestador terá seu pagamento com vencimento para o próximo período quando acaba de ser cadastrado. 

- **Exemplo:** O prestador foi cadastrado como **Pós Pago - Quinzenal** no dia 13, e o **Acerto Primeira Quinzena** é dia 15. Se o **Vencimento Dias Depois Deixar Para Próximo** for 3, ele terá seu acerto cobrado apenas na **Segunda Quinzena**

10- **Pós Pago - Dias Tolerância:** Permite que o prestador pague a quantidade de dias configurada após a data de vencimento. Por exemplo: Se um prestador tem vencimento mensal para dia 20, e o campo **Pós Pago - Dias Tolerância** estiver com um valor de 3, o prestador poderá pagar até o dia 24.

11- **Pré-Pago - Valor Mínimo para Saque:** Campo de configuração de limite mínimo para o prestador Pré-Pago solicitar Saque do Saldo de sua Carteira direto para a Plataforma.

12- **Pós-Pago - Valor Mínimo para Saque:** Campo de configuração de limite mínimo para o prestador Pós-Pago solicitar Saque do Saldo de sua Carteira direto para a Plataforma.


# Tipo de Pagamento Acerto
---
Através do menu **Financeiro > Tipo de Pagamento Acerto** é possível ver as formas de pagamento disponíveis para realizar o acerto. Estas formas de pagamento não devem ser alteradas (apenas ativas ou inativas). O forma de pagamento **1 - Cartão de Crédito** é para uso exclusivo do aplicativo, as outras disponíveis são para a utilização do administrador do sistema.

<img src="./.attachments/image-811ffe37-2815-40ee-9155-87c0d6565f9f.png">

Ao editar um "tipo de pagamento acerto", é possível definir se esse tipo será permitido através da recarga no app do Cliente e/ou do Prestador. Basta marcar as opções desejadas conforme imagem acima.
Após marcar a opção do prestador, o botão "Adicionar créditos" ficará disponível para prestadores com plano Pré-Pago (imagem abaixo), desde que os "Valores de Recarga" estejam disponiveis (verificar no menu: Financeiro > Valores recarga).

<img src="./.attachments/image-c83ef2d0-6eca-4c6d-a0ed-d5cb5a2886e0.png" width="250">

# Periodicidade de Acerto
---
Através do menu **Financeiro > Periodicidade de Acerto** é possível ver as Periodicidades disponíveis para a configuração do acerto. Estas periodicidades não devem ser alteradas pois são usadas para processos internos do sistema (apenas podem ser ativas ou inativas).

# Pagamentos Acerto
---
Através do menu **Financeiro > Pagamentos Acerto** é possível ver os detalhes de cada acerto realizado pelo prestador, pelo cliente ou pelo administrador, e também para editar os acertos que ainda estão **pendentes**. Para mais detalhes da realização dos acertos veja as seguintes documentações: **[Recarga - Cliente](https://github.com/devbasetecnologia/devservicos/wiki/Recarga-(-Cliente-)), [Acerto - Cliente](https://github.com/devbasetecnologia/devservicos/wiki/Acerto-Cliente), [Recarga - Prestador](https://github.com/devbasetecnologia/devservicos/wiki/Recarga-e-Retirada-de-Saldo-(-Prestador-)), [Acerto - Prestador](https://github.com/devbasetecnologia/devservicos/wiki/Acerto-Prestador)**

# Históricos
---
As telas acessadas através do menu **Financeiro** chamadas de **Hist. Saldo Prestador**, **Hist. Saldo Cliente**, **Hist. Saldo Pendente** e **Hist. Saldo Plataforma** são explicadas na documentação a seguir junto com um vídeo exemplificando sua utilização: **[Histórico de Saldo - Painel do Administrador](https://github.com/devbasetecnologia/devservicos/wiki//Hist%C3%B3rico-de-Saldo?anchor=painel-do-administrador)**
Na mesma página existe uma explicação detalhada sobre os motivos encontrados em cada registro de histórico.

.

