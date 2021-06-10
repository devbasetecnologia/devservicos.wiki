- [**Suspensões**](#suspensões)
  * [**Consultar Suspensões Realizadas**](#consultar-suspensões-realizadas)
- [**Mensagens de Suspensão no App do prestador**](#mensagens-de-suspensão-no-app-do-prestador)

Se preferir, [clique aqui para ver o video sobre o assunto.](https://youtu.be/5L62au74vDA)


# **Suspensões**

Através da tela "Suspensões", é possivel consultar os prestadores que estão suspensos na plataforma (por qualquer motivo), e também suspendê-los de forma "manual".

Para consultar ou suspender um prestador, acesse o menu "Prestadores > Punição > Suspensões".

<img src="./.attachments/image-72499d37-15a2-46e2-8a98-de4380b39735.png" width="200">  ***
![image](https://user-images.githubusercontent.com/73498763/121563767-1e71ae00-c9f1-11eb-95cc-432460c55907.png)


Após acessar esse menu, será apresentada a tela "Gravar Suspensão", conforme imagem abaixo. Aqui é possível suspender um prestador manualmente.

<img src="./.attachments/image-796408fa-4741-43e5-ac0d-0be388bdac8d.png">  


1- **ID:** Número identificador, gerado automaticamente pelo sistema.

2- **Data/Hora Cadastro:** Data e hora do cadastro, gerado automaticamente pelo sistema.

3- **Administrador:** Também preenchido automaticamente pelo sistema, para registrar qual foi o administrador que realizou a suspensão.

4- **Prestador**: Selecione nesse campo o prestador que será suspenso.

5- **Tipo de suspensão**: Campo preenchido de forma automática pelo sistema. Se for uma suspensão que o prestador estiver cadastrando, ficará registrado como "Suspensão Administrador". 
Caso esteja consultando uma suspensão que tenha ocorrido por causa de uma punição, que foi cadastrada no sistema (conforme explicado no [tópico Punição](https://github.com/devbasetecnologia/devservicos/wiki/Puni%C3%A7%C3%A3o)), o texto será informado conforme o tipo de punição recebida. Por exemplo: "Quantidade Pontos Seguidos", ou "Suspensão Reincidência Período", etc.

6- **Data/Hora Início**: Informe aqui a data de hora que iniciará a suspensão desse prestador.

7- **Data/Hora Fim**: Informe aqui a data de hora que finalizará a suspensão desse prestador.

8- **Dias ou Horas**: Esse campo é preenchido em suspensões que foram realizadas "automaticamente" pelo sistema, conforme alguma regra de punição. Caso esteja cadastrando uma suspensão "manual", esse campo estará "indisponível".

9- **Qtde Dias/Horas**: Esse campo é preenchido em suspensões que foram realizadas "automaticamente" pelo sistema, conforme alguma regra de punição. Caso esteja cadastrando uma suspensão "manual", esse campo estará "indisponível".
 
10- **Suspensão Temporária**: Marque esse campo, se essa for uma Suspensão temporária. Nesse caso, o sistema não irá alterar o status do prestador, ele continuará "aprovado", porém será avisado no app dele que ele está suspenso temporáriamente pelo período informado. 
- Caso esse campo **não** seja marcado, o prestador será suspenso definitivamente, seu status será alterado para "suspenso", e o administrador precisará "aprová-lo" novamente quando quiser "remover" a suspensão.

11- **Motivo**: Informe aqui um motivo para a suspensão. Campo Não obrigatório.

12- **Gravar**: Após informar os campos necessários, clique em "Gravar", para suspender o prestador desejado.


## **Consultar Suspensões Realizadas**

Mais abaixo, na mesma tela de "Suspensões", ficam registradas as suspensões realizadas na plataforma.

- **Suspensões Ativas**

Trata-se dos prestadores que estão suspensos no momento. Essas suspensões podem ser "editadas", "excluídas", ou simplesmente verificar seus detalhes. Veja imagem abaixo:

<img src="./.attachments/image-20832357-8af1-41d1-9ff2-5d1c9b62e1b8.png">

1- **Editar**: Caso queira alterar as informações de uma Suspensão ativa, ou apenas consultar todos os detalhes dela, clique nesse ícone que representa uma "pequena caneta", na linha da Suspensão desejada.

2- **Excluir**: Caso queira excluir uma Suspensão que esteja ativa, clique nesse ícone que representa uma "lixeira", na linha da suspensão desejada.

3- **Detalhar**: Caso queira ver os detalhes de uma suspensão, clique nesse ícone que representa uma "3 traços", na linha da Suspensão desejada. Após clicar nesse ícone, além de exibir os detalhes da suspensão, o sistema apresentará o Histórico de suspensão desse prestador (caso haja).

- **Histórico de Suspensões**

Após marcar a opção "Exibe Histórico", esse relatório apresentará também o histórico de suspensões, além dos prestadores que estão suspensos no momento. Esse histórico permite apenas ser consultado os prestadores que já foram suspensos, assim como ver os detalhes de cada suspensão. Veja imagem abaixo:

<img src="./.attachments/image-6e9495eb-3d58-4eba-8f9b-68f266e292fa.png">

**Apenas para consulta**. Por ser tratar de uma suspensão histórica, o sistema não apresentará as opção de "Editar" e "Excluir" nesses casos. Apenas será possível verificar os detalhes da suspensão, e o histórico de cada prestador, caso ele tenha um histórico de suspensões.

**Detalhar:** Caso queira ver os detalhes de uma suspensão que está como "Histórica", clique nesse ícone que representa uma "3 traços", na linha da Suspensão desejada. Após clicar nesse ícone, além de exibir os detalhes da suspensão, o sistema apresentará o Histórico de suspensão desse prestador (caso haja).

# **Mensagens de Suspensão no App do prestador**

Quando um prestador for suspenso, ele receberá uma mensagem na tela, informando a suspensão e o período se tiver. Também receberá um alerta no "sininho" com o aviso. Veja exemplo abaixo:

<img src="./.attachments/image-f0094660-ac30-4cc2-ba16-6c20562e8d41.png" width="300">

Além do aviso de suspensão, quando a suspensão for encerrada e ele for novamente aprovado, o prestador receberá um alerta avisando que já pode atender novamente as solicitações, conforme exemplo abaixo:

<img src="./.attachments/image-1d312de5-babc-451a-b4b7-6324c5fca7ca.png" width="300">

- Caso um prestador, tente ficar **"on-line"** durante um período de suspensão, ele receberá um aviso na tela, conforme imagem abaixo, dizendo que "Não é possível ficar online durante o período da suspensão".

<img src="./.attachments/image-7963b03f-f80e-4ae1-bdbe-ed0d88b32a55.png" width="400">


