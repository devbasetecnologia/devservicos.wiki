- [**Configurações do Sistema**](#configurações-do-sistema)
  * [**Conta de E-mail SMTP:**](#conta-de-e-mail-smtp)
  * [**Campos diversos**](#campos-diversos)
  * [**Configurações Agendamento**](#configurações-agendamento)
  * [**Carros apresentados no Mapa do cliente**](#carros-apresentados-no-mapa-do-cliente)
  * [**Checks diversos**](#checks-diversos)
    + [**Fluxo de consulta na abertura dos aplicativos (Splash)**](#fluxo-de-consulta-na-abertura-dos-aplicativos-splash)

Se preferir, [clique aqui para ver o video sobre o assunto.](https://youtu.be/UGdwUs8b5W8)

# **Configurações do Sistema**

O sistema possui uma tela para configurar inúmeras funcionalidades e parâmetros que tem impacto a nível de sistema (**Menu > Configurações > Sistema**). São configurações diversas, para diferentes situações, finalidades e funcionalidades.

## **Conta de E-mail SMTP:**
O sistema envia alguns e-mails automaticamente, como recibo, e-mail de redefinição de senha e etc.
A conta utilizada para este envio deve ser configurada nos campos abaixo:
<img src="./.attachments/image-3859c9d2-4186-4f2e-b11f-a690165a00aa.png">

Na parte inferior da tela é possível efetuar um teste se as informações informadas acima estão corretas e o e-mail está funcionando no sistema:
<img src="./.attachments/image-04924158-5740-4501-b689-5fbfe85423bd.png">


Obs: Para um envio de e-mails massivo indicamos a contratação da plataforma transacional de envio de E-mail SMTP da [SendinBlue](https://pt.sendinblue.com/). O envio de e-mail massivo feito diretamente por um servidor comum de e-mails pode causar bloqueio do e-mail e até mesmo do domínio, por isso a indicação do SendinBlue pode ser em alguns casos a única maneira de evitar tal transtorno.

## **Campos diversos**
<!--<img src="./.attachments/image-70bdf223-1846-4466-9e32-5b8df09b9713.png">-->

![image](https://github.com/devbasetecnologia/devservicos/assets/73498763/48c35f09-e3e2-4eba-b244-6c10329025d9)


1- **Contato:** Email para contato com a plataforma, exibido em templates de e-mail;

2- **Sessão minutos administrador:** Tempo em que o painel web administrativo mantém o administrador logado sem derrubar a sessão;

3- **Sessão minutos cliente:** (legado - Sem utilidade); 

4- **Sessão minutos prestador:**(legado - Sem utilidade);  

5- **Tentativas solicitação:** Quantidade de vezes em que o Serviço de envio de chamadas tenta enviar a solicitação para um prestador (quantos prestadores o sistema deve chamar até atingir o status **Excedeu Tentativas**);

6- **Timeout aceite solicitação:** Tempo (em segundos) em que a solicitação aguarda uma resposta (se aceita ou rejeita) do prestador. Depois deste período, a solicitação é enviada para outro. **OBS: NUNCA DEIXE ESTE CAMPO COM VALOR ABAIXO DE 15 SEGUNDOS**;

7- **Intervalo Refresh Mapa:** Tempo (em segundos) em que o mapa refaz a consulta para reposicionar os veículos no mapa (**Menu > Ver Mapa**). **OBS: NUNCA DEIXE ESTE CAMPO COM VALOR ABAIXO DE 15 SEGUNDOS**, isso pode ocasionar excesso na utilização de memória do servidor e com isso uma possivel lentidão no sistema, ou mesmo travamento na tela; 

8- **Email SAC:** Email para contato com a plataforma, utilizado pelo sistema para informar qual conta deve receber os e-mail de ocorrências e atendimento (Fale Conosco);

9- **Email Financeiro:** (legado - sem utilidade);

10- **Tempo Serviço GPS:** Tempo (em segundos) em que o aplicativo do prestador envia o posicionamento para o servidor. **OBS: NUNCA DEIXE ESTE CAMPO COM VALOR ABAIXO DE 5 SEGUNDOS**

11- **Tempo Serviço WebJob:** Tempo (em segundos) em que o servidor verifica as solicitações existentes e as envia para os prestadores. **OBS: NUNCA DEIXE ESTE CAMPO COM VALOR ABAIXO DE 12 SEGUNDOS**; 

12- **Cliente Padrão:** Usuário padrão do sistema, utilizado pela tela de Novo Pedido para efetuar chamadas a partir do painel web pelo administrador. Ver documentação completa em [Inclusões de Solicitação - Painel Adm](/Inclusão-de-Solicitações-%2D-Painel-Adm);

13- **Administrador Padrão (Chat Web):** É definido qual o Administrador que estará aparecendo o nome nas mensagens para os Clientes e Prestadores nas solicitações.

14- **Link app android:** Link do aplicativo Android (cliente) para preencher o e-mail de comunicado de mudança de aplicativo;

15- **Link app iOS:** Link do aplicativo iOS (cliente) para preencher o e-mail de comunicado de mudança de aplicativo;

16- **Telefone de contato:** Número do telefone para contato com o serviço de atendimento ao cliente da plataforma, que será disponibilizado na opção Fale Conosco;

17- **Nome do app:** Nome do aplicativo utilizado para preencher os e-mails enviados pelo Sistema;

18- **Imagem Template E-mail:** Imagem exibida nos templates de e-mail que são enviados para os clientes e prestadores: recibo, redefinição de senha e etc;

- **Atenção:** Não existe tamanho exato definido. Porém, recomendamos que a imagem não seja muito grande (tanto em Dimensão, como em tamanho), e assim evitar que ela não seja "carregada" no e-mail enviado ao cliente. 
- O ideal é que as **dimensões tenha aproximadamente 300x300 ou 400x400** (se for imagem quadrada). Se for uma imagem retangular, tente **evitar que ela passe essas dimensões** na altura, ou na largura.
- **Além das dimensões, é muito importante evitar usar imagens "pesadas"**, ou seja, com muitos KB (KBytes) ou MB (MegaBytes), pois isso também pode causar demora ao carregar para o cliente. **Utilize imagens com poucos "KBs"** (KBytes). Veja imagens de exemplo abaixo: *(quadrada e retangular)*

<img src="./.attachments/image-61223a88-8bfe-4679-949f-3d946dd43e9e.png" width="250">  ...  <img src="./.attachments/image-7bdae762-8bb4-49a1-8cea-0a72ffb851a8.png" width="270">


![image](https://github.com/devbasetecnologia/devservicos/assets/73498763/41e82a56-abd6-49c1-9828-a662f1c93dfa)



 **Qtde dias avaliação obrigatória:** Quantidade de dias em que o aplicativo obriga o cliente a avaliar uma solicitação. (Ex: Se o campo estiver com 5, durante os 5 dias seguintes da solicitação o aplicativo irá solicitar a avaliação da última solicitação assim que o aplicativo for aberto, não sendo possível efetuar nova solicitação caso o cliente não avalie. No sexto dia a avaliação deixa de ser obrigatória). Esse campo deve estar preenchido pelo menos com "1" (dia), não deixe o valor "0" (zero). 
**Caso não queria obrigar a avaliação, desmarque a opção "Avaliação Obrigatória"** nos "Checks diversos" conforme explicado mais abaixo;


## **Carros apresentados no Mapa do cliente**

É possivel definir a quantidade de carros que será apresentado no mapa do cliente, quando ele for realizar uma solicitação.

<img src="./.attachments/image-7fc4627e-1c43-46fd-a65e-2e77c08afe1a.png">

- Quantidade de prestadores próximos: O número informado nesse campo, representa a quantidade máxima de imagens de veículos que aparecerão próximos da origem da solicitação, caso haja essa quantidade de prestadores online. 
Se o número de prestadores online nessa região e raio informado for menor do que o valor que consta nesse campo, o sistema mostrará o valor real de prestadores online.
(Recomendamos não definir um valor muito alto nesse campo, para não gerar lentidão nos aparelhos dos clientes ao consultar. Lembre-se, quanto mais informações geradas na tela do celular, maior o consumo de memória).
**Sugerimos utilizar até 20 prestadores nesse campo.**

![image](https://user-images.githubusercontent.com/73498763/139141883-532bbf0e-2147-43f7-877e-df66b97138d7.png)  


- Raio de prestadores Próximos: O número informado nesse campo, representa o raio de distancia em KMs, baseado na origem da solicitação, que as imagens dos veículos serão apresentados no mapa do aplicativo do cliente.
(Novamente recomendamos não definir um valor muito alto nesse campo, para não gerar lentidão nos aparelhos dos clientes ao consultar).
**Sugerimos não ultrapassar de 100 kms.**

- **Minutos de tolerância para iniciar corrida após o horário agendado**
Tempo (em minutos) após o horário agendado, que o prestador poderá iniciar a corrida diretamente pela tela de agendamento. Este tempo configurado impacta nas 3 opções anteriores. Nas opções 1 e 2 caso o prestador seja o responsável pela solicitação tendo sido escolhido pelo criador da solicitação ou tendo assumido posteriormente, e na opção 3 independentemente de ser o responsável;


## **Parâmetros para aplicar a Taxa de Cancelamento**

![image](https://user-images.githubusercontent.com/73498763/117462679-474fe080-af25-11eb-8442-946a9c43e641.png)  

- **Cancelamento Distância que o Prestador Deve Andar Até Passageiro:** Informe nesse campo a distância em KMs, que o prestador deve se locomover em relação ao passageiro, para que a Taxa de cancelamento, por parte do passageiro, seja aplicada. O prestador precisa se locomover (percorrer) no mínimo a distância informada nesse campo, EM DIREÇÃO AO PASSAGEIRO, para que a taxa de cancelamento seja aplicada no passageiro, caso o passageiro cancele a solicitação.  
Caso o passageiro cancele, e o prestador não percorreu a distância informada (em sua direção), a taxa não será aplicada.  
Essa configuração visa minimizar os casos de taxa que são aplicadas, quando o motorista "não foi até o passageiro", ou mesmo esteja demorando para ir até ele.  
- Lembrando que o prestador precisar percorrer essa distância, em sentido ao ponto de origem (baseado no momento em que ele aceito), se ele não andar, ou andar "em sentido oposto" por exemplo, a taxa não será aplicada também.  
**Atenção:** Além disso, também deve ser considerado o TEMPO para aplicar a taxa no cliente, que é configurado dentro de cada serviço por região. Ou seja, o sistema considera o a DISTANCIA desse campo e o TEMPO do serviço por região, para aplicar (ou não) a taxa de cancelamento.


![image](https://user-images.githubusercontent.com/73498763/117462978-8ed66c80-af25-11eb-9a87-11d5b8381fec.png)  

- **Distância Máxima Prestador Até Passageiro Exibe Cliente Não Encontrado:** Informe nesse campo a distância máxima em KMs, que o prestador precisa estar em relação a origem da solicitação (local de embarque do passageiro), para que seja exibido a opção "cliente não encontrado" ao prestador, quando ele cancelar a solicitação, evitando assim que ele (prestador) receba a taxa por cancelamento.








## **Configurações Agendamento**

<img src="./.attachments/image-1b4735dd-c181-4cfb-9104-9ef371352841.png">

Configuração Assumir Agendamento:
 - **1** - Não Permite o Prestador assumir um agendamento: neste caso o agendamento é feito pelo painel admin, que pode ou não escolher um prestador responsável para atender a solicitação em questão. Caso o responsável por criar o pedido não escolha um prestador responsável, o sistema escolherá automaticamente o prestador apto para atender a solicitação e o enviará a solicitação como uma corrida normal;
 - **2** - Permite a um prestador assumir agendamento: neste caso o agendamento é feito pelo painel admin, que pode ou não escolher um prestador responsável para atender a solicitação em questão. Caso o responsável por criar o pedido não escolha um prestador responsável, a solicitação será listada para todos os prestadores em condições de atender a solicitação, e um deles poderá assumir a responsabilidade por essa solicitação agendada;
 - **3** - Prestador pode iniciar diretamente a corrida agendada sem precisa antes assumir o agendamento: neste caso o agendamento é feito pelo painel admin, que pode ou não escolher um prestador responsável para atender a solicitação em questão. Caso o responsável por criar o pedido não escolha um prestador responsável, a solicitação será listada para todos os prestadores em condições de atender a solicitação, e um deles poderá iniciar a solicitação a partir da tela de agendamento, mesmo sem tê-la assumido;








## **Checks Diversos**


![image](https://user-images.githubusercontent.com/73498763/137549813-1325874e-d19d-4749-bcef-00c36fe77633.png)  


1- **Serviço Feminino:** Informa que o sistema possui serviço feminino para o aplicativo do prestador com gênero feminino ter a opção de atender somente serviços femininos ou não (ver documentação mais detalhada em [Serviço Feminino](/SERVIÇOS/Serviço-Feminino));
- **Atenção:** Deixar essa opção **desmarcada**, NÃO afeta os serviços femininos (Ex.: Pink, Mulheres, etc). Somente não será apresentado na tela das prestadoras, a opção de atender "Apenas mulheres", conforme imagem abaixo.

<img src="./.attachments/image-2ebf8207-7e39-4f61-a7f5-2c52c132702e.png" width="250">

2- **Exibe celular do cliente:** Durante uma chamada, através do detalhe da solicitação em andamento, permite ao prestador ter acesso ao número de telefone do cliente (veja abaixo);

<img src="./.attachments/image-d57f62a3-a56a-49b1-a214-691b666ffe9c.png" width="250">.... <img src="./.attachments/image-52bd4141-a373-4c29-bba6-183609be3dc8.png" width="250">


3- **Documento prestador obrigatório:** Exige o envio dos documentos do prestador durante o cadastro pelo aplicativo;

4- **Utiliza Validação por SMS:** Validação de número de celular através do envio de um código de validação por SMS.
Obs: Antes de ativar essa validação, verifique se o cadastro no serviço Marktel está correto e se existe pacote de créditos SMS, ativar a validação sem a satisfação destes pré-requisitos irá causar problemas no funcionamento do aplicativo!

5- **Valida CPF na Receita:** Valida o CPF do cliente e do prestador na receita federal.

6- **Janela Tarifa Dinâmica:** Exibe Janela Tarifa Dinâmica.

7- **Utiliza Suspensão:** Habilita o campo para configurações de Suspensões.

8- **Utiliza Profissional:** Habilita o campo para configurações dos Profissionais.

9- **Valor Prestador Visível:** Exibe o valor que o prestador terá direito ou irá ganhar na solicitação na tela de chamada (veja abaixo);

<img src="./.attachments/image-289b6366-9062-45d9-96a1-5cdb6d1a2016.png" width="250">

10- **Foto do cliente Obrigatória:** No aplicativo do cliente, durante o cadastro é obrigatório informar uma imagem para o perfil para completar o cadastro;

11- **Exibir tipo serviço horizontal:** Exibe as categorias horizontalmente, criando uma scroll bar caso ultrapasse os limites da tela. Caso não esteja marcado, todas as categorias são exibidas de forma empilhadas na tela, com no máximo 3 serviços por linha;


- **Exibir Tipo Serviço Horizontal: Marcado**

<img src="./.attachments/image-6bd49ce5-3ce0-472a-8acc-0a11109c85de.png" width="250"> 

- **Exibir Tipo Serviço Horizontal: Desmarcado**

<img src="./.attachments/image-e674a0dc-1449-40ae-bec4-47a7da2b54ce.png" width="250">

12- **Utiliza Login por Facebook no app**  Define se o botão de login por Facebook, estará disponível nos apps do cliente e do prestador. (Obs: Antes de ativar essa funcionalidade, verifique se os dados necessários já foram fornecidos e devidamente configurados na plataforma; ativar sem a satisfação destes pré-requisitos irá causar problemas no funcionamento do aplicativo!)

13- **Lista serviço comum para cliente conveniado:** Um cliente conveniado a uma empresa por padrão não tem acesso a visualizar e fazer pedidos para outros serviços (categoria). Quando esta opção está marcada, o cliente vinculado a uma empresa conveniada terá acesso aos serviços comuns, como **X**, **Select** e **Black**;  

14- **Tarifa Dinâmica na tela de Aceitar:**  Habilita a opção que mostra a tarifa dinâmica na tela de aceitar do prestador.

15- **Utiliza Black List:**  Habilita a opção para Black List (onde cliente|prestador podem pedir para não atender ou não ser atendido por um certo prestador|cliente).

16- **Exibe Prestadores em Lista ou Card:**  

17- **Valor Visível:** Valor total da solicitação visível para o prestador na tela de chamada (veja abaixo);

<img src="./.attachments/image-f69fe379-79f0-4972-9eff-5d8050faaeae.png" width="250">

18- **Conta bancária obrigatória:** Exige o preenchimento da conta bancária do prestador durante o cadastro pelo aplicativo;

<img src="./.attachments/image-f69fe379-79f0-4972-9eff-5d8050faaeae.png" width="250">

19- **Exibe Chat**: Exibe botão de chat para prestador e cliente durante a solicitação;

20- **Utiliza Login pelo Google no app:** Define se o botão de login pelo Google, estará disponível nos apps do cliente e do prestador. (Obs: Antes de ativar essa funcionalidade, verifique se os dados necessários já foram fornecidos e devidamente configurados na plataforma; ativar sem a satisfação destes pré-requisitos irá causar problemas no funcionamento do aplicativo!)

- Tela com as opções de login Facebook e Google:

<img src="./.attachments/image-0c7bc219-a57a-4413-b8d0-00be7f55b677.png" width="250">

21- **Exibe Chat Admin no App:**  

22- **Faz Zero Auth:** Zero Auth é um tipo de autenticação somente para utilização com a Cielo ... mas não recomendamos utilizar mais, devido a grande quantidade de problemas que estava "trazendo" para os donos de plataforma ... como por exemplo "fraudes" em cartões (já que a Cielo faz uma autenticação com valo ZERO no cartão) (Atenção) Deixe a opção desligada.

23- **Utiliza Validação por Email:** Ao ativar essa opção, o sistema exigirá a validação do e-mail para novos cadastros de clientes via aplicativo. Será enviado para o cliente um e-mail com link de verificação, para que o cadastro seja possível.

24- **Permite Prestador alterar tipo de Pagamento:**  Ativando esta opção damos possibilidade do prestador escolher as formas de pagamento que o mesmo deseja "receber" ou "não receber" dos Clientes.

25- **Avaliação Obrigatória:** Exige avaliação obrigatória após o término de uma solicitação. Esta opção está interligada e também utiliza a configuração "13" (***Qtde dias avaliação obrigatória***) dos [campos diversos](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/54/Configura%C3%A7%C3%B5es-Sistema?anchor=**campos-diversos**), veja mais acima;

26- **Endereço prestador obrigatório:** Exige o preenchimento do endereço do prestador durante o cadastro pelo aplicativo;

27- **Exibe tipo de Pagamento:**  Exibe qual a forma de pagamento no momento do aceite do prestador.

28- **Utiliza Parcerias:**  Habilitando esta opção você da permissão do Menu Parcerias.

29- **Utiliza Tarifa Dinâmica:**  Habilitando esta opção você pode utilizar a Tarifa Dinâmica.

30- **Exibe Retirar Saldo (prestador):**    

31- **Utiliza Indicação:**  Habilitando esta opção você da possibilidade dos prestadores e clientes utilizarem a indicação do sistema, e assim pode oferecer benefícios ao prestadores e clientes.

32- **Utiliza Serviço de Venda:**  Habilitando esta opção você pode utilizar o Serviço de Venda.

















-----------------------------------------------------
