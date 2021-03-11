- [**Cadastro e configuração dos Tipos de veículos**](#cadastro-e-configuração-dos-tipos-de-veículos)

Se preferir, [clique aqui para ver o video sobre o assunto.](https://youtu.be/IAggBW01fq0)

# **Cadastro e configuração dos Tipos de veículos**

O sistema permite que sejam cadastrados e configurados os tipos de veículos para solicitações de novos pedidos de entregas, e também para viagens. Também permite que sejam alterados os tipos já existentes.

**Para acessar essa tela, vá em "Cadastros > Veículos > Tipo".**

<img src="./.attachments/image-548a76d9-0d4e-43e1-8d41-fe7fadb3a750.png" width="200">

Após acessar esse menu, será apresentada uma tela conforme imagem abaixo, com as opções de incluir novos tipos de veículos, ou editar os existentes.

<img src="./.attachments/image-872a146a-4145-47ff-87d4-fe76025cb32c.png">

1- **ID**: Número identificador, gerado automaticamente pelo sistema.

2- **Descrição**: Informe a descrição do novo tipo de veículo que deseja cadastrar.

3- **Altura Máxima**: Informe nesse campo a Altura Máxima que esse tipo de veículo aceita para o item (ou itens) da entrega.

4- **Largura Máxima**: Informe nesse campo a Largura Máxima que esse tipo de veículo aceita para o item (ou itens) da entrega.

5- **Comprimento Máximo**: Informe nesse campo o Comprimento Máximo que esse tipo de veículo aceita para o item (ou itens) da entrega.

6- **Peso Máximo**: Informe nesse campo o Peso Máximo que esse tipo de veículo aceita para o item (ou itens) da entrega.


7- **Peso Cubado Máximo**: Informe nesse campo o Peso Cubado Máximo desse tipo de veículo.

  **O que é Peso cubado?**

- Representa uma unidade de peso (em kg) que é calculada ao considerar o volume que uma carga ocupa em um veículo. Essa variável é usada para determinar o frete peso, que consiste em comparar o peso físico de uma mercadoria e seu peso cubado. O valor final é feito com base no maior resultado. Conheça sua fórmula e um exemplo do cálculo:

    -> Peso cubado = Comprimento x Largura x Altura x Fator cubagem;
    -> Uma caixa com as dimensões de 80 cm x 60 cm x 30 cm tem o seguinte peso cubado: 0,80 x 0,60 x 0,30 x 300 (fator cubagem padrão) = 43,2 kg.


8- **Fator Cubagem**: Informe nesse campo o Fator Cubagem desse tipo de veículo.

- Fator de cubagem é uma constante, um número que define, em média, qual seria a cubagem ideal (relação entre peso e volume) de uma carga. Seu valor equivale a um metro cúbico (1 m³) do espaço do veículo usado para a movimentação. O valor frequentemente adotado para rodoviário é 300 kg.
 

9- **Agrupamento**: Nesse filtro é necessário escolher a qual Agrupamento esse tipo de veículo pertence. O agrupamento é cadastrado no menu "Cadastros > Veículos > Agrupamento", conforme essas [orientações aqui.](https://github.com/devbasetecnologia/devmobility/wiki/Agrupamento-de-ve%C3%ADculos).

10- **Pin**: Trata-se da imagem correspondente ao tipo de veículo, que será apresentada no mapa, para acompanhamento. Recomendamos sempre utilizar imagens pequenas, com a frente do veículo apontando para cima, sem bordas (com o contorno do veículo em transparência) e "leves" para que não demore a ser apresentada na tela do cliente. (veja exemplo abaixo).

<img src="./.attachments/image-87a75326-1d3e-4dc1-903a-60982798a19e.png" width="50">    .  <img src="./.attachments/image-e529a84d-6929-405c-a7cc-7f6f38ffa2a5.png" width="50">

11- **Ativo**: Marque essa opção para deixar esse tipo de veículo Ativo. 

12- **Gravar**: Após informar todos os campos (ou alterar os desejados), clique no botão "Gravar" para salvar o tipo de veículo.


<img src="./.attachments/image-4fb46e8c-30ab-46ed-9d94-42b6e355394d.png">


13- **Tipos de Veículos**: Esse campo mostra todos os Tipos de Veículos já cadastrados na plataforma, bem como seu status atual.

14- **Ativo?**: Essa coluna mostra se o tipo de veículo está com seu status atual Ativo (sim ou não).

15- **Downloads**: Nesse ícone, é possível fazer o download da imagem que está sendo utilizada no tipo de veículo da linha correspondente. Lembrando, trata-se da imagem do veículo que é apresentada no mapa.

16- **Editar**: Caso queira alterar as informações, bem como a imagem, de um tipo de veículo, clique nesse ícone que representa uma "pequena caneta", na linha do tipo de veículo desejado.

17- **Excluir**: Caso queira excluir um tipo de veículo existente, clique nesse ícone que representa uma "lixeira", na linha do tipo desejado.

