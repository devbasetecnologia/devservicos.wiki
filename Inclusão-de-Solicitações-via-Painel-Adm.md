- [**Introdução**](#introdução)
    + [Empresa/Centro de Custo](#empresacentro-de-custo)
    + [Cliente](#cliente)
    + [Endereço de Origem](#endereço-de-origem)
    + [Agendamento](#agendamento)

<h1><center><b>Inclusão de Solicitações - Painel Adm</b></center></h1>

**# **Introdução****

É possível fazer solicitações de serviços de viagem através da funcionalidade **Novo Pedido** existente no painel do administrador.

Apenas usuários com os seguintes perfis tem acesso a essa funcionalidade: <b>Master e Empresa</b>

Para incluir uma solicitação, o caminho é:

<B>Solicitações > Novo Pedido </b>


![image](https://user-images.githubusercontent.com/73498763/121572930-0ef76280-c9fb-11eb-8d13-be962f62ebe5.png)



A inclusão de pedidos pelo painel do administrador é um processo simples e intuitivo. A seguir, serão detalhados os passos necessários:

**Etapa 1 -**  
**Modalidade**  

Ao acessar a função, a primeira tela apresentada ao usuário é seguinte:

![image](https://user-images.githubusercontent.com/73498763/122465513-92cac500-cf8e-11eb-9dc4-628dc9e01bd1.png) 

Nessa etapa, devem ser definidas as seguintes informações:

- Empresa
- Telefone
- Cliente
- Centro de Custo
- Categoria de Serviço


### Empresa/Centro de Custo
Essa campo só estará disponível no perfil de acesso **Master**.

 É de informação opcional; se informado:

- a lista de clientes será populada com os clientes que tem vínculo com essa empresa. 

- Será possível associar um ou mais centro(s) de custo cadastrados para a empresa, à solicitação.
-  Se algum centro de custo for associado, serão validados seus limites mensais de *quantidade de solicitações/ limite de valor*.
- E quando a solicitação for incluída, ficará associada a esta empresa (na consulta do detalhe da solicitação, relatórios, etc)

### Cliente
Deve ser informado o cliente para o qual será direcionado a solicitação. Sempre será sugerido o cliente padrão, mas caso seja escolhida alguma empresa, é possível também escolher algum cliente que tenha vínculo com aquela empresa. Neste caso, serão validados os limites mensais de *quantidade de solicitações/ limite de valor* deste ciente.


**## Escolha do serviço**

Será apresentada uma relação dos serviços disponíveis para atender a solicitação. Essa lista leva em consideração os mesmo critérios que existem para as solicitações via app, como prestadores disponíveis, raio de atendimento, etc.



![image](https://user-images.githubusercontent.com/73498763/122467258-b1ca5680-cf90-11eb-8e74-38a96bf84cbc.png)  



**Etapa 2 -**  
**Endereço**  

Informe o endereço que deseja realizar o Serviço. 

Obs.: O endereço informado precisa ser validado pelo sistema, portanto, "o sinal verde" no final do campo só fica disponível após o usuário escolher um endereço válido na lista retornada pelo serviço de mapas (conforme demonstrado na animação abaixo).

![ClI8NQS4d8](https://user-images.githubusercontent.com/73498763/122468867-a2e4a380-cf92-11eb-9b3e-36626d9b187b.gif)



**Etapa 3 -**  
**Tempo Estimado**

Selecione a atividade desejada já pré-definida ou a opção Outros onde poderá informar o tempo estimado para a realização do serviço que deseja.


![image](https://user-images.githubusercontent.com/73498763/122469829-c1976a00-cf93-11eb-9355-10f4be7cdeea.png)



**Etapa 4 -**  
**Prestador**

Selecione o prestador para realização do serviço, consegue verificar como é a classificação do prestador na plataforma.

![image](https://user-images.githubusercontent.com/73498763/122470686-babd2700-cf94-11eb-9034-f329b5d84839.png)

**Detalhes do Prestador**  

Consegue obter a informação de quanto tempo o prestador esta cadastrado, quais as notas e os comentários que os cliente fizeram pelo seu atendimento e quais as formas de pagamento aceitas pelo profissional.

![image](https://user-images.githubusercontent.com/73498763/122470876-f5bf5a80-cf94-11eb-823a-11b27ad0ebc8.png)


**## Agendamento**

Caso a intenção seja a criação de um agendamento, o usuário deve clicar no botão **Agendamento** e definir a data/hora desejados. Para maiores detalhes, consultar a [documentação específica](https://github.com/devbasetecnologia/devservicos/wiki/Agendamentos).



**Etapa 5 -**  
**Pagamento**  

Deve ser escolhida a forma de pagamento, porém essa etapa não será necessária caso o serviço seja **Faturado**.

![image](https://user-images.githubusercontent.com/73498763/122471269-6f574880-cf95-11eb-93bb-034019e37e7a.png)  


**Etapa 6 -**  
**Finalização e Resumo**  

Após a inclusão do pedido, será apresentada uma tela que exibe o número desta solicitação. Este número é um link, que pode ser clicado para navegar para o detalhe do pedido.

Nesta mesma tela existe também uma grid que apresenta os *Pedidos em andamento*, que vai sendo atualizada automaticamente mostrando os pedidos incluídos e seus respectivos status. 

É também possível fazer a inclusão de um novo pedido, bastante para isso clicar no botão de mesmo nome.

![image](https://user-images.githubusercontent.com/73498763/122471433-ad546c80-cf95-11eb-8763-8230f5352e7b.png)  




<h3>Criar Solicitação</h3>
Quando estiver satisfeito com os dados informados, o usuário deve clicar no botão <b>Criar Solicitação</b> para confirmar sua solicitação de serviço profissional.