- [**Configuração dos Mapas**](#configuração-dos-mapas)
  * [**Tela "Config Maps"**](#tela-config-maps)


# **Configuração dos Mapas**

Trata-se da tela onde é possível definir quais mapas serão utilizados para cada funcionalidade dentro do sistema e apps. Trabalhamos com 3 APIs de mapas: Google, HERE e Mapbox (conforme orientado quando a customização foi realizada). 
Caso queira ver como criar uma conta para utilizar essas API´s, acesse a tela [Entregáveis para customização](/Entregáveis-Para-Customização), na parte que fala sobre a [Criação de Contas Mapbox Here Google.](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/11/Entreg%C3%A1veis-Para-Customiza%C3%A7%C3%A3o?anchor=**cria%C3%A7%C3%A3o-de-contas-mapbox%2C-here-e-google**)

Abaixo segue um resumo do que cada função faz, e para que serve.

![image](https://user-images.githubusercontent.com/73498763/135905189-b53ca7e4-9b9c-4c6e-8e97-f5a6605ea628.png)  


## **Tela "Config Maps"**

Para acessar a tela de configuração dos mapas da sua plataforma, utilize o menu "Configurações > APIs/Integrações > Configurações Maps".



Após acessar esse menu, será apresentada a tela de "Configuração do Sistema dos Mapas", conforme abaixo:


![image](https://user-images.githubusercontent.com/73498763/135904743-0799104a-56fa-46b3-b7ce-c0130f462bec.png)  


1- **Directions**: Função responsável por fornecer as rotas. É o serviço que calcula o tempo, a distância e as direções entre as localizações.

2- **Geocode**: Função responsável por converter endereços (legível por humanos) em coordenadas geográficas (como latitude e longitude) ou vice-versa.

3- **Places**: Função responsável por exibir as informações atualizadas sobre os locais. Essa é a função responsável por completar e sugerir os endereços conforme vão sendo digitados na hora de procurar um endereço no momento em que a solicitação está sendo feita. Os locais são definidos dentro desta API como estabelecimentos, localizações geográficas ou pontos de interesse. 
**Recomendamos utilizar o Google somente nesse campo por ser mais completo e preciso (importante ter uma conta válida e ativa para que esse campo possa ser utilizado com a API do Google).**

4- **Static Maps**: Função que permite incorporar uma imagem estática do mapa em sua página da web ou app, sem a necessidade de JavaScript ou qualquer carregamento dinâmico de página (um exemplo são as imagens do mapa com os pontos no histórico das solicitações).

5- **Tempo Serviço Places**: Tempo em segundos que o app espera após o cliente digitar para consultar a Places API. Dessa forma economiza a quantidade de "requests" feitas ao digitar um endereço. Se informado "0", a consulta será a cada letra digitada. 
Isso é **DESCONSIDERADO** para Places API Google, devido a cobrança deles ser por sessão do local pesquisado e selecionado. Recomendamos deixar pelo menos o valor "1" nesse campo.

6- **Modo Directions Rota**: Defina aqui o tipo de rota que deseja utilizar: Rápida, Curta, ou Balanceada, se você estiver utilizando a API do "HERE" no "Directions". **Atenção: Essa função é considerada SOMENTE para a utilização do directions com a API do "HERE". As outras API não possuem essa função.**

7- **Modo Previsão Viagem**: Calculo de atualização do tempo estimado de chegada do motorista durante a viagem. Deve estar preenchido com o valor "F" para que funcione corretamente. Alteraremos esse valor se necessário.

8- **Configuração da Filial**:  Escolha a Filial que deseja configurar as informações das Apis de Mapa.

9- **Consulta Directions Viagem Meio**: Realiza uma nova consulta no Directions para atualizar a previsão exibida no aplicativo do cliente a cada metade de tempo faltante. Ex: em uma solicitação de 10 minutos, o sistema fará uma consulta aos 5 minutos, depois aos 2,5 minutos, depois aos 1,25 minutos e assim sucessivamente. Caso desmarcada esta opção, o sistema utiliza cálculos matemáticos pra dar a previsão. A previsão matemática pode não ser realista em alguns casos, porém gera uma economia considerável.

10- **Consulta Directions Viagem Final**: Realiza uma nova consulta no Directions para atualizar a previsão exibida no aplicativo do cliente no último mínuto da viagem. 
Ex: em uma solicitação de 10 minutos, o sistema fará uma contagem regressiva, sem utilizar a reconsulta e no último minuto fará uma consulta de directions, para atualizar a previsão e oferecer uma informação mais realista para o cliente. Caso desmarcada esta opção, o sistema utiliza cálculos matemáticos pra dar a previsão. A previsão matemática pode não ser realista em alguns casos, porém gera uma economia considerável.

11- **Consulta PlacesDevBase**: Marque esse opção para sempre realizar uma Consulta ao Places da DevBase. Trata-se de um repositório, com os endereços que já foram utilizado em sua plataforma e ficaram gravados em uma base de dados, para otimizar as consultas e diminuir os custos gerados por pesquisas que são mais utilizadas.

12- **GeoCode Google Contigência**: Marque essa opção para que utilize a API de GeoCode do Google, caso a API GeoCode que foi informada acima fique indisponível por algum motivo fora de nosso controle. Trata-se apenas para casos de contingência.

13- **Directions Google Contigência**: Marque essa opção para que utilize a API de Directions do Google, caso a API Directions que foi informada acima fique indisponível por algum motivo fora de nosso controle. Trata-se apenas para casos de contingência.

14- **GeoCode Mapa Nativo Android**: Marque essa opção, para que o app utilize o mapa nativo do Android para utilização do GeoCode, caso o android em questão tenha um nativo.

15- **GeoCode Mapa Nativo iOS**: Marque essa opção, para que o app utilize o mapa nativo do iOS (iphone) para utilização do GeoCode, caso o iphone em questão tenha um nativo.

16- **Gravar**: Botão para Salvar as alterações realizadas na tela.

- **Atenção:** Conforme explicado mais acima, recomendamos utilizar o Google somente no campo "Places". 
- A utilização do Google nos demais campos, pode gerar maiores gastos devido a quantidade de consultas que será realizada na conta. 


