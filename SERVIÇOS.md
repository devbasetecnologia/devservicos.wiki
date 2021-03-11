- [**Tela Serviços**](#tela-servi-os)
- [**Opçôes dos tipos de serviços**](#op--es-dos-tipos-de-servi-os)
- [**Serviços Cadastrados**](#servi-os-cadastrados)

## **Tela Serviços**

A tela **Serviços** existe para cadastrar todos os tipos de serviços que estarão disponíveis em sua plataforma.
Nesta tela é possivel além de cadastrar novos tipos de serviços, também alterar os tipos já existentes.
*É importante ressaltar que essa tela se trata dos tipos de serviços, posteriormente é necessário configurar esses serviços dentro de cada região. Caso já tenha executado as orientações abaixo, e queira saber mais sobre os [Serviços por Região, clique aqui.](/SERVIÇOS/Serviços-Por-Região)*

O caminho para acessar essa tela é: **Configurações > Serviços > Serviços**

<img src="./.attachments/image-ec0a2dfd-a5a2-4c79-a51f-4ed104687a7a.png" width="200">

<img src="./.attachments/image-f0f8dc99-e1e6-4265-9800-c2af17b1189b.png">

1- **ID**: Número identificador, gerado automaticamente pelo sistema.

2- **Data/Hora Cadastro**: Data e hora do cadastro, gerado automaticamente pelo sistema.

3- **Descrição**: Informe a descrição do novo tipo de Serviço que deseja cadastrar.

4- **Tipo de Veículo**: Selecione nesse campo o tipo de veículo que será utilizado nesse serviço. O Tipo de veículo pode ser cadastrado em ["Veículos>Tipo"](/Cadastros/Veículos/Tipos-de-veículos).

5- **Status**: Informe o status que esse Serviço está na plataforma, Ativo ou Inativo. Caso queira desabilitar temporariamente um tipo de serviço, basta acessar o tipo de serviço e marcar como "Inativo", não sendo necessário apagá-lo.

6- **Sequência**: Defina a sequência que ele será apresentado na tela do app do solicitante (em números). Trata-se da ordem que os ícones de serviço aparecem no momento que o passageiro vai selecionar, "da esquerda para a direita". Por exemplo, você pode definir a sequência do mais solicitado para os menos. 

6- **Ícone**: Trata-se da imagem correspondente ao tipo de Serviço. Recomendamos sempre utilizar imagens pequenas, quadradas e "leves" para que não demore a ser apresentada na tela do cliente.

8- **Mensagem**: Informe a mensagem referente ao serviço que deseja cadastrar. Pode ser uma explicação sobre o tipo de serviço (exemplo: "Carros completos" ou "Carros Básicos" ou "Serviço com menor custo", etc... ). Veja também "mensagem pop up" mais abaixo.

<img src="./.attachments/image-2aabadf4-16e8-48a0-86c7-e727b38aa443.png" width="200">
...

## **Opçôes dos tipos de serviços**


<img src="./.attachments/image-75d609de-c714-44c9-a9ff-8c7a3329d6a0.png">

9- **Viagem**: Marque essa opção se esse serviço será do tipo "Viagem". Trata-se do tipo tradicional, em que o cliente solicita uma corrida, de um ponto a outro, sendo possível fazer paradas adicionais caso necessário.

10- **Entrega**: Marque essa opção se esse serviço será do tipo "Entrega". Trata-se do tipo de retirada de produtos, a "Coleta e Entrega", de um lugar a outro (ou outros caso necessário). Para mais informações, consulte [Serviço de Entregas, clicando aqui](/SERVIÇOS/Serviço-de-Entregas).

11- **Venda de Produtos**: Marque essa opção se esse serviço será do tipo "Venda de Produtos". Trata-se do tipo de serviço utilizado para Vendas de itens, exemplo "Água e Gás". Para mais informações, consulte [Serviços de Vendas, clicando aqui](/SERVIÇOS/Serviços-de-venda-\(Ex:-Água-e-Gás\)).

12- **Devolução de Objetos**: Marque essa opção se esse serviço será do tipo "Devolução de itens". Trata-se dos "Itens perdidos", em que o cliente esquece ou perde algum item no veículo durante uma corrida. Com esse tipo de serviço, o cliente consegue solicitar a devolução do item, diretamente através do histórico de corridas dentro do app do passageiro, basta consultar a corrida, solicitar a devolução do item (preencher um pequeno formulário).

13- **Serviço Conveniado**: Marque essa opção se esse serviço será do tipo "Conveniado".
Serviços conveniados são uma categoria especial de serviços, que possibilitam o uso de funcionalidades normalmente não disponíveis para os tipos de serviços convencionais.
Um serviço conveniado pode ser vinculado a uma empresa cadastrada no sistema, ou pode ser associado diretamente aos clientes. Para mais informações, consulte [Serviços Conveniados, clicando aqui](/SERVIÇOS/Serviços-Conveniados).

14- **Feminino**: Marque essa opção se esse serviço será do tipo "Feminino". Para mais informações, consulte [Serviço Feminino, clicando aqui](/SERVIÇOS/Serviço-Feminino).

15- **Guincho**: Marque essa opção se esse serviço será do tipo "Guincho". 
O sistema permite configurar serviços (categorias) específicos para guincho. Com isso é possível tratar os serviços de guinchos de forma parecida com os serviços de transporte de passageiros, mas com algumas diferenças que podem ser importantes para o atendimento deste tipo de serviço. Para mais informações, consulte [Serviços Modo Guincho, clicando aqui](/SERVIÇOS/Serviços:-Modo-Guincho).

16- **Chamar Automaticamente**: Marque essa opção, para que neste serviço, o sistema encontre um prestador automaticamente para realizar o serviço de viagem ou entrega. Caso não esteja marcada essa opção, o sistema não definirá nenhum prestador para esse serviço, e com isso a solicitação ficará "aberta" para que o administrador da plataforma defina um prestador de forma "manual". 

17- **Mensagem PopUp**: Muda a forma como o serviço será exibido para o passageiro no aplicativo, na lista de serviços disponíveis. Trata-se do texto que foi colocado no campo "Mensagem"
Irá aparecer uma mensagem em cima dos ícones dos serviços disponíveis. 
Quando o usuário clicar em cima do nome do serviço (X, nesse exemplo), será aberta uma janela PopUp com a mensagem que tiver cadastrada no parâmetro Mensagem.

<img src="./.attachments/image-84a89d1d-c993-472a-9d08-66fb8033b1bd.png" width="250">

18- **Mesmo Prestador**: Marque essa opção, para que nesse tipo de serviço, o sistema defina que a entrega, seja realizada pelo mesmo prestador que fez a coleta do item.
- Atenção: essa opção é utilizada apenas para o serviço de entrega. O serviço de viagem não utiliza essa opção.

19- **Gravar**: Após informar todos os campos (ou alterar os desejados), clique no botão "Gravar" para salvar o Serviço.

## **Serviços Cadastrados**

<img src="./.attachments/image-5b484e92-c106-4826-91d3-2c38054371cc.png">

20- **Serviços**: Esse campo mostra todos os **Serviços** já cadastrados na plataforma. Trata-se de uma lista para consulta, onde mostra todos os campos de cada Serviço cadastrado, de forma rápida, bem como seu status atual (Coluna "Status").

21- **Editar**: Caso queira alterar as informações, bem como a imagem ou status, de um Serviço, clique nesse ícone que representa uma "pequena caneta", na linha do Serviço desejado.

22- **Excluir**: Caso queira excluir um Serviço existente, clique nesse ícone que representa uma "lixeira", na linha do Serviço desejado.
*Recomendamos evitar a exclusão de um serviço caso não tenha certeza. Sugerimos primeiramente "Inativar" o serviço, para evitar exclusões desnecessárias. Lembre-se, ao inativar um serviço, ele não será apresentado para o solicitante.*



