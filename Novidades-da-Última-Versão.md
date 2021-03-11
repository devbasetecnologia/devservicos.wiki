- [**-Versão 4.3.2***](#-versão-432)
- [**-Versão 4.3.1***](#-versão-431)
- [**-Versão 4.3.***](#-versão-43)
- [**-Versão 4.2.***](#-versão-42)
- [**-Versão 4.1.***](#-versão-41)
- [**-Versão 4.0.***](#-versão-40)
- [**Versão 3.3***](#versão-33)
- [**Versão 3.2.***](#versão-32)
- [**Versão 3.1.***](#versão-31)
- [**Versão 3.0***](#versão-30)

# **-Versão 4.3.2***  
## Novidades nesta versão - App prestador, App cliente e Painel Admin:  
**- Correções gerais;**  
**- Melhorias de performance;**  
**- Histórico de Destino;**  
**- Inclusão da opção de chamar o motorista em viagem de acordo com a distância entre endereço de origem da corrida nova e com o endereço de destino da corrida em curso.  
Quando o motorista é chamado durante uma corrida, é contado a distancia dele até o destino da corrida em curso, mais a distância deste destino até o endereço de origem da nova corrida;**  

# **-Versão 4.3.1***
## Novidades nesta versão - App prestador, App cliente e Painel Admin:
### **Funcionalidades Gerais (para Viagens e Entregas)**  
**- Correções gerais;**  
**- Melhorias de performance;** 
**- Inclusão de tela para alteração de termos de uso e políticas de privacidade;**  
**- Melhorias na tela de Dashboard Faturamento;**  
**- Implementada a geração de log para alteração de solicitação e para funcionalidade de duplicar solicitação;**  

# **-Versão 4.3.***
## Novidades nesta versão - App prestador, App cliente e Painel Admin:
### **Funcionalidades Gerais (para Viagens e Entregas)**
**- Correções gerais;**

### **Campanha de Indicação**
Funcionalidade para possibilitar a indicação de novos usuários para os aplicativos, permitindo oferecer incentivos em forma de benefícios/prêmios para os envolvidos (quem indicou, e indicado).

### **Permitir configurações de Maps por filial**
Agora é possível definir contas distintas para as APIs de mapas para cada filial, assim como definir um limite diário por cliente e motorista de uso das mesmas. As telas de configurações Maps e Maps API foram unificadas em uma só tela e permitem a configuração por filial.

### **Integração com serviço de validação de CPF NewDbase**
Adicionado suporte ao uso de um novo serviço de validação de CPF: **NewDBase**.

### **Antifraude**
Conjunto de recursos destinados a aumentar a segurança em pagamentos feitos via gateway de pagamentos (cartão de crédito). Obs.: Para ativar o sistema antifraude, é necessário a contratação e configuração de um serviço de validação de CPF (NewDbase ou CpfCNPJ - Pacote C).
Modo Antifraude
- **Modo Livre**: utiliza a validação padrão para pagamentos via cartão de crédito (verificação dos dados do cartão com o gateway de pagamento no momento da criação/finalização da corrida).
- **Modo Médio**: além da validação padrão, exige validações adicionais para cadastrar um novo cartão: informação do CPF e nome da mãe do titular.
- **Modo Severo**: Semelhante ao modo médio, porém exige que o cartão seja de titularidade do cliente (não permite cartões de terceiros).
Obs. Modos médio e severo exigem contratação (e respectiva configuração no sistema) do serviço de consulta de documentos Newdbase ou do serviço www.cpfcnpj.com.br (pacote C).

### **Validação de e-mail**
Adicionada uma flag nas Configurações do Sistema,  "Utiliza Validação por Email", que se ativa exige validação do e-mail para novos cadastros de clientes via aplicativo (é enviado para o cliente um e-mail com link de verificação).

### **Integração com Gateway de Pagamentos BF Pay**
Adicionado suporte ao Gateway de Pagamentos BF Pay (cartão de crédito e boleto bancário). Obs.: **FUNCIONALIDADE AINDA NÃO LIBERADA, SERÁ DISPONIBILIZADA FUTURAMENTE**.

### **Limite diário de reenvio de SMS com código de verificação/ e-mail de verificação**
Reenvio de SMS com código de verificação agora limitado a no máximo 3 (três) envios diários por cliente. E-mails de verificação também serão limitados a no máximo 3 (três) envios diários.

### **Tela geração de relatório em Excel dinâmico**
Uma tela para geração de relatório de forma mais simples com foco na exportação de Excel. Disponível no menu do painel admin em: **Relatórios > Geração Excel**.

### **Outras correções e melhorias**
- Tela de Detalhe de Solicitações (Mobilidade) - Adicionado campo "fator dinâmica" na grid de informações de pagamento, que exibe o fator da tarifa dinâmica (quando aplicável)
- Melhoria tela de VerMapa no acesso de empresa ao carregar serviços
- Permitindo que o login de cliente (APP/WEB) seja feito utilizando CPF/CNPJ ou email
- Tela de acompanhar pedido para área de clientes/empresa: adicionada coluna com os motoristas favoritos do agendamento na grid.

# **-Versão 4.2.***

## Novidades nesta versão - App prestador, App cliente e Painel Admin:
### Funcionalidades Gerais (para Viagens e Entregas)
**- Correções gerais;**
**- Realocação de itens no menu**

  **ATENÇÃO, O MENU FOI ALTERADO E VÁRIAS TELAS FORAM REPOSICIONADAS PARA MELHOR AGRUPAMENTO E LOCALIZAÇÃO:**
  - Criado um item no menu chamado DASHBOARDS e as telas Dashboard, Dashboard Prestadores, Dashboard Clientes    e Faturamento Plataforma foram movidas para dentro dele;
  - Criado um item no menu chamado CADASTROS e as telas Administradores, Filiais, Regiões, Places, Tipos de Documento, Veículos, Categoria Mercadoria, Horários de Entrega, Feriados e CEPs Não Atendidos foram movidas para dentro dele;
  - Criado um item no menu chamado GESTÃO DE RELACIONAMENTOS e as telas Ocorrências, Avaliações e SAC foram movidas para dentro dele;
  - Criado um item no menu chamado MARKETING e as telas Alertas, Banner de Notificações, Notificação, Promoções e Publicidade foram movidas para dentro dele;
  - Criado um SUBMENU no menu CONFIGURAÇÕES chamado API/INTEGRAÇÕES e as telas API Pagamentos, Configurações Maps, Maps API e SMS API foram movidas para dentro dele;
  - Criado um SUBMENU no menu CONFIGURAÇÕES chamado SERVIÇOS e as telas Serviços, Serviços por Região e Agenda Tarifa 2 foram movidas para dentro dele;

**- Inclusão de funcionalidades de Premiações automáticas para prestadores: ([documentação](/Prestadores/Premiação))**
  - Inclusão da tela Premiação no Menu > Prestadores;
  - Quando há uma campanha cadastrada e vigente, um ícone (troféu) é exibido no aplicativo do motorista, onde ele poderá clicar e consultar as regras da campanha cadastrada e vigente;
  - Assim que o prestador atinge a meta da campanha ele é premiado, recebe o prêmio em forma de saldo em seu cadastro e recebe um alerta na sua central de alertas, pelo "sininho";

**- Inclusão de funcionalidades de Punição/Suspensões automáticas para prestadores: ([documentação](/Prestadores/Punição))**
  - Inclusão de um SUBMENU Punição no Menu > Prestadores, com as telas:
    - Configuração Pontuação; (tela para configurar as pontuações referentes à punição)
    - Configuração Suspensões; (tela para configurar quais e como as suspensões deverão ser aplicadas)
    - Suspensões; (tela para consultar, alterar e inserir suspensões manualmente)
    - Histórico Pontuação; (tela para consultar o extrato de pontuações dos motoristas)
  - Inclusão de indicador de pontuação do prestador no menu ao lado da média de avaliações (aplicativo prestador);
  - Inclusão de indicador de pontuação do prestador na tela Financeiro abaixo do indicações de Chamadas Aceitas (aplicativo prestador):
    - Clicando na seta > deste indicador, abre-se a tela de extrato de pontos;
    - Clicando na opção REGRAS na tela de extrato de pontos, abre-se a tela de Regras de suspensão, com as explicações das regras de suspensão pelo sistema de pontuação;
  - Inclusão de indicador de quantidade de SUSPENSÕES do prestador na tela Financeiro abaixo do indicações de Chamadas Aceitas, a frente do indicador de pontuação (aplicativo prestador):
    - Clicando na seta > deste indicador, abre-se a tela de consulta de suspensões;
    - Clicando na opção REGRAS na tela de consulta de suspensões, abre-se a tela de Regras de suspensão, com as explicações das regras de suspensão pelo sistema de pontuação;

**- Inclusão da funcionalidade de BlackList (painel admin, aplicativos de cliente e prestador):**
  - Inclusão da tela BlackList no Menu > Gestão de Relacionamentos; (onde é possível consultar e excluir registros);
  - No aplicativo do Prestador, quando ele avalia o Cliente com apenas uma estrela, é exibida a opção "Não atender mais este cliente";
  - No aplicativo do Cliente, quando ele avalia o Prestador com apenas uma estrela, é exibida a opção "Não chamar este motorista nas próximas corridas";

**- Configuração no Tipo de Pagamento para receber na Coleta ou Entrega**

**- Opção de responder na tela de SAC ([documentação](/Gestão-de-Relacionamentos/SAC))**

**- Opções para duplicar e alterar solicitações via admin, via login de empresa e via login de cliente;**

**- Login de cliente não vinculado à empresa pela web;**

**- Botão para desistir de um agendamento assumido (app prestador);**

## ***- Novidades Adicionais nesta versão - Após 28.08.20 - (4.2.5)***
- Correções e melhorias gerais;
- Obrigatoriedade na permissão do GPS (verificar "o tempo todo") ao abrir o app prestador [(Conforme Documentação)](/Permissão-para-o-app-acessar-o-local-do-dispositivo);
- Melhoria no Ícone flutuante (abrir a tela atual do app, mesmo estando "em viagem");

**Tela de consulta à Solicitações: Adicionadas novas opções no botão "Ações":**

- Duplicar Solicitação - Permite criar uma cópia da solicitação, com base nos dados da solicitação original, sendo possível alterar o endereço de origem, endereço de destino, data e hora de agendamento, e adicionar (ou remover) o prestador favorito (para solicitações agendadas). Obs: se forem feitas alterações nos endereços, o valor da solicitação é recalculado.

- Alterar solicitação. Essa ação só é disponibilizada para solicitações ainda não iniciadas. Permite alterar os dados principais: o endereço de origem, endereço de destino, data e hora de agendamento, e adicionar (ou remover) o prestador favorito (para solicitações agendadas). Obs: se forem feitas alterações nos endereços, o valor da solicitação é recalculado.

**Melhorias para Entregas:**

- Faixas de Preços entre Cidades: adicionados campos para informar valores excedentes (fixo ou adicional) caso o peso total da entrega seja superior ao maior peso configurado na faixa de preços entre cidades.

- **App do prestador**: Pagamento na Coleta/Entrega: Configuração (pagamento na coleta ou na entrega) do Tipo de Pagamento agora é levada em consideração em solicitações de entrega; nova versão do app do prestador agora exibe uma mensagem orientando o prestador a fazer a cobrança dos valores, caso o tipo de pagamento seja "posse do prestador".

- **App do cliente**: Se a forma de pagamento escolhida for de "posse do prestador" e configurada para cobrança na entrega, permite o usuário escolher em qual destino deverá ser feita a cobrança, após o cliente confirmar a solicitação na tela de resumo. Se nenhum destino for escolhido, será cobrado em cada destino o valor do respectivo trecho.

- Cadastro do Cliente - Adicionada flag "Informar Valor do Destino". 

- Pedido de Entrega (Web) - Adicionada opção para incluir um valor adicional nos destinos de entrega, a ser cobrado pelo entregador (ex.: valor da(s) mercadorias(s)). Caso seja informado, é exibida uma mensagem no aplicativo do entregador orientando-o a fazer a cobrança. Obs. - É necessário ativar a flag "Informar Valor do Destino" para que esse recurso seja disponibilizado.

- Pedido de Entrega (Web) - Se a forma de pagamento escolhida for de "posse do prestador" e configurada para cobrança na entrega, permite o usuário escolher em qual destino deverá ser feita a cobrança (marcando a checkbox exibida ao lado do endereço no resumo do pedido). Se nenhum destino for escolhido, será cobrado em cada destino o valor do respectivo trecho.

- Pedido de Entrega (Web) - Adicionados históricos para seleção dos últimos endereços de coleta e entrega.

**Correções e Ajustes para Melhoria de Performance:**

- Central de Alertas - Limitado para a exibição aos últimos 100 alertas, para melhoria de performance.
- Tipos de Pagamento - adicionado tratamento para que não seja possível alterar a posse do pagamento dos tipos **"cartão de débito"**, **"cartão de crédito"** e **"faturado"** para **"posse: prestador"**.
- Correção para evitar um erro que poderia ocorrer quando a operação de envio de notificação PUSH não fosse bem sucedida.
- Correção para um erro que poderia ocorrer caso a imagem do Tipo de Veículo não estivesse configurada.
- Correção de um problema nas tratativas de Perfis de Acesso que poderiam impedir o acesso à algumas telas.
- Cupom de Desconto: correção na validação da data de validade do cupom aplicado à solicitação.
- Punições - corrigida situação em que uma punição poderia ser aplicada em dobro para a mesma solicitação, caso ocorresse timeout da tela de aceitar solicitação no app do prestador.
- Correção para situação em que um ou mais destinos da viagem poderiam ficar com distância total percorrida = 0km, caso os dados de GPS enviados pelo aplicativo do prestador tivessem baixa precisão.
- Melhorias no cálculo da distância percorrida nos destinos/segmentos da solicitação, para eliminar divergências que poderiam ocorrer com a distância total da solicitação, em algumas condições.
- Correção no cálculo da distância percorrida no destino de solicitações do tipo "maçaneta" feitas com a opção "informar destino depois".
- Correção para uma condição em que poderia ser creditado em dobro o valor da corrida no saldo do prestador ao finalizar a corrida, caso ocorresse um timeout na cobrança do pagamento via cartão de crédito.
- Adicionada janela de confirmação para operações de exclusão/cancelamento em diversas telas.
- Solicitações feitas com cartão de crédito e que o crédito não seja autorizado pelo gateway de pagamento agora ficam com status da solicitação "Cancelado pelo Sistema" (anteriormente: "Excedeu Tentativas") e status do pagamento "Crédito não Autorizado".

# **-Versão 4.1.***

## Novidades nesta versão - App prestador, App cliente e Painel Admin:
### Funcionalidades Gerais (para Viagens e Entregas)
- Correções gerais;
- WebApi de integração, com métodos para criação de pedidos de viagem e entrega (verificar custo de liberação);
- Opção para solicitação de retirada de saldo no app do prestador;
- Melhorias visuais e inclusão de campos no perfis de cliente e empresa;
- Melhorias na tela Ver Mapa;
- Multa de cancelamento para o motorista;
- Chamar novo motorista automaticamente, caso o prestador que aceitou a corrida cancele;
- Inclusão de várias notificações para central de alertas;
- Melhorias visuais na tela de Nova Viagem;
- Inclusão de histórico de endereços na tela de Nova Viagem;
- Inclusão da opção de **Informar Destino Depois** na tela de Nova Viagem;
- Criação de quadro para pré-cadastros de clientes no painel admin;
- Configuração de **Utiliza Recarga Cliente/Prestador** na tela Menu > Financeiro > Tipo Pagamento Acerto;
- Alteração na exibição do nome dos clientes e prestadores, para ocultar sobrenome;

# **-Versão 4.0.***

## Novidades nesta versão - App prestador, App cliente e Painel Admin:
### Funcionalidades de Entrega
- Tela para cadastro e configuração de categorias de mercadorias no painel admin; ([documentação](/Entregas/Categoria-Mercadoria))
- Tela para cadastro e configuração de feriados no painel admin; ([documentação](/Entregas/Feriados-%2D-Cadastro-e-configuração))
- Tela para configuração dos horários de entrega no painel admin; ([documentação](/Entregas/Horários-de-entrega))
- Tela para cadastro e configuração de agrupamentos de veículos no painel admin; ([documentação](/Cadastros/Veículos/Agrupamento-de-veículos))
- Submenu de Entregas dentro de solicitações no painel admin;
- Opção para Validação do Telefone (de forma manual) para Prestadores e Passageiros. (para casos em que o SMS da operadora não é recebido, impossibilitando continuar o cadastro) no painel admin. ([documentação](/Validação-de-Telefone-de-Forma-Manual))
- Tela de simulação de entregas sem login no painel web; ([documentação](/Entregas/Simulação-de-entregas-sem-login))
- Tela para acompanhar solicitações de entregas pelo login de clientes na web; ([documentação](/Plataforma-Web-para-Clientes/Acompanhar-solicitações-de-entregas-%2D-Cliente-Web))
- Tela de histórico de solicitações de entregas pelo login de clientes na web; ([documentação](/Plataforma-Web-para-Clientes/Histórico-solicitações-de-entregas-%2D-Clientes-Web))
- Recolocação do Menu antigo de viagens para novo Submenu Viagem;
- Submenu Entrega nos aplicativos de cliente e prestador;
- Tela para Nova Entrega no aplicativo de cliente;
- Tela Meus Pedidos com abas para acompanhar e histórico no aplicativo de cliente;
- Tela para Coletas no aplicativo de prestador;
- Tela para Descarregar no aplicativo de prestador;
- Tela para Entregas no aplicativo de prestador;
- Tela de histórico com abas de coletas e entregas no aplicativo de prestador;
- Templates de mensagens com novos modelos para as necessidades de entrega;
- Tela para cadastro e configuração de CEPs não atendidos; ([documentação](/Entregas/CEPs-Não-Atendidos-%2D-Cadastro))

### Funcionalidades de Viagens
- Inclusão da opção Parâmetros para Cálculo de Espera;

### Funcionalidades Gerais (para Viagens e Entregas)
- Tela para cadastro e configuração dos tipos de veículos; ([documentação](/Cadastros/Veículos/Tipos-de-veículos))
- Faixa de Preços por cidades e regiões;
- Opção para validação do telefone de forma manual para prestadores e clientes; ([documentação](/Validação-de-Telefone-de-Forma-Manual))
- Inclusão dos últimos números do cartão de crédito na grid de pagamentos dentro da tela de detalhes da solicitação;
- Inclusão de grid de cartões de crédito cadastrados dentro da tela de detalhes de clientes;
- Tela para configuração das chaves de pagamento dos Gateways de pagamento;
- Inclusão do campo Cliente Padrão no cadastro de empresas (cliente que virá selecionado para novos pedidos pela tela Menu > Solicitações > Viagem > Nova Viagem);
- Inclusão do campo Utiliza Viagem no cadastro de empresas (se a empresa terá acesso aos serviços de viagem);
- Inclusão do campo Utiliza Entrega no cadastro de empresas (se a empresa terá acesso aos serviços de entrega);
- Inclusão do campo Limitar Pedido Cidade no cadastro de empresas (para limitar a empresa a fazer pedidos somente na cidade em que está cadastrada);
- Inclusão do campo Utiliza App no cadastro de empresas (se os clientes vinculados a empresa poderão fazer pedidos pelo app ou somente web);
- Inclusão do campo Lista Serviço Comum no cadastro de empresas (se a empresa e os clientes terá acesso aos serviços comuns, não conveniados); 
- Tela para configuração de perfis e suas permissões (Menu > Config. Permissão > Cadastrar Perfis);
- Inclusão do campo Perfil no cadastro administradores (Para administradores sem perfis configurados, as regras de exibição de menu e opções em tela serão as mesmas de antes, pré-definidas);
- Tela para configuração das chaves do Gateway de Pagamento Cielo, inclusive com chaves diferentes para cada filial, se configuradas. (Menu > Configurações > API Pagamentos) (**OS OUTROS GATEWAYS CADASTRADOS NÃO ESTÃO INTEGRADOS E NÃO FUNCIONAM NO SISTEMA, SOMENTE A OPÇÃO CIELO ESTÁ DISPONÍVEL PARA UTILIZAÇÃO**);
- Opção de envio de push com gravação de alerta de notificação;
- Melhoria na gravação e cálculo de distância para prevenção de erros de rota;
- Transação no Gateway de pagamento para autorização de alteração de trajeto;
 - Relatório de Clientes com quantidade de solicitações em Menu > Relatórios > Relatório de Clientes;
- Central de alertas de notificação no administrador;
- Botão para suspender cliente com campo para enviar notificação de alerta na tela de detalhe de cliente;
- Botão para suspender prestadores na tela de prestadores inadimplentes;
- Tela para consultar, gravar, alterar ou excluir as tabelas dinâmicas que foram ou estão sendo utilizadas;

# **Versão 3.3***
## Novidades nesta versão - App prestador, App cliente e Painel Admin:
1 - Botão "Analisar rota no mapa", dentro do detalhes da solicitação, com mais informações e 3 rotas para análise (rota até cliente, rota estimada e rota realizada); ([documentação](/Analisar-Rotas))
2 - Funcionalidade de Tabela / Tarifa Dinâmica; ([documentação](/Configurações/Tabela-Dinâmica-%2D-Cadastrar-Tarifa)). _**Atenção:**_ _Funcionalidade ainda em testes. Liberação prevista para 15.04.20._
3 - Gravação de Log. Consulta disponível em Menu > Configurações > Log Sistema;
4 - Gravação de simulações (passo anterior à criação da solicitação). Consulta disponível em Menu > Relatório > Simulações, além de indicadores numéricos e gráficos no Dashboard, e botão para acesso a tela com detalhes da simulação dentro do detalhe de Solicitação; 
5 - Parâmetro para configurar se permite ZeroAuth;
6 - Dashboard de clientes;
7 - Login com conta Apple no iOS;
8 - Envio de push para os aplicativos quando houver alteração da tela Menu > Configurações > Sistema;
9 - Filtro de região e serviços na tela Ver Mapa;
10 - Campo para informar URL das parcerias, para que redirecione para o site do estabelecimento ou promoção quando pressionado o campo Regras;
11 - Tela Ver Mapa para o perfil de empresa;
12 - Integração com ÓtimaTel; ([documentação](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/11/Entreg%C3%A1veis-Para-Customiza%C3%A7%C3%A3o?anchor=**voc%C3%AA-vai-querer-valida%C3%A7%C3%A3o-de-telefone-via-sms-(para-passageiros-e-motoristas)%3F**))
13 - Possibilidade de configuração de faixas de cidade (fixo e adicional / pedágio);
14 - Possibilidade de cadastrar ocorrências pelo painel admin;
15 - Correções gerais;

# **Versão 3.2.***

## Novidades nesta versão - App prestador, App cliente e Painel Admin:
1 - Validação de número de telefone repetido no aplicativo do prestador (sistema não permite realizar o cadastro com um número já cadastrado);
2 - Validação de CPF/CNPJ no Aplicativo Cliente (sistema permite apenas um número para CPF e um para CNPJ;
3 - Inclusão do ícone flutuante para o aplicativo do motorista (prestador);
4 - Opção de incluir valores fixos ou adicionais (ex: pedágios) entre cidades no painel Admin;
5 - Botões do motorista para aceitar/recusar solicitação agora são deslizantes (swipe);
6 - Nova tela para configurar validação por SMS;
7 - Campo para definir Valor máximo para Zero Auth; (Tela Configurações > [Serviços Por Região](/SERVIÇOS/Serviços-Por-Região))
8 - Inclusão de item no menu do aplicativo do prestador, com orientações especiais para celulares da marca xiaomi;
9 - Inclusão de Log de alterações no admin, Log de erros e tela para consulta dos Logs gerados;

# **Versão 3.1.***

## Novidades nesta versão - App prestador e Painel Admin:
1 - Funcionalidade de abrir corridas (maçaneta) pelo aplicativo do prestador ([documentação](/Abrir-Corrida-%2D-Maçaneta));

# **Versão 3.0***
 
## Novidades nesta versão - App cliente:
1 - Possibilidade adicionar crédito a carteira (via cartão de crédito) para efetuar corridas ([documentação](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/44/Recarga-Cliente));
2 - Saldo visível no menu;
3 - Cadastro e login com google e Facebook;
**Obs: para ativar login com Facebook consulte os pré-requisitos na [documentação](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/11/Entreg%C3%A1veis-Para-Customiza%C3%A7%C3%A3o?anchor=**cadastro%2Flogin-usando-a-conta-do-facebook-nos-apps**);**
4 - Possibilidade de alterar destino durante a corrida;
5 - Consulta de endereços na tabela Places (Tabela onde são armazenados os destinos já utilizados, para reutilizar e diminuir os custos com API de maps). Caso o endereço procurado não esteja gravado, o aplicativo muda a busca para a API de Places configurada e quando finalizar o endereço é gravado na tabela, para reutilização posterior;

## Novidades nesta versão - App prestador:
1 - Campo para informar tipo da conta bancária (poupança ou conta corrente);
2 - Possibilidade adicionar mais de um veículo ([documentação](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/60/Cadastro-e-Aprova%C3%A7%C3%A3o-de-Prestadores));
3 - Possibilidade adicionar documentos para este veículo adicional;
4 - Possibilidade selecionar veículo com o qual irá trabalhar;
5 - Possibilidade efetuar acerto (pagamento para plataforma) via cartão de crédito quando prestador for do tipo pós-pago ([documentação](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/45/Recarga-Prestador));
6 - Possibilidade efetuar recarga (pagamento para plataforma) via cartão de crédito quando prestador for do tipo pré-pago ([documentação](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/45/Recarga-Prestador));
7 - Visualização tela de extrato das transações que compõe o saldo;
8 - App recebe alerta de notificação de vencimento de documentação;
9 - Cadastro é suspenso se documentação passar do vencimento;
10 - Cadastro e login com google e Facebook;
11 - Saldo visível no menu;
12 - Configuração do Funcionamento do Aplicativo independente do recebimento de Push (SelectJobSolicitacao);

## Novidades nesta versão - Painel Admin:
1 - Configurar Acertos (configurar os dias dos acertos para cada periodicidade, limite negativo);
2 - Tipo de Pagamento Acerto (Cadastros dos tipo de pagamento dos acertos);
3 - Tipo de Acerto (Cadastro dos Tipos de Acerto - Pré e Pós-pago);
4 - Periodicidade de Acerto (Cadastro das periodicidades de acerto);
5 - Pagamentos Acerto (Lista com todos os pagamentos de acertos - recargas de clientes e pagamentos de prestadores);
6 - Valores Recarga (cadastro dos valores e condições para as recargas de clientes e prestadores);
7 - Histórico Saldo Motorista (extrato das transações que compõe o saldo) ([documentação](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/36/Hist%C3%B3rico-de-Saldo));
8 - Histórico Saldo Cliente (extrato das transações que compõe o saldo) ([documentação](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/36/Hist%C3%B3rico-de-Saldo));
9 - Histórico Saldo Pendente (extrato das transações em que falta receber do cliente ou pagar para o prestador) ([documentação](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/36/Hist%C3%B3rico-de-Saldo));
10 - Histórico Saldo Plataforma (extrato das transações em que a plataforma arca com algum custo - desconto de recargas, solicitações com promoção e etc) ([documentação](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/56/Menu-Financeiro?anchor=hist%C3%B3ricos));
11 - Places (Tabela onde são armazenados os destinos já utilizados, para reutilizar e diminuir os custos com API de maps);
12 - Fat. Plataforma (Tela onde ficarão os dados sobre a cobrança da mensalidade da DevBase com a plataforma, boletos faturas);
13 - Dashboard (clientes online nos últimos 10 minutos);
14 - Inclusão do perfil de administradores "Financeiro";
15 - Aprovação de Documentos de veículos de prestadores ([documentação](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/60/Cadastro-e-Aprova%C3%A7%C3%A3o-de-Prestadores));
16 - Aprovação de veículos de prestadores ([documentação](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/60/Cadastro-e-Aprova%C3%A7%C3%A3o-de-Prestadores));
17 - Envio de email de ocorrências para o e-mail do SAC;
17 - Opção para responder as ocorrências ([documentação](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/38/Ocorr%C3%AAncias));
18 - Melhorias e correções nas funcionalidades que envolvem promoções (cupons) ([documentação](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/35/Promo%C3%A7%C3%B5es));
19 - Acesso de cliente conveniado na área admin ([documentação](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/33/Servi%C3%A7os-Conveniados?anchor=10.-acesso-de-clientes-conveniados-ao-painel-web));
20 - Campos para configurar (Sistema) nome, email, logo e etc dos templates de email ([documentação](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/54/Configura%C3%A7%C3%B5es-Sistema));
21 - Ordenar Serviços por sequência;
22 - Serviço Modo Guincho ([documentação](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/47/Servi%C3%A7os-Modo-Guincho));
23 - Tempo online de motoristas no dashboard de prestadores;
24 - Alteração de listagem de solicitação pela data de execução;
25 - Banner de notificações para os clientes agora funcionam com filial, região e cidade ([documentação](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/40/Banner-Notifica%C3%A7%C3%A3o));
26 - Envio de Notificações para os clientes agora funcionam com filial, região e cidade ([documentação](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/41/Notifica%C3%A7%C3%A3o));
27 - Anúncios para os clientes agora funcionam com filial, região e cidade ([documentação](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/50/Publicidade));
28 - Tela para realizar Recarga ou acerto pelo admin ([documentação](https://dev.azure.com/devbasetecnologia/cluber/_wiki/wikis/cluber.wiki/45/Recarga-Prestador?anchor=painel-do-administrador));






