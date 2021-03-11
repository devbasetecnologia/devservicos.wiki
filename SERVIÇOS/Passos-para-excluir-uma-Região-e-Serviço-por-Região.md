- [**Excluir uma Região e Serviço por Região**](#excluir-uma-região-e-serviço-por-região)
- [**Passos para excluir**](#passos-para-excluir)

## **Excluir uma Região e Serviço por Região**

Para excluir uma Região ou Serviço por Região cadastrado na plataforma, é necessários seguir alguns passos, pois o sistema cria vinculos (dependencias) em outras tabelas.
**Por questões de segurança, o sistema não permite que seja excluido uma "Região" ou "Serviço por Região" que já tenha sido utilizado em alguma solicitação.** 

**Atenção: Se tiver uma corrida sequer com ele, não será possível apagar.**

## **Passos para excluir**

Caso não haja solicitações utilizando esses dados, é necessário, seguir os passos abaixo, para tirar todas as "dependencias" deles primeiro:

- retirar os motoristas vinculados ao serviço por região;
- apagar as informações da agenda tarifa dois desse serviço por região;
- verificar se tem cadastro na tela de premiação e **apagar**;
- verificar se tem promoção nessa região e **apagar**;
- excluir (desmarcar) os tipos de pagamentos dentro do serviço por região;
- apagar (excluir) as tabelas de preço dentro do serviço por região (**faixas de preço e cidade**);
- somente depois disso tentar excluir o serviço por região;
- e por último apagar a região (caso deseje).

Se ainda assim, não conseguir apagar esses itens, é bem provavel que haja alguma solicitação utilizando um dos itens acima, criando assim algum vinculo com outras tabelas.
**Nesse caso, não será possível excluir.**
- Lembrando que o **Serviço por Região**, pode apenas ser **"inativado"**, não é necessário excluí-lo.



