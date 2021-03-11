- [**Tabela - Tarifa Dinâmica**](#tabela---tarifa-dinâmica)
- [**Introdução**](#1-introdução)
- [**Configuração**](#2-configuração)
  * [1 - Região para qual a tabela dinâmica valerá:](#1---região-para-qual-a-tabela-dinâmica-valerá)
  * [2 - Raio de Verificação em quilômetros:](#2---raio-de-verificação-em-quilômetros)
  * [3 - Tempo de Verificação em minutos:](#3---tempo-de-verificação-em-minutos)
  * [4 - Raio em quilômetros onde o aplicativo do prestador irá pesquisar se há precificação dinâmica em vigor:](#4---raio-em-quilômetros-onde-o-aplicativo-do-prestador-irá-pesquisar-se-há-precificação-dinâmica-em-vigor)
  * [5 - Quantidade de solicitações base para a ativação da dinâmica:](#5---quantidade-de-solicitações-base-para-a-ativação-da-dinâmica)
  * [6 - Demanda versus Oferta:](#6---demanda-versus-oferta)
  * [7 - Tabela de configuração de fatores:](#7---tabela-de-configuração-de-fatores)
- [Ativar Tabela Dinâmica no Sistema](#3-ativar-tabela-dinâmica-no-sistema)
- [Tabela Dinâmica no aplicativo do cliente/passageiro](#4-tabela-dinâmica-no-aplicativo-do-clientepassageiro)
- [Tabela Dinâmica no aplicativo do prestador/motorista](#5-tabela-dinâmica-no-aplicativo-do-prestadormotorista)
- [Exemplo de uma configuração inicial na Tabela Dinâmica](#6-exemplo-de-uma-configuração-inicial-na-tabela-dinâmica)

# **Tabela - Tarifa Dinâmica**

Se preferir, [clique aqui para ver o video sobre o assunto.](https://youtu.be/LFx_PaMDtLY)


# **1. Introdução**

O sistema Dev Mobility conta com a funcionalidade de configuração de precificação dinâmica, que permite que os preços sejam alterados de acordo com uma certa quantidade de solicitações em um raio (distância em KM) de verificação definido OU por **demanda** versus **oferta**. 
- **Atenção:** Para ativar a "Tarifa Dinâmica" na sua plataforma, primeiramente acesse o menu "Configurações > Sistema" e marque a opção "Utiliza Tarifa Dinâmica". Após marcar, clique em "Gravar" mais abaixo.

<img src="./.attachments/image-f4fd14fa-f667-45cb-8ea4-cd0377c32b24.png">

# **2. Configuração**


A configuração da **Dinâmica** é feita através da tela: **Configurações > Tabela Dinâmica > Cadastrar**

<img src="./.attachments/image-2c85c74c-5ebc-4927-831e-74440e187b74.png" width="200">

Nesta tela deverão ser definidas as regras e fatores de multiplicação que serão aplicadas nas localizações onde a precificação deverá ser alterada dinamicamente:

<img src="./.attachments/image-1412304c-e94b-4edb-9594-88d6ce25634c.png">

## 1 - Região para qual a tabela dinâmica valerá:
Uma tabela dinâmica pertencerá a uma região inteira, que pode conter uma ou mais cidades. Ex: Central São Paulo, Central Jundiaí. Em outras palavras, esta mesma configuração valerá para todos os serviços dentro desta região, como **X**, **Select**, **Black** e etc... E para que as regras de precificação desta tabela sejam aplicadas aos [Serviços por Região](/SERVIÇOS/Serviços-Por-Região), uma configuração dentro do serviço por região deverá ser marcada, como na imagem abaixo:
<img src="./.attachments/image-39ade80b-458d-4e85-8a4b-0aa5ecb8d71e.png">

Dúvidas:
**Posso configurar uma tabela dinâmica para o Serviço por região **X** e outra para o **Select** dentro da mesma região?**
R: Não é possível. É possível habilitar o Serviço por Região em questão para utilizar a Tabela Dinâmica ou não.
Serviços conveniados por exemplo, poderão ter a tabela dinâmica desabilitada, para que os valores contratados não sejam alterados. Assim como Serviços VIP, que já possuem preços mais altos, para que não fiquem ainda mais altos.

## 2 - Raio de Verificação em quilômetros:
Raio onde a verificação de demanda ou quantidade deverá pesquisar para aplicar as regras da tabela em questão;

## 3 - Tempo de Verificação em minutos: 
Tempo em que a verificação de demanda ou quantidade deverá ser feita e refeita;

## 4 - Raio em quilômetros onde o aplicativo do prestador irá pesquisar se há precificação dinâmica em vigor:
E exibirá um círculo com o fator de multiplicação, para que o prestador possa se deslocar até o local para receber solicitações com os valores multiplicados pelo fator exibido;

## 5 - Quantidade de solicitações base para a ativação da dinâmica:
**Caso preenchido**, o cálculo será feito de acordo com o percentual configurado na tabela de configuração de fatores (passo 7).
O cálculo é feito da seguinte maneira:

Percentual = ((**{Quantidade de Solicitações}** * 100) / **{Quantidade de solicitações base}**) - 100;
EX:  ((**15** * 100) / **3**) - 100 **=** 400
(no exemplo a quantidade de solicitações está 400% maior que a definida (nos últimos minutos (passo 3), dentro do raio de verificação (passo 2), houveram 15 solicitações e a quantidade base definida era 3, logo o fator aplicado será 1,40 (passo 7), considerando a tabela de configuração de fatores abaixo:

<img src="./.attachments/image-61c208dd-06a4-44a2-8788-26169e7935af.png">

**Caso NÃO preenchido**, o cálculo será feito de acordo com o quantidade configurada na tabela de configuração de fatores (passo 7).

Em caso de quantidade, nenhum cálculo é efetuado, o sistema apenas busca o primeiro registro de quantidade da tabela de configuração de fatores menor ou igual a quantidade de solicitações.

Exemplo de tabela por quantidade:  

<img src="./.attachments/image-d10f3275-0194-4ac9-a308-0015018a8d32.png">
  
Utilizando a mesma quantidade do exemplo anterior, de 15 solicitações, e com a tabela de configuração de fatores da imagem acima, o fator aplicado seria 1,70.

## 6 - Demanda versus Oferta:
Faz o cálculo de acordo com a **{Quantidade de Solicitações}** versus **{Quantidade de Prestadores Disponíveis}** no raio de verificação (passo 2).
**Caso preenchido**, o cálculo utilizará a contagem de solicitações (no tempo e raio configurado) dividido pela quantidade de prestadores disponíveis para chegar ao número de **{Quantidade de Solicitações}**, que deverá ser utilizado no cálculo.

Ex:
**{Quantidade de Solicitações}** = (**Contagem de Solicitações** / **{Quantidade de Prestadores Disponíveis}**)

**Contagem de Solicitações** (no tempo de verificação e com endereço de origem no raio configurado) = **15**;
**Quantidade de Prestadores Disponíveis** (Com endereço de origem no raio configurado) = **3**;

(**15** / **3**) = **5**;

Nesse cenário, com o campo **Quantidade de Solicitações Base** preenchido com 3, o cálculo seria o seguinte:
((**5** * 100) / **3**) - 100 **=** 66.666...

<img src="./.attachments/image-f14aca0e-514c-4d8d-bb90-b0ce9b6ebcaa.png">

**Considerando a tabela de configuração de fatores (passo 7) acima, o fator aplicado seria 1.65;**


## 7 - Tabela de configuração de fatores:
Tabela utilizada no cálculo para definição de qual fator deverá ser aplicado.


# 3. Ativar Tabela Dinâmica no Sistema
Para ativar ou desativar a funcionalidade de tabela dinâmica no sistema de forma geral, existe um parâmetro na tela Menu > Configurações > Sistema:

<img src="./.attachments/image-de23b275-dcda-4340-ae83-b066f2a563d9.png">


# 4. Tabela Dinâmica no aplicativo do cliente/passageiro

Quando um cliente (passageiro) solicitar uma corrida, e ele estiver no raio de verificação configurado, o sistema irá cálcular a tabela dinâmica para aquele raio, no tempo de verificação também configurado. 
Se houver um fator em vigor o aplicativo do passageiro apresentará as seguintes informações:
- 1- Ao selecionar o tipo de serviço, será apresentado um simbolo (uma pequena chama), ao lado desse serviço, representando que a tarifa dinâmica está aplicada naquele momento. (veja imagem abaixo)

<img src="./.attachments/image-0be4fdf7-6dc7-431b-828b-070f6160a7ea.png" width="350">

- 2- Ao clicar em "Confirmar" para fazer a solicitação, o aplicativo apresentará uma mensagem na tela (veja imagem abaixo), informando sobre o preço dinâmico que será aplicado com uma explicação. O cliente terá a opção de "Cancelar" ou "Aceitar" (clicando em "Ok, Continuar"). 
Atenção: essa opção pode ser ligada ou desligada pelo administrador da plataforma, na tela de "Configurações > Sistema", opção "Janela Tarifa Dinâmica".

<img src="./.attachments/image-bc1dec27-e0b5-4310-a458-352be090bf0d.png" width="500">

Com a opção marcada, a tela será apresentada para o cliente conforme abaixo:

<img src="./.attachments/image-3ed532d9-be09-4344-a5cc-5feef5a2173e.png" width="350">

# 5. Tabela Dinâmica no aplicativo do prestador/motorista

Quando um prestador (motorista) receber uma solicitação, de uma área em que a Tabela Dinâmica estiver ativa no momento, o aplicativo avisará ele através da tela de aceite de corrida, conforme imagem abaixo.

- É apresentado o simbolo de uma pequena chama (representando a tarifa Dinâmica), com o valor aplicado por essa tarifa ao lado.
Atenção: essa opção pode ser ligada ou desligada pelo administrador da plataforma, na tela de "Configurações > Sistema", opção "Tarifa Dinâmica na tela de Aceitar".

<img src="./.attachments/image-a2fc3c9b-844a-44ef-ad87-92886250eb8b.png" width="500">

Com a opção marcada, a tela será exibida conforme a imagem abaixo:

<img src="./.attachments/image-acaea655-ac14-4e5a-b3b5-6892b628edd4.png" width="350">

- Caso o prestador queira saber se alguma região está com a Tarifa Dinâmica aplicada naquele momento, ele pode clicar no botão que aparece na tela do mapa (parte inferior, botão redondo com uma pequena chama).

<img src="./.attachments/image-d760a5bb-99d3-4def-8b12-75e34c8ceaff.png" width="350">

- Após clicar no botão, o aplicativo dele apresentará uma marcação vermelha com um valor dentro (o circulo vermelho representa a área afetada pela tarifa), mostrando que naquela região a Tarifa Dinamica está aplicada naquele momento. Caso não haja regiões disponíveis naquele momento (com a tarifa aplicada) o sistema não apresentará.

- Se por acaso houver mais de uma região com a Tarifa Dinâmica aplicada, será possivel verificar através do mapa. É possível "arrastar" e "diminuir" o mapa para auxiliar na visualização.

<img src="./.attachments/image-3a99bea4-28df-4ef7-a47c-f2590e45743f.png" width="350">

- As Tarifas podem ser diferentes nas regiões, conforme foi configurado na plataforma. O Aplicativo mostra essa informação dentro do circulo vermelho (trata-se da taxa adicional aplicada naquela região).

<img src="./.attachments/image-b410a4ad-f457-48f6-8544-c1a239f5819c.png" width="350">

<img src="./.attachments/image-e5f97c41-cf14-4793-96f5-754b4bfd767a.png" width="350">

# 6. Exemplo de uma configuração inicial na Tabela Dinâmica

A imagem abaixo, representa um modelo de exemplo simples, para servir de ponto inicial para configurar uma Tabela Dinâmica numa determinada região. Esse modelo, não utiliza o Cálculo por Demanda e Oferta, justamente para facilitar a compreensão. 

As explicações de cada campo encontram-se mais acima, nesta mesma página.

A quantidade de Solicitações Base está definida como "zero", pois assim o sistema tomará como base os valores informados na tabela abaixo, ou seja, nesse caso a partir de 5 solicitações, o sistema aplicará o fator "1,10" em cima dos valores das próximas corridas que ocorrerem nessa região informada (conforme definido no Raio de Verificação).

A partir de 7 solicitações, o fator será "1,30". E assim por diante conforme informado na tabela.

<img src="./.attachments/image-fc43e492-102b-4df7-9be8-ffc9ff26f31a.png">

<img src="./.attachments/image-79f8e06a-75f1-471c-ad82-67b732ac5aa6.png" width="550">

