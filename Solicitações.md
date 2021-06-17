
# **Solicitações Serviços Profissionais** #


Neste Menu Solicitações> Profissionais> o Administrador consegue verificar todas as Solicitações dos Serviços dos Profissionais, abaixo segue um print para mostrar cada função desta tela.


![image](https://user-images.githubusercontent.com/73498763/121701194-08bec000-caa7-11eb-96ed-316725c04054.png)  


**1 - De**: Data inicial para a consulta das solicitações.

**2 - Até:** Data final para a consulta das solicitações.

**3 - Campos para seleção de Filtros:** Nesses campos o administrador pode utilizar os filtros que achar necessário para um melhor gerenciamento da Plataforma e assim cuidar melhor seu negócio.

**4 - Ações:** No Botão Ações temos 3 opções;
Cancelar - Campo que cancela a Solicitação.
Excluir - Campo que exclui a Solicitação.
Detalhe - Campo onde o administrador analisa a solicitação e tem todos os detalhes da mesma.

**5 - Exportar para Excel:** Campo onde o sistema permite o administrador exportar os dados para uma planilha de Excel e obter mais informações das Solicitações.


**6 - Detalhe:** Abaixo segue o print da tela de Detalhe da Solicitação, nela contem todas as informações referentes a solicitação do Serviço Profissional executada.

# **Resumo dos Campos Detalhes dos Serviços Profissionais**

![image](https://user-images.githubusercontent.com/73498763/121743857-63244480-cad8-11eb-921d-e56f5cf2134b.png)  

![image](https://user-images.githubusercontent.com/73498763/121743995-9a92f100-cad8-11eb-9c1a-ff1e0eaff0ce.png)  


**1 - Número da Solicitação:** Criada pelo sistema sequencialmente.

**2 - Status Solicitação:** Qual a situação que este serviço se encontra.

**3 - Tipo de Serviço:** Campo que mostra o serviço escolhido pelo cliente.

**4 - Histórico Status do Pedido:** Cada passo que o pedido passou até 

**5 - Pagamento:** Detalhes de como foi realizado o pagamento, como status, tipo pagamento, descrição pagamento, Order ID (cartão de crédito), número do cartão, D/H Criação, Tarifa mínima, preço base, tempo, fator dinâmica, desconto, valor cliente, valor prestador, valor plataforma, saldo pendente, combinado (corrida prestador). 


**6 - Pagamento Histórico:** Os mesmos detalhes do pagamento item 5, haverá informações nestes campos caso o cliente tenha mudado de forma de pagamento, alterado a rota ou tenha recalculo na solicitação.
*** no caso de cartão de crédito que tenha alterado o valor tanto para mais ou para menos eles aparecerão aqui.  

**(Segue print com exemplo abaixo).**


![image](https://user-images.githubusercontent.com/73498763/122245017-bbbe5d80-ce9b-11eb-9655-8c20071e4873.png)

# **DETALHES DOS CAMPOS PAGAMENTO|PAGAMENTO HISTÓRICO** #

**ID:** Número de Identificação gerado automaticamente pelo sistema.

**Status:** Como esta a situação do pagamento.
 
**Tp Pag:** Tipo de Pagamento (forma de pagamento).  

**Descrição Pag.:** Para qual finalidade foi o pagamento. Ex: Solicitação.  

**Order ID:** Número de autorização entre o Gateway de pagamento e a operadora do Cartão. 
 
**Cód.CC:** Código Conta Corrente.  

**Número Cartão:** Números finais do cartão utilizado na transação.  

**D/H Criação:** Data e Hora da Criação da Solicitação.  

**D/H Pag.:** Data e Hora da Criação do Pagamento.  

**Tarifa Mínima:**  Valor Mínimo a ser cobrado da Solicitação.  

**Preço Base:** Valor que é somado ao tempo.  

**Tempo:** Valor que é somado ao Preço base.  

**Fator Dinâmica:** Campo cobrado se o fator dinâmico estiver configurado.  

**Desconto:** Valor de desconto se o cliente utilizou algum cupom.  

**Valor Fixo Entre Cidades:** Valor que será considerado quando ir de uma cidade para outra. (se no Serviços por Região estiver configurada).  

**Valor Adicional Entre Cidades:**  Valor que será considerado quando ir de uma cidade para outra. (se no Serviços por Região estiver configurada).  

**Parada Adic.:** Parada Adicional que será somada no Valor Cliente.  

**Valor Cliente:**  Valor que o cliente irá pagar.  

**Valor Prestador:**  Valor que o prestador irá receber já com o desconto dos repasses da plataforma.  

**Valor Plataforma:**  Valor que a plataforma irá receber.  

**Saldo Pendente:**  Valor Pendente que o cliente tem de uma corrida anterior, é cobrado pelo sistema automaticamente na próxima solicitação realizada. 
 
**Combinado:** Se o campo estiver Sim, é uma Corrida Prestador (maçaneta) | Se o campo estiver Não, não é uma Corrida Prestador (maçaneta).  





