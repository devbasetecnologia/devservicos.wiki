- [Indicação](#indicação)
  * [**Menu Indicação**](#menu-indicação)
    + [Criando uma Campanha de Indicação](#criando-uma-campanha-de-indicação)
- [Exemplos de Campanhas](#exemplos-de-campanhas)
  * [Exemplos de Indicação (DE)](#exemplos-de-indicação--de-)
    + [Indicação DE Clientes - Benefício "Crédito" adicionado ao saldo:](#indica--o-de-clientes---benef-cio--cr-dito--adicionado-ao-saldo-)
    + [Indicação DE Clientes - Benefício "Desconto" na solicitação:](#indica--o-de-clientes---benef-cio--desconto--na-solicita--o-)
    + [Indicação DE Prestador - Benefício "Isenção" no repasse:](#indica--o-de-prestador---benef-cio--isen--o--no-repasse-)
    + [Indicação DE Prestador - Benefício "Crédito" adicionado ao saldo:](#indica--o-de-prestador---benef-cio--cr-dito--adicionado-ao-saldo-)
  * [Exemplo de Indicação (PARA)](#exemplo-de-indica--o--para-)
    + [Indicação PARA Cliente - Benefício "Desconto" na solicitação:](#indica--o-para-cliente---benef-cio--desconto--na-solicita--o-)
    + [Indicação PARA Cliente - Benefício "Crédito" adicionado ao saldo:](#indica--o-para-cliente---benef-cio--cr-dito--adicionado-ao-saldo-)
    + [Indicação PARA Prestador - Benefício "Isenção" no repasse:](#indica--o-para-prestador---benef-cio--isen--o--no-repasse-)
    + [Indicação PARA Prestador - Benefício "Crédito" adicionado ao saldo:](#indicação-para-prestador---benefício--crédito--adicionado-ao-saldo-)
- [Indicação pelo app Passageiro](#indicação-pelo-app-passageiro)
- [Indicação pelo app Prestador](#indicação-pelo-app-prestador)
- [Histórico de Indicações](#Histórico-de-Indicações)

# Indicação

Trata-se da funcionalidade para possibilitar a indicação de novos usuários para os aplicativos, permitindo oferecer incentivos em forma de benefícios/prêmios para os envolvidos, tanto para quem indicou, quanto para quem foi indicado.

**Para ativar a função em sua plataforma**, primeiramente é necessário acessar o menu **"Configurações > Sistema"**, e marcar a opção **"Utiliza Indicação"** e depois clicar em "Gravar", conforme imagem abaixo:  

![image](https://user-images.githubusercontent.com/73498763/98551551-337c3800-227c-11eb-8849-9c0a3cf760ca.png)

## **Menu Indicação**

Após ativar a função na plataforma, é possível criar as campanhas com os benefícios para indicação.
Para acessar essa tela, utilize o menu: **"Marketing > Indicação > Campanha"**

![image](https://user-images.githubusercontent.com/73498763/98387709-81046500-2030-11eb-8898-107e62faf90e.png)

### Criando uma Campanha de Indicação

Após acessar esse menu, será apresentado a seguinte tela, para criação de uma campanha de indicação:

![image](https://user-images.githubusercontent.com/73498763/98388508-a04fc200-2031-11eb-9880-bdd4fa9e2786.png)  

1- ***ID:** Identificação. Campo preenchido de forma automática pelo sistema após finalizar (gravar) a campanha.

2- **Data/Hora Cadastro:** Data e hora que o cadastro da campanha foi realizado. Preenchido de forma automática pelo sistema após finalizar (gravar) a campanha.

3- **Filial:** Selecione a filial que vai utilizar a campanha em questão. Campo não obrigatório, se não for preenchido, a campanha será aplicada em todas as Filiais da plataforma, ou seja, na plataforma toda.

4- **Região:** Selecione a Região que vai utilizar a campanha em questão. Trata-se da região que pertence à filial selecionada. Campo não obrigatório, se não for preenchido, a campanha será aplicada em todas as regiões da Filial escolhida.

5- **Cidade:** Selecione a Cidade que vai utilizar a campanha em questão. Trata-se da Cidade que pertence à região selecionada (caso tenha definido uma). Esse campo também não é obrigatório, e se não for preenchido, a campanha será aplicada em todas as cidades da região que foi selecionada.

6- **Indicação(DE):** Trata-se dos campos relacionados a quem enviará a indicação. Primeiramente escolha entre "Cliente" ou "Prestador". Após selecionar, será apresentado um campo ao lado com as opções do "Beneficio da Indicação (DE)", que são: "Desconto" ou "Crédito" para cliente, e "Isenção" e "Crédito" para o prestador. 
- Ou seja, esse campo é usado para definir quando um "Cliente ou Prestador" faça uma indicação para algum outro usuário que faça o cadastro informando esse código de indicação. Se isso ocorrer, esse cliente ou prestador (que fez a indicação), poderá ter o benefício conforme definido. Esse benefício será disponibilizado somente após o indicado realizar (e finalizar) uma solicitação. Veja exemplos mais abaixo:    

7- **Indicação(PARA):** Trata-se dos campos relacionados a quem receberá a indicação. Primeiramente escolha entre "Cliente" ou "Prestador". Após selecionar, será apresentado um campo ao lado com as opções do "Beneficio da Indicação (PARA)", que são: "Desconto" ou "Crédito" para cliente, e "Isenção" e "Crédito" para o prestador. 
- Ou seja, esse campo é usado para definir quando um "Cliente ou Prestador" receber uma indicação de algum outro usuário, e fazer o cadastro informando esse código de indicação, esse cliente ou prestador, poderá ter o benefício conforme definido. Esse benefício será disponibilizado logo após o indicado realizar o cadastro no app. Veja exemplos mais abaixo:   

8- **Ativo:** Marque esse campo para deixar a campanha "Ativa". Caso queira "desligar" a campanha, apenas desmarque esse campo.

9- **Gravar:** Após realizar as configurações/alterações necessárias, clique nesse botão para "salvar" as informações.

# Exemplos de Campanhas

Os campos foram feitos para tentar facilitar o entendimento. Conforme vai sendo preenchido os campos, o sistema vai apresentando abaixo o que será considerado para cada campanha em questão (veja print de exemplo mais abaixo).  
Como foi explicado nos campos acima, é possível criar campanhas individuais para cada Filial, Região, e até Cidade.   
Além disso, o administrador pode criar 4 tipos diferentes de indicação, são eles: "DE Passageiro PARA Passageiro", "DE Passageiro PARA Prestador", "DE Prestador PARA Prestador" e "DE Prestador PARA Passageiro.  
Em cada um desses tipos, é possível definir "Benefícios" diferentes para cada uma das partes envolvidas (passageiro e/ou prestador), conforme a "indicação" for utilizada.

- **Atenção:** O código de indicação que o sistema cria, **somente dará os benefícios para "quem indicou (DE)"**, se a pessoa que foi indicada **utilizar o código recebido ao fazer o cadastro no app e realizar uma solicitação**, de maneira que ela seja "finalizada". 
- Já a pessoa **"que foi indicada (PARA)"**, ganhará o benefício logo **quando realizar o cadastro** se utilizar o código da indicação que recebeu.
- Essa regra vale para todos os tipos de campanha: cliente, prestador e prêmios.
- É necessário que a campanha esteja "ativa" para que os códigos funcionem.
- Cada campanha gera um código diferente, ou seja, se o código foi gerado em uma campanha, e essa campanha for colocada como "Inativa" após isso, o código não funcionará, mesmo que crie outra campanha e deixe ela ativa.

Veja alguns exemplos abaixo:

## Exemplos de Indicação (DE)

### Indicação DE Clientes - Benefício "Crédito" adicionado ao saldo:

- **Ao indicar outro usuário o cliente poderá ter um crédito no valor de R$ 5,00 adicionado ao seu saldo no aplicativo.**

![image](https://user-images.githubusercontent.com/73498763/98412045-ffbfc900-2055-11eb-9881-c023406e1f9a.png)  

### Indicação DE Clientes - Benefício "Desconto" na solicitação:

- **Ao indicar outro usuário o cliente poderá ter um desconto de R$ 5,00 validos por 10 dias e para tipo de pagamento dinheiro, limitado a 1 utilização por usuário e este valor não irá ignorar a tarifa mínima configurada.**

![image](https://user-images.githubusercontent.com/73498763/98598363-1fa2f700-22b9-11eb-8b22-9ddc08172e41.png)

### Indicação DE Prestador - Benefício "Isenção" no repasse:

- **Ao indicar outro usuário o prestador poderá ter isenção no repasse para plataforma de 3 solicitações.**

![image](https://user-images.githubusercontent.com/73498763/98598754-b1aaff80-22b9-11eb-9bde-f6130f51afb5.png)

### Indicação DE Prestador - Benefício "Crédito" adicionado ao saldo:

- **Ao indicar outro usuário o prestador poderá ter um crédito no valor de R$ 5,00 adicionado ao seu saldo no aplicativo.**

![image](https://user-images.githubusercontent.com/73498763/98599240-6f35f280-22ba-11eb-9ce3-3b2cbf9b9b90.png)

## Exemplo de Indicação (PARA)

### Indicação PARA Cliente - Benefício "Desconto" na solicitação:  

- **Ao ser indicado o cliente poderá ter um desconto de R$ 5,00 validos por 10 dias e para tipo de pagamento 5, limitado a 1 utilização por usuário e este valor não irá ignorar a tarifa mínima configurada.**

![image](https://user-images.githubusercontent.com/73498763/98679569-fd53bc80-233e-11eb-89ca-4fcc5feb22e2.png)

### Indicação PARA Cliente - Benefício "Crédito" adicionado ao saldo:  

- **Ao ser indicado o cliente poderá ter um crédito no valor de R$ 5,00 adicionado ao seu saldo no aplicatido.**

![image](https://user-images.githubusercontent.com/73498763/98680003-92ef4c00-233f-11eb-8bf0-10505a5b1673.png)

### Indicação PARA Prestador - Benefício "Isenção" no repasse:

- **Ao ser indicado o prestador poderá ter isenção no repasse para plataforma de 3 solicitações.**

![image](https://user-images.githubusercontent.com/73498763/98680203-d8137e00-233f-11eb-9a0f-b7000e4fb59a.png)

### Indicação PARA Prestador - Benefício "Crédito" adicionado ao saldo:

- **Ao ser indicado o prestador poderá ter um crédito no valor de R$ 10,00 adicionado ao seu saldo no aplicativo.**

![image](https://user-images.githubusercontent.com/73498763/98414149-9d68c780-2059-11eb-813e-efc174179018.png)

# Indicação pelo app Passageiro

No Menu do app do passageiro, na parte superior, encontra-se o botão "Indique um amigo". Basta clicar nesse botão para verificar as opções disponíveis e informações dos benefícios dessa indicação.  

![image](https://user-images.githubusercontent.com/73498763/98550011-4c83e980-227a-11eb-98c8-1c19d6925442.png)  

Após clicar no botão, será apresentada as opções para indicação, conforme configurado em sua plataforma. 
No exemplo abaixo, temos a indicação de um amigo (passageiro), ou a indicação de um professional (Prestador), bem como as informações referentes ao benefício que esse passageiro receberá se a indicação for utilizada:

![image](https://user-images.githubusercontent.com/73498763/98550107-71785c80-227a-11eb-93cc-4fdcc92ac206.png)  

Nesse exemplo, clicamos sobre o botão "Gerar Código" no campo de "Indique para um amigo". Após clicar, o sistema irá gerar um Código, com a opção de compartilhar (conforme imagem abaixo). É possivel clicar no icone de compartilhamento, e depois selecionar a maneira que quer compartilhar esse código, por exemplo pelo "Whatsapp".  

![image](https://user-images.githubusercontent.com/73498763/98556837-40038f00-2282-11eb-963f-5370a3693829.png)

Após compartilhar, a pessoa indicada receberá uma mensagem com o código gerado.
Veja exemplo abaixo, de como o amigo indicado receberá a mensagem através do "whatsapp":

![image](https://user-images.githubusercontent.com/73498763/98558147-d5ebe980-2283-11eb-82d6-c8318c89b2f1.png)

# Indicação pelo app Prestador

No Menu do app do prestador, na parte superior, encontra-se o botão "Indique um amigo". Basta clicar nesse botão para verificar as opções disponíveis e informações dos benefícios dessa indicação.  

![image](https://user-images.githubusercontent.com/73498763/98577193-57e70d00-229a-11eb-8c3a-983cb4e628ec.png)

Após clicar no botão, será apresentada as opções para indicação, conforme configurado em sua plataforma. 
No exemplo abaixo, temos a indicação de um amigo (passageiro), ou a indicação de um professional (Prestador), bem como as informações referentes ao benefício que esse prestador receberá se a indicação for utilizada:

![image](https://user-images.githubusercontent.com/73498763/98578401-135c7100-229c-11eb-9bb8-d579e03158fb.png)

Nesse exemplo, clicamos sobre o botão "Gerar Código" no campo de "Indique para um profissional". Após clicar, o sistema irá gerar um Código, com a opção de compartilhar (conforme imagem abaixo). É possivel clicar no icone de compartilhamento, e depois selecionar a maneira que quer compartilhar esse código, por exemplo pelo "Whatsapp". 

![image](https://user-images.githubusercontent.com/73498763/98578884-a7c6d380-229c-11eb-9d4d-434d18ab83dc.png)

Após compartilhar, a pessoa indicada receberá uma mensagem com o código gerado.
Veja exemplo abaixo, de como o amigo indicado receberá a mensagem através do "whatsapp":

![image](https://user-images.githubusercontent.com/73498763/98558147-d5ebe980-2283-11eb-82d6-c8318c89b2f1.png)

# Histórico de Indicações  

É possível verificar o histórico de indicações que ocorreram no sistema (caso tenha alguma campanha configurada).
Através do menu: "Marketing > Indicação > Histórico".

![image](https://user-images.githubusercontent.com/73498763/104032080-6a9f9480-51ac-11eb-9ab6-f02097cbb3cb.png)  

Nessa tela é possível verificar as indicações que foram criadas, seus detalhes, e até se foi utilizada ou não o código da indicação.

![image](https://user-images.githubusercontent.com/73498763/104032359-d4b83980-51ac-11eb-80b5-7fadc2f712b9.png)  

Também é possivel verificar mais detalhes através da opção "Ações" que aparece no final da linha de cada indicação, conforme imagem abaixo:

![image](https://user-images.githubusercontent.com/73498763/104032668-3bd5ee00-51ad-11eb-82f0-7d80bca40058.png)
