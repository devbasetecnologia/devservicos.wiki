- [**Introdução**](#introdução)
    + [Empresa/Centro de Custo](#empresacentro-de-custo)
    + [Cliente](#cliente)
    + [Endereço de Origem](#endereço-de-origem)
    + [Endereço de Destino](#endereço-de-destino)
    + [Agendamento](#agendamento)

<h1><center><b>Inclusão de Solicitações - Painel Adm</b></center></h1>

**# **Introdução****

É possível fazer solicitações de serviços de viagem através da funcionalidade **Novo Pedido** existente no painel do administrador.

Apenas usuários com os seguintes perfis tem acesso a essa funcionalidade: <b>Master e Empresa</b>

Para incluir uma solicitação, o caminho é:

<B>Solicitações > Novo Pedido </b>


![image](https://user-images.githubusercontent.com/73498763/121572930-0ef76280-c9fb-11eb-8d13-be962f62ebe5.png)


#Como incluir um pedido 

A inclusão de pedidos pelo painel do administrador é um processo simples e intuitivo. A seguir, serão detalhados os passos necessários:

##Etapa 1 - Empresa, cliente, centro de custo e endereços

Ao acessar a função, a primeira tela apresentada ao usuário é seguinte:

![image](https://user-images.githubusercontent.com/73498763/121941835-23529c80-cd26-11eb-8688-21618b6a5eca.png)  


Nessa etapa, devem ser definidas as seguintes informações:

- Empresa
- Cliente
- Centro de Custo
- Endereço de Origem
- Endereço de Destino
- Agendamento

### Empresa/Centro de Custo
Essa campo só estará disponível no perfil de acesso **Master**.

 É de informação opcional; se informado:

- a lista de clientes será populada com os clientes que tem vínculo com essa empresa. 

- Será possível associar um ou mais centro(s) de custo cadastrados para a empresa, à solicitação.
-  Se algum centro de custo for associado, serão validados seus limites mensais de *quantidade de solicitações/ limite de valor*.
- E quando a solicitação for incluída, ficará associada a esta empresa (na consulta do detalhe da solicitação, relatórios, etc)

### Cliente
Deve ser informado o cliente para o qual será direcionado a solicitação. Sempre será sugerido o cliente padrão, mas caso seja escolhida alguma empresa, é possível também escolher algum cliente que tenha vínculo com aquela empresa. Neste caso, serão validados os limites mensais de *quantidade de solicitações/ limite de valor* deste ciente.

### Endereço de Origem
Por padrão, virá informado o endereço de origem que estiver cadastrado para o cliente selecionado. Porém, é possível informar outro endereço:
 

<IMG  src="https://i.imgur.com/g6Iduts.gif" style="width: 768px;height: 289px"/>   ******

![Uo7m2wo](https://user-images.githubusercontent.com/73498763/121944325-ee941480-cd28-11eb-9559-503b3ddccf04.gif)


Obs.: o endereço informado precisa ser validado pelo sistema, portanto, o botão **Confirmar** só fica disponível após o usuário escolher um endereço válido na lista retornada pelo serviço de mapas (conforme demonstrado na animação anterior)

### Endereço de Destino

Para Informar o(s) endereços(s) de destino , o procedimento é semelhante ao do endereço de origem, com a diferença de poderem ser informados vários endereços de destino, se assim desejado.

<IMG  src="https://i.imgur.com/WxTgRZF.gif" style="width: 641px;height: 485px"/>

### Agendamento

Caso a intenção seja a criação de um agendamento, o usuário deve clicar no botão **Agendamento** e definir a data/hora desejados. Para maiores detalhes, consultar a [documentação específica](https://github.com/devbasetecnologia/devservicos/wiki/Agendamentos).

<h3>Avançar</h3>
Quando estiver satisfeito com os dados informado, o usuário deve clicar no botão <b>Avançar</b> para confirmar esses dados e seguir para a próxima etapa.

##Etapa 2 - Escolha do serviço

Será apresentada uma relação dos serviços disponíveis para atender a solicitação. Essa lista leva em consideração os mesmo critérios que existem para as solicitações via app, como prestadores disponíveis, raio de atendimento, etc.



<img src="./.attachments/image-bffba5dc-ab32-4227-90f0-e9e8be341b8c.png">

##Etapa 3 - Definição do(s) prestadore(s)

Etapa disponível apenas para agendamentos. Para maiores detalhes, consultar a [documentação específica](/Agendamentos).

##Etapa 4 - Forma de pagamento
Deve ser escolhida a forma de pagamento, porém essa etapa não será necessária caso o serviço seja **Faturado**.

<img src="./.attachments/image-6f3ba1d1-2482-4477-9b43-43ad66c94286.png">

##Etapa 5 - Finalização e acompanhamento dos pedidos
Após a inclusão do pedido, será apresentada uma tela que exibe o número desta solicitação. Este número é um link, que pode ser clicado para navegar para o detalhe do pedido.

Nesta mesma tela existe também uma grid que apresenta os *Pedidos em andamento*, que vai sendo atualizada automaticamente mostrando os pedidos incluídos e seus respectivos status. 

É também possível fazer a inclusão de um novo pedido, bastanto para isso clicar no botão de mesmo nome.

<img src="./.attachments/image-f21891b0-0ceb-4082-9ced-bace72ba5365.png">