- [**Chat Web**](#chat-web)
- [Acessando o chat no painel do admin](#acessando-o-chat-no-painel-do-admin)
- [Novas configurações da funcionalidade de chat](#novas-configurações-da-funcionalidade-de-chat)
  * [Exibe Chat Admin no App](#exibe-chat-admin-no-app)
  * [Administrador padrão](#administrador-padrão)
- [Chat do administrador - aplicativos](#chat-do-administrador---aplicativos)


## **Chat Web**

O chat web é uma funcionalidade disponível no painel do admin, que permite a comunicação via chat entre o administrador e o cliente e/ou prestador, durante uma corrida.

## Acessando o chat no painel do admin

O chat web pode ser acessado através do ícone de chat, no canto superior direito do painel do administrador:

Na lista de conversas, à esquerda da janela do chat, são listadas os contatos dos prestadores e clientes das solicitações em andamento. Para selecionar uma conversa, basta efetuar um clique nessa conversa.

<img src="./.attachments/image-cadc504f-cafd-4584-a19f-0c1c092018bc.png">

Quando um cliente ou prestador enviar uma mensagem para o administrador, será emitido um sinal sonoro, e uma notificação na área de trabalho.

Também será exibido um sinal de notificação no ícone de chat, no canto superior direito:

<img src="./.attachments/image-acfe8631-1675-409d-842b-2924a5eb7983.png">

Na caixa de mensagens, também será exibido um sinal identificando quais conversas receberam novas mensagens:

<img src="./.attachments/image-4575b80a-2f4a-4b47-bdd4-f973764e4034.png">

Esse sinal de notificação irá persistir até que sejam verificadas todas as novas mensagens:

<img src="./.attachments/mBB7gCr-1fa8f06c-b0f9-460b-bf0f-86030ecb3929.gif">

## Novas configurações da funcionalidade de chat

As seguintes configurações estão disponíveis, para determinar o comportamento do chat do administrador no app dos usuários.

### Exibe Chat Admin no App

Essa flag (em **Configurações > Sistema**) determina se o cliente/prestador terá acesso a aba "Administrador" no chat (e por consequência, vai ser capaz de iniciar a conversa com o Administrador)

<img src="./.attachments/image-727f494e-fd2a-4147-970d-b46f1d6603ab.png">

### Administrador padrão
O administrador padrão determina qual usuário administrador será exibido no app, na aba administrador (quando a flag **Exibe Chat Admin no App** estiver ativa).
Essa configuração fica localizada em **Configurações > Sistema** :

<img src="./.attachments/image-d07a69c8-38a7-4eea-9605-ddb2e0dc03de.png">

## Chat do administrador - aplicativos

Exemplo de como é exibido o chat no app com a opção **Exibe Chat Admin no App** ativa:

<img src="./.attachments/Screenshot_2019-12-26-10-47-05-563_br.com.devbase.cluber-779bd976-be61-4725-b388-82dd42c2d1d0.jpg" width="300">

Exemplo de como é exibido o chat no app com a opção **Exibe Chat Admin no App** desativada:

<img src="./.attachments/Screenshot_2019-12-26-11-27-10-238_br.com.devbase.cluber.debug-db71c115-8844-4257-9865-01c9bfa95623.jpg" width="300">

O exemplo a seguir demonstra que mesmo quando **Exibe Chat Admin no App** está desativada, ainda é possível a conversa entre o usuário e o app, desde que o Administrador inicie a conversa:

<img src="./.attachments/Screenshot_2019-12-26-11-47-11-581_br.com.devbase.cluber.debug-848aa888-197b-48d5-a80c-92347c755e39.jpg" width="300">


