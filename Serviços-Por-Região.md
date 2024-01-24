- [**Serviços Por Região**](#serviços-por-região)
  * [**Gravar Serviço por Região**](#gravar-serviço-por-região)
  * [**Detalhamento dos Parâmetros**](#detalhamento-dos-parâmetros)
  * [**Parâmetros para Cálculo do Valor da Corrida**](#parâmetros-para-cálculo-do-valor-da-corrida)
  * [**Retirada/Retorno**](#retiradaretorno)
  * [**Cancelamento**](#cancelamento)
  * [**Recálculo do Valor da Corrida**](#recálculo-do-valor-da-corrida)
  * [**Outros Dados**](#outros-dados)
  * [**Faixas de Preço**](#faixas-de-preço)
  * [**Faixa Preço Cidade**](#faixa-preço-cidade)
  * [**Parametros para Cálculo de Espera**](#parametros-para-cálculo-de-espera)

# **Serviços Por Região**

A definição das particularidades de cada tipo de serviço, incluindo todas as tarifas e configurações de distância, raio de atendimento, tolerâncias, etc; são todas feitas no cadastro de Serviços por Região.

- **Atenção:** Os "Serviços por região", são criados automaticamente pelo sistema, sempre que é cadastrada uma nova "Região", ou um novo "Serviço". 
Para mais informações, consulte os tópicos sobre [SERVIÇOS](https://github.com/devbasetecnologia/devservicos/wiki//SERVIÇOS), e também sobre [Filiais e Regiões](https://github.com/devbasetecnologia/devservicos/wiki/Filiais-e-Regiões).

O caminho para acessar esse cadastro é: **"Configurações > Serviços por Região > Profissional"** ou **"Configurações > Serviço por Região > Viagem/Devolução"**

![image](https://github.com/devbasetecnologia/devservicos/assets/73498763/be5d1e08-e052-49c0-93ad-00b7a37990b3)

Esse cadastro é importante, pois concentra muitas configurações que impactam diretamente no funcionamento da plataforma. Aqui são definidas a maioria das regras para o cálculo do valor do Serviço, e outras configurações que mudam o comportamento do aplicativo para o usuário e para o Profissional (raio de atendimento, regras para cobrança de cancelamento, cobrança de retirada em longas distâncias, etc)

Ao acessar a função, será apresentada uma tela em modo de inclusão de novo registro, com todos os campos em branco (sem valor), como mostrado mais abaixo.  

- **Atenção:** Quando um novo serviço é criado, o sistema já **"replica"** esses serviços para cada região **automaticamente**, ou seja, o sistema cria os "Serviços por região", bastando apenas acessar essa tela e configurá-los conforme sua necessidade (através do icone de "editar"). 
**Não é necessário "criar" o serviço por região**. O mesmo acontece quando é criado uma nova Região (os serviços cadastrados são replicados para a nova região).
**Somente** devemos criar um novo "Serviço por Região", caso ele tenha sido "excluído" anteriormente, e seja necessário "recriá-lo".  

No final da tela, existe uma Grid que lista os Serviços por Região já cadastrados. É aqui que devemos altera as informações dos serviços por região que já foram criados automaticamente, como explicado acima.  
No canto direito estão os comandos (1) editar e (2) excluir.   
Recomendamos nunca excluir um serviço por região, pois ele pode ter criado vinculos em outras tabelas. Apenas edite esses serviços, e caso não queira mais utilizar algum deles, mude o status dele para "Inativo" (após clicar para "Editar").
  
![image](https://user-images.githubusercontent.com/73498763/101907214-ff58a780-3b98-11eb-92a6-cdbdc8e769d1.png)

## **Gravar Serviço por Região**

![image](https://user-images.githubusercontent.com/73498763/101904835-39c04580-3b95-11eb-983a-ae50fb17418c.png)  


- **Lembrando novamente:** Quando um novo serviço é criado, o sistema já **"replica"** esses serviços para cada região **automaticamente**, ou seja, o sistema cria os "Serviços por região", bastando apenas acessar essa tela e configurá-los conforme sua necessidade (através do icone de "editar"). 
**Não é necessário "criar" o serviço por região**. O mesmo acontece quando é criado uma nova Região (os serviços cadastrados são replicados para a nova região).
**Somente** devemos criar um novo "Serviço por Região", caso ele tenha sido "excluído" anteriormente, e seja necessário "recriá-lo".

Para incluir um novo registro, caso ele tenha sido excluído conforme explicado acima, basta peencher cada um dos campos. Veja abaixo as instruções de cada um dos campos presentes na tela:

1- **ID**: Número Identificador gerado automaticamente.

2- **Serviço**: Selecionar o tipo de serviço cadastrado.

3- **Filial**: Filial do parâmetro Item de Serviço

4- **Região**: Região do parâmetro Item de Serviço

5- **Minutos de Antecedência Agendamento**: Parâmetro apenas para serviço conveniado. Define com quantos minutos de antecedência para iniciar a chamada de prestadores para realizar o atendimento da solicitação.

6- **Raio Atendimento**: Permite definir a distância do raio de atendimento em KMs. Esse raio é baseado na origem da solicitação (passageiro). Sempre que é feita uma solicitação, o sistema procura os motoristas on-line disponíveis no raio de atendimento definido nesse campo. Caso não encontre, o status da solicitação ficará como "Fora do raio de atendimento". Esse raio é medido em linha reta em relação a origem.

7- **Status**: Permite ativar ou desativar o serviço para essa filial/região. Apenas serviços ativos  aparecem para os passageiros no aplicativo.

8- **Data/Hora Cadastro**: Exibe a Data e hora da realização do cadastro automaticamente.

9- **Exibe Cliente**: Mostra o nome do cliente para o prestador, na tela de aceitação de corrida.

10- **Exibe Endereço**: Mostra os endereços da corrida para o prestador, na tela de aceitação de corrida.

11- **Exibe Mensagem PopUp**: Muda a forma como o serviço será exibido para o passageiro no aplicativo, na lista de serviços disponíveis:
Irá aparecer uma mensagem em cima dos ícones dos serviços disponíveis. Quando o usuário clicar em cima do nome do serviço (X, nesse exemplo), será aberta uma janela PopUp com a mensagem que tiver cadastrada no parâmetro Mensagem.


<img src="./.attachments/image-84a89d1d-c993-472a-9d08-66fb8033b1bd.png" width="300">

12- **Corrida Prestador** (Maçaneta): Esse parâmetro permite ao prestador iniciar uma corrida, mesmo sem que um cliente realize uma solicitação (conhecido também como "maçaneta"). 
Quando o parâmetro estiver marcado, o aplicativo do prestador apresentará um botão "Abrir Corrida".

<img src="./.attachments/image-6be89fe1-ff10-47ff-b8e7-10d09410d8f2.png" width="300">

13- **Valor Combinado**: Atenção: Essa opção funciona apenas se a opção "Corrida prestador" estiver marcada. Ao marcar esse parâmetro, o prestador tem a opção de definir um valor para a Corrida prestador (maçaneta). O aplicativo mostrará o botão "Valor Combinado". Se preferir não definir o valor, o prestador ainda poderá clicar em "Calcular Valor", que o sistema realizará o cálculo normalmente. 

<img src="./.attachments/image-210bd99c-fd96-41d7-b65f-71d3b9b30c79.png" width="300">

14- **Utiliza Tabela Dinâmica**: Marque essa opção, caso tenha configurado uma Tarifa dinâmica para essa região, e queira ativá-la nesse serviço por região. Trata-se das regras de precificação que podem ser cadastradas. Para mais informações, consulte as orientações sobre [Tabela Dinâmica, ou clique aqui.](https://github.com/devbasetecnologia/devservicos/wiki/Tabela-Din%C3%A2mica-(-Cadastrar-Tarifa-))  


15- **Iniciar Coleta ao Aceitar**: (somente para o serviço do tipo "Entrega") Marque essa opção, se quiser que logo após o prestador aceitar a coleta, o app abra automaticamente a opção de para realizar a coleta. Dessa forma o motorista não precisará ir até o menu de "coletas" no app e iniciar a corrida.
***Por padrão, caso essa opção não esteja marcada, quando o motorista recebe a solicitação de um serviço de entrega, ele precisa aceitar e depois acessar o menu Coletas no app para iniciar.***
  


## **Detalhamento dos Parâmetros**

A seguir, será apresentada uma descrição detalhada de cada um dos parâmetros constantes no cadastro de Serviços por Região.

## **Parâmetros para Cálculo do Valor da Corrida**

<img src="./.attachments/image-68dbde86-694b-4f8f-870d-9cb716af772b.png">


1- **Tarifa Mínima**: valor mínimo a ser cobrado do cliente em um Serviço. Caso o valor calculado pelo sistema seja inferior ao valor definido nesse parâmetro, será cobrado, ao invés disso, o valor da Tarifa Mínima.
- **Atenção:** a Tarifa Mínima é sempre a última verificação na hora do cálculo de uma solicitação. Ou seja, se a somatória da distância, tempo, parada adicional, etc, ficarem abaixo da tarifa mínima, o sistema cobrará o valor dela.

2- **Tarifa 2 Sobre Tarifa Mínima**: Fator multiplicador a ser aplicado sobre a tarifa mínima em horário noturno. Por ex, um fator de 1,15 aumentará a tarifa mínima em 15%

3- **Preço Base**: É o valor-base, inicial, que é cobrado em todo Serviço.

4- **Tarifa 2 Sobre Preço Base**: Fator multiplicador a ser aplicado sobre o preço base em horário noturno. Por ex, um fator de 1,13 aumentará o preço base em 13%

5- **Preço por km**: valor por km rodado pelo motorista.

6- **Tarifa 2 Sobre Preço por km**: Fator multiplicador a ser aplicado sobre o preço por km em horário noturno. Por ex, um fator de 1,25 aumentará o preço por km em 25%

7- **Preço por Minuto**: valor por minuto decorrido desde o início da viagem até o momento da finalização por parte do motorista.

8- **Tarifa 2 Sobre Preço por Minuto**: Fator multiplicador a ser aplicado sobre o preço por minuto em horário noturno. Por ex, um fator de 1,04 aumentará o preço por minuto em 4%.

- Em um exemplo de configuração, temos os seguintes parâmetros:

Preço Mínimo: 12,00
Preço Base: 4,00
Preço por km: 1,05
Preço por Minuto: 0,75

- Com base nesses parâmetros, o valor da viagem seria:

**Viagem 1: 4,5 km, 11 minutos**.
Valor calculado pelo sistema: (4,00) + (4,5 * 1,05) + (11 * 0,75) = 16,975
Valor final da corrida: 16,97

**Viagem 2: 2,5 km, 5 minutos**.
Valor calculado pelo sistema: (4,00) + (2,5 * 1,05) + (5 * 0,75) = 10,375
Valor final da corrida: 12,00


9- **Tipo de Repasse**: Define a modalidade de repasse de valor para a plataforma: Porcentagem ou Valor Fixo.
- **Atenção:** Serviços do tipo **"entrega"** (coleta/entrega) **somente** podem utilizar o repasse do tipo **"porcentagem"**. 
*Isso é necessário, pois uma solicitação de entrega pode ser realizada por mais de um prestador (ex.: Um prestador faz a coleta, e outro realiza a entrega), e assim o sistema consegue fazer o "rateio" entre os prestadores. Não é possível utilizar o valor fixo nesse caso.*
  
10- **Valor do Repasse**: Aqui é definido qual o valor do repasse. Funciona de acordo com o que foi definido no parâmetro Tipo de Repasse: se no campo Valor do Repasse estiver definido o valor 10, e no campo Tipo de Repasse estiver como Porcentagem, o repasse será 10% do valor total da corrida. Se Tipo de Repasse for Valor Fixo, o repasse será de 10 reais, independente do valor da corrida.
**(Obs: também é possível configurar valores/percentuais de repasse adicionais nos cadastros de [Grupos](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/13/Grupos) e [Tipos de Pagamento](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/56/Menu-Financeiro?anchor=tipo-pagamento)**

11- **Preço por Parada Adicional**: Define o valor a ser somado ao total da viagem para cada parada adicional além da primeira.
- **Atenção:** o preço da parada adicional entra na somatória de distância, tempo, e demais itens. Ou seja, se essa somatória, ficar abaixo da tarifa mínima, o sistema cobrará o valor da tarifa minima. A parada adicional não será cobrada "a mais" se o valor da solicitação ficar abaixo da tarifa mínima.

12- **Taxa Fixa**: Valor definido aqui também será adicionado ao valor total no cálculo do valor da viagem. Útil para adicionar valores como impostos, etc.

13- **Taxa Percentual**: Semelhante à Taxa Fixa, porém é um percentual a ser aplicado em cima do valor total da viagem (gerando um novo valor total).

14- **Fator Valor Fixo Faixa de Preço Cidade**: Funciona como a Tarifa 2 sobre o valor fixo da Faixa de preço cidade. Fator multiplicador a ser aplicado sobre o "Valor Fixo Faixa de Preço Cidade" em horário noturno. Por ex, um fator de 1,13 aumentará esse valor fixo em 13%.

15- **Fator Valor Adicional Faixa de Preço Cidade**: Funciona como a Tarifa 2 sobre o valor adicional da Faixa de preço cidade. Fator multiplicador a ser aplicado sobre o "Valor Adicional Faixa de Preço Cidade" em horário noturno. Por ex, um fator de 1,15 aumentará esse valor adicional em 15%.



## **Retirada/Retorno**

<img src="./.attachments/image-7f531512-ac42-4247-adb2-f5ee9c217774.png">

1- **Distância Retirada Passageiro**: Define a partir de quantos km será cobrada uma taxa de retirada para o passageiro (que será adicionada ao valor estimado da corrida).

2- **Valor por km Retirada Passageiro**: Custo por km a ser calculado caso a corrida se enquadre nas condições para cobrança pela retirada do passageiro. Obs.: é calculado o valor em cima de toda a distância percorrida para retirada do passageiro. Ex. Supondo que o parâmetro Distancia Retirada Passageiro seja 5 km, e uma corrida tenha uma distância de retirada de 6 km, será calculado o adicional em cima dos 6 km, não do 1 que excedeu.

3- **Porcentagem Retorno Prestador**: Percentual a ser adicionado no valor da corrida, caso se enquadre na regra definida para Distância de Retorno do Prestador.

4- **Distância Retorno Prestador**: Define a partir de quantos km totais de corrida será cobrada uma taxa de retorno do prestador (que será adicionada ao valor estimado da corrida).

5- **Cobrar Retirada do Passageiro**: Indica se será cobrada a retirada do passageiro (de acordo com as regras e valores informados nos parâmetros relativos a essa cobrança).

6- **Cobrar Retorno Prestador**: Indica se será cobrado o retorno do prestador (de acordo com as regras e valores informados nos parâmetros relativos a essa cobrança).

- **Atenção:** A cobrança da retirada é realizada somente se a distância do prestador, que estiver mais próximo no momento em que o cliente faz a solicitação, ultrapasse a distância definida para a retirada.
- ***Exemplificando:*** se o primeiro prestador a ser acionado, estiver a uma distância menor que a distância configurada para a cobrança de retirada, a estimativa que é passada para o cliente não levará em consideração o valor de retirada.
Caso o prestador mais próximo não atender a solicitação e ela for enviada para outro prestador, e esse prestador esteja a uma distância maior que a configurada para a cobrança de retirada, o sistema não irá alterar o valor para o cliente, pois o valor já foi apresentado para o cliente e portanto não pode ter o preço de sua solicitação alterado por conta disso.

- Dentro do **Detalhe da solicitação**, é possivel visualizar a distância para retirada que foi considerada e também o prestador utilizado para esse cálculo, através do botão do **"Cód. Simulação"**. Fica acima do "Analisar rota no mapa". Veja imagem abaixo:

<img src="./.attachments/image-339a3c99-b109-4401-8379-ca8df4e28743.png" width="300">

- Exemplo da Tela "Detalhe da Simulação", com as informações "Distância para Retirada do Passageiro" e o "Prestador" que foi utilizado para o cálculo no momento da simulação:

<img src="./.attachments/image-63f7af09-6fa2-404a-b599-3f87f0b22019.png">

## **Cancelamento**



<img src="./.attachments/image-be4a5d18-d482-493b-99a1-e18ed20e23b0.png">

20.	**Tipo de Taxa de Cancelamento (Cliente/Prestador)**: Escolher entre "Porcentagem" ou "Valor Fixo". Note que existe um campo para Cliente e um para Prestador. Porém, não são obrigatórios, escolha apenas no qual será cobrado multa de cancelamento de solicitação, seguindo os demais critérios dos outros campos (ver abaixo)
 
21.	**Percentual de Taxa de Cancelamento (Cliente/Prestador)**: Funciona de acordo com o que for definido no parâmetro Tipo de Taxa de Cancelamento: se no campo Valor da Taxa de Cancelamento estiver definido o valor 5, e no campo Tipo de Taxa de Cancelamento estiver como Porcentagem, o Valor da Taxa de Cancelamento será 5% do valor da corrida. Se Tipo de Taxa de Cancelamento for Valor Fixo, o Valor da Taxa de Cancelamento será de 5 reais, independente do valor da corrida. Note que existe um campo para Cliente e um para Prestador. Configure conforme sua necessidade.

22.	**Tempo para Aplicar Taxa de Cancelamento**: Tempo de tolerância em minutos que deve ser ultrapassado para que seja cobrada a taxa de cancelamento do cliente. Esse tempo é considerado apenas para o **cliente (passageiro)**, não se aplica para o prestador.

23.	**Distância para Aplicar taxa de Cancelamento**: Distância em km do endereço de origem da solicitação para aplicar a taxa de cancelamento. Considerado apenas para o **Prestador**. 
Se esse campo **não estiver preenchido**, **NÃO** será considerado a opção "Cliente não encontrado no endereço de origem", conforme explicado mais abaixo.
Caso o prestador cancele uma solicitação, e ele esteja **acima da distância informada** nesse campo (ou seja, longe da origem), a taxa será aplicada para o prestador. 
Caso o prestador cancele uma solicitação, e ele esteja **abaixo da distância informada** nesse campo (ou seja, próximo da origem), será apresentada uma opção "Cliente não encontrado no endereço de origem" (veja mais abaixo), e caso ele marque, a taxa será aplicada para o cliente. Se ele não marcar, NÃO será aplicado a multa para ambos.

- Os campos não são obrigatórios, é possivel informar apenas um dos campos se desejar.

- **Cliente não encontrado no endereço de origem**: Somente presente no app do Prestador. 
Caso o motorista cancele uma solicitação e esteja próximo do endereço de origem (ou seja, abaixo da distância informada no campo "Distância para aplicar taxa de cancelamento"), será apresentada uma opção "cliente não encontrado no endereço de origem" (veja imagem mais abaixo): 
 -- Se ele marcar essa opção, o sistema irá cobrar multa do cliente, desde que esteja configurado nos campos conforme explicado acima.
 -- Se ele não marcar essa opção, quando ele cancelar, não será cobrado multa do cliente, e o app do cliente vai continuar procurando outros motoristas (para solicitações via app). 
**Atenção:** se for uma solicitação criada pela web, o sistema não continuará procurando por outro motorista após o cancelamento. Essa função está disponível apenas para solicitações criadas pelos apps.

<img src="./.attachments/image-f39b8c1b-0c14-471a-9c6e-cea369fbbb78.png" width="350">

## **Recálculo do Valor da Corrida**

<img src="./.attachments/image-f2094d33-0f76-4996-ab7a-7c8b65d2e178.png">



25.	**Percentual Tolerância de Distância**: Estabelece quantos km a corrida deve ultrapassar a distância estimada inicialmente pelo sistema para que seja efetuado o recálculo do componente valor distância, no valor total da corrida. Ou seja, somente após ultrapassar o valor percentual informado, que será efetuado o recálculo. Se não for informado, o recálculo será efetuado normalmente.

26.	**Percentual Tolerância de Tempo**: Estabelece quantos minutos a corrida deve ultrapassar o tempo estimado inicialmente pelo sistema para que o seja efetuado o recálculo do componente valor tempo, no valor total da corrida. Ou seja, somente após ultrapassar o valor percentual informado, que será efetuado o recálculo. Se não for informado, o recálculo será efetuado normalmente.

27.	**Valor Pré Calculado**: Se esse indicador for marcado, será cobrado do cliente sempre o valor que for exibido inicialmente no aplicativo. O valor jamais será recalculado, independentemente de qualquer outra configuração de tolerância ou afins. *(veja exceção mais abaixo)*

- **Atenção:** O "Valor pré calculado", **não pode ser usado quando a opção "informar o destino depois" esteja marcada**. Pois o serviço com "valor pré calculado", utilizará o valor que foi estimado, conforme o destino informado na hora que é feita a solicitação. Se o passageiro marcar "Informar destino depois", não haverá destino informado, e com isso o valor da distância ficará "0" (zero).
  **Resumindo**, para o funcionamento correto do sistema, o admin precisa escolher:
=> Deixar como "NÃO pre-calculado" (Opção "Valor pré calculado" DESMARCADA), ou;
=> NÃO informar destino depois (Opção "Informar destino depois" DESMARCADO).

- A opção **"Permite Informar destino depois"** fica em "Configurações > Sistema". Veja o tópico [Configurações Sistema](/Configurações/Configurações-Sistema).
- ***Exceção***: Caso o cliente queira **alterar o destino, ou acrescentar paradas** durante uma corrida, o sistema não cobrará mais o valor que foi estimado (se a opção estiver marcada), e a corrida será recalculada. O passageiro será informado no app (conforme imagem abaixo), que o preço da corrida pode ser alterado, e o prestador também receberá a mensagem dizendo que o trajeto foi alterado. 

<img src="./.attachments/image-ca3260a2-c2c2-48f9-81bd-e8859c75bcef.png" width="350">
 
- **Importante:** Se a opção "Valor pré calculado" estiver marcada, **os campos "Distância Estimada" e "Distância Total"**, dentro do detalhe da solicitação, **apresentarão sempre a mesma informação** (baseado no que foi estimado inicialmente). O mesmo acontece para os campos do **Tempo (Estimado e Total)**. Pois conforme informado mais acima, o valor que será cobrado na solicitação será sempre o estimado. Veja imagem abaixo de exemplo:

<img src="./.attachments/image-1cbb63d4-7288-4017-abf3-c62812f1a7a4.png">

28.	**Recalcular para Valor Menor que o Estimado**: Se esse indicador for marcado, o sistema irá ignorar o Valor mínimo da corrida que foi estimado inicialmente na tela do app do passageiro.
* Exemplo: 
**Se o indicador estiver "Desmarcado"** - Caso seja estimado 10 Km e o passageiro percorrer apenas 1 Km, o sistema irá cobrar os 10 Km.
**Se o indicador for "Marcado"** -  Caso seja estimado 10 Km e o passageiro percorrer apenas 1 Km, o sistema irá ignorar o valor estimado, e recalculará com a Kilometragem que foi efetivamente percorrida (nesse caso apenas 1 Km).

## **Outros Dados**
***Atenção - Alguns Campos atualmente obsoletos.***

<img src="./.attachments/image-4d4a76b5-3672-45c6-ae0f-bf555ca70384.png">

1- **Custo km**: Campo meramente informativo. ***Atualmente esse campo não é utilizado no sistema.***

2- **Mensagem**: Mensagem que aparece no aplicativo, quando marcado o indicador PopUp. ***Atualmente esse campo não é utilizado no sistema.***

3- **Valor Limite para Ignorar Zero Auth**: Não obrigatório. Se informado, trata-se do valor máximo que o zero auth será realizado. Exemplo: Se informado 15 reais, transações acima desse valor não serão feitas com "ZeroAuth", ou seja, será com transação direta, que verifica o saldo na autorização.
**Atenção: Sugerimos deixar a função ZeroAuth sempre desligada. Para que a verificação do saldo seja realizada na autorização**


===============
## **Faixas de Preço**

<img src="./.attachments/image-47473524-0b29-4594-8a53-05b9bc83c68e.png">

31. **Faixas de Preço**: A faixa de preços por km serve para configurar valores para as corridas, só que ao invés de KM e minuto, permite colocar valores fixos para faixas de KM:

* Exemplo:
de 0,01 a 2 KM = R$ 5,00
de 2,01 a 4 KM = R$ 10,00
de 4,01 a 6 KM = R$ 15,00

**Obs:** a "tarifa mínima" ainda é considerada e o "preço base" também, então por exemplo, se a faixa estiver R$ 5,00 e o "preço base" R$ 2,50, o valor da corrida será R$ 7,50;  

**Deixando zerada, conta o que já está configurado?**
R: Sim, se tiver faixa de preços configurada e a corrida cair numa faixa da tabela, o sistema cobrará pelo valor definido na faixa. 
Se não tiver, ou se não cair em uma faixa, o cálculo será por km e minuto;

<img src="./.attachments/image-8635fbd5-60ef-4592-8aa6-d3bc9a07f8e4.png">

32.	**Tipos de Pagamento**: Aqui devem ser selecionados quais tipos de pagamento são válidos para esse tipo de serviço, nesta filial/região.

33.	**Gravar**: Este botão deve ser pressionado para confirmar qualquer alteração feita no cadastro.

## **Faixa Preço Cidade**

<img src="./.attachments/image-1f5a2ced-28f1-43e5-b3dd-091d03a59b3e.png">

34. **ID**: O código identificador, ele é gerado automaticamente pelo sistema.

35. **De Estado**: Selecione o Estado de origem. Obrigatório para filtrar as cidades desse estado. 

36. **Até Estado**: Selecione o Estado de Destino. Obrigatório para filtrar as cidades desse estado. 

37. **De Cidade**: Selecione a Cidade de origem. O sistema somente apresentará as cidades que a Região definida no Serviço por Região atende, ou seja, somente as cidades da regiões que a sua plataforma está operando (conforme definido na tela Regiões).

38. **Até Cidade**: Selecione a Cidade de Destino. O sistema somente apresentará as cidades que existem no Estado selecionado acima.

39. **Valor Fixo**: Nesse campo é possivel definir um valor fixo para o trajeto entre as cidades escolhidas. Os valores definidos nos Serviços por Região, serão desconsiderados nesse caso.

40. **Valor Adicional (Pedágio)**: Nesse campo é possivel definir um valor adicional para o trajeto entre as cidades escolhidas. Os valores definidos nesse campo serão adicionados ao valor final da corrida, conforme estipulado nos Serviços por Região. Esse é o campo ideal para definir valores como o Pedágio entre cidades.

41.	**Gravar**: Este botão deve ser pressionado para confirmar qualquer alteração feita no cadastro.


## **Parametros para Cálculo de Espera**
*(FUNÇÃO ATUALMENTE EM DESENVOLVIMENTO, NÃO DISPONIVEL PARA USO NO SISTEMA)

<img src="./.attachments/image-bffd9485-7522-4fa2-b751-c78649ef335c.png">

**(FUNÇÃO ATUALMENTE EM DESENVOLVIMENTO, NÃO DISPONIVEL PARA USO NO SISTEMA)**

42. **Tolerância Espera**: Defina nesse campo o Tempo em minutos de Tolerância da Espera. 
-Exemplo: "5", nesse caso após 5 minutos de espera, será aplicada a multa para o passageiro.

43. **Multa Espera**: Coloque nesse campo o valor em reais, que será cobrado na multa caso o tempo de tolerância espera seja ultrapassado. 
-Exemplo: "10,00", nesse caso o sistema cobrará o valor adicional na solicitação de 10 reais, caso seja ultrapassado o tempo de espera definido no campo **"Tolerância Espera"**. A multa é cobrada do passageiro apenas uma vez.

44. **Preço Espera**: Esse campo se trata do Valor (em reais) que será cobrado por minuto adicional, após o Tempo de Tolerancia Espera ser ultrapassado.
-Exemplo: valor "1,00", nesse caso será cobrado R$ 1,00 (a mais) a cada minuto de espera.
-Explicando: Supomos que a Tolerância foi definida com 2 minutos, e a espera dure 3 minutos. Nesse cenário seria cobrado R$ 1,00 adicional a cada minuto de espera, ou seja, R$ 3,00.

45. **Tarifa 2 Sobre Preço Espera**: Trata-se do Fator multiplicador a ser aplicado sobre o "Preço Espera" e sobre a "Multa" também em **"horário noturno"**. Por ex, um fator de 1,04 aumentará o preço de espera por minuto em 4% e também a multa em 4%.

.


