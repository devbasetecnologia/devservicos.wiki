- [**Introdução - Serviço de Entregas**](#introdução---serviço-de-entregas)
    + [**Criar um serviço com a opção de "Entrega" marcada:**](#criar-um-serviço-com-a-opção-de-entrega-marcada)
    + [**Configurar o preço do produto ou serviço na tela Serviços Por Região**](#configurar-o-preço-do-produto-ou-serviço-na-tela-serviços-por-região)
    + [**Vincular um (no mínimo) ou vários prestadores (pelo app) e aprovar para o serviço em questão.**](#vincular-um-no-mínimo-ou-vários-prestadores-pelo-app-e-aprovar-para-o-serviço-em-questão)

# **<center>Introdução - Serviço de Entregas</center>**

O sistema permite configurar serviços (categorias) específicos para Entregas. Com isso é possível tratar os serviços de entregas de forma parecida com os serviços de transporte de passageiros, mas com algumas diferenças que podem ser importantes para o atendimento deste tipo de serviço.

Para configurar essas opções no sistema é necessário seguir alguns passos:
### **Criar um serviço com a opção de "Entrega" marcada:**

**Menu > Configurações > Serviços**

Para auxiliar, abaixo criamos um exemplo de serviço de Entrega.

<img src="./.attachments/image-9a8d7f7f-b004-454f-a998-9ce85482b2d3.png">

1- **ID**: Número identificador, gerado automaticamente pelo sistema.

2- **Data/Hora Cadastro**: Data e hora do cadastro, gerado automaticamente pelo sistema.

3- **Descrição**: Informe a descrição do novo tipo de Serviço que deseja cadastrar. Nesse exemplo utilizamos como descrição: **"Entrega Agora"**.

4- **Tipo de Veículo**: Selecione nesse campo o tipo de veículo que será utilizado nesse serviço. O Tipo de veículo pode ser cadastrado em ["Veículos>Tipo"](/Cadastros/Veículos/Tipos-de-veículos). Nesse exemplo vamos utilizar o tipo **"Carro"**, para esse tipo de entrega.

5- **Status**: Informe o status que esse Serviço está na plataforma, Ativo ou Inativo. Vamos deixar como **"Ativo¨**, pois queremos utilizar imediatamente.

6- **Sequência**: Defina a sequência que ele será apresentado na tela do app do solicitante. Vamos deixar o valor 0 (zero), pois queremos que ele seja apresentado antes dos demais serviços (nesse caso ele será o primeiro da esquerda para direita).

6- **Ícone**: Trata-se da imagem correspondente ao tipo de Serviço. Recomendamos sempre utilizar imagens pequenas, quadradas e "leves" para que não demore a ser apresentada na tela do cliente.

8- **Mensagem**: Informe a mensagem (ex.: uma explicação) referente ao serviço que deseja cadastrar. Nesse exemplo utilizamos a frase: **"Serviço de entrega imediata"**.

9- **Entrega**: Marcamos essa opção nesse exemplo, pois trata-se exatamente do que precisamos para esse tipo de serviço, a "Coleta e Entrega".
- Atenção: Serviços do tipo "entrega" somente podem utilizar o tipo de repasse "porcentagem". Isso fica informado no serviço por região. [Veja mais informações em "Serviços Por Região"](/SERVIÇOS/Serviços-Por-Região).

10- **Mesmo Prestador**: Marcamos essa opção nesse exemplo, pois queremos que o sistema defina que a entrega, seja realizada pelo mesmo prestador que fez a coleta do item. 

11- **Encontra Prest. Coleta Automat.**: Marcamos essa opção nesse exemplo, para que neste serviço, o sistema encontre automaticamente um prestador para realizar a coleta.

12- **Gravar**: Após informar todos os campos (ou alterar os desejados), clicamos no botão "Gravar" para salvar o Serviço de Entrega.

### **Configurar o preço do produto ou serviço na tela Serviços Por Região**

Após criar o Serviço de Entrega, é necessário acessar o menu "Serviços por Região", e configurar os detalhes e valores desse tipo de serviço, para cada região atendida (e criadas) em sua plataforma.
Abaixo tem um exemplo de alguns detalhes que cadastramos nesse exemplo. Mas para ter as informações de cada item dessa tela, acesse a página [Serviços por Região clicando aqui](/SERVIÇOS/Serviços-Por-Região).

<img src="./.attachments/image-5061c11b-3691-4b58-82f8-5be514415dd1.png">

Após configurar o Serviço por Região, conforme suas necessidades, será necessário vincular os prestadores para esse serviço.

### **Vincular um (no mínimo) ou vários prestadores (pelo app) e aprovar para o serviço em questão.**

Para aprovar para o serviço o caminho é:

**"Menu > Prestadores > Listar > Filtrar pelo prestador > Botão Ações > Aprovar"**
Após isso, marcar o **Serviço de Entrega** que este prestador deverá atender e clicar em **"Gravar Serviços"**

<img src="./.attachments/image-99e8f971-2ef8-49e2-b5c4-6c378d6a2464.png">

Após isso, o serviço de entrega estará disponivel para solicitação através do app, ou via web (para clientes que possuem o link da sua plataforma), e os prestadores estarão aptos a receberem chamadas desse tipo de serviço. 

