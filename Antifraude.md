O sistema disponibiliza uma validação feita por CPF no momento do cadastro (contratado através de empresa terceria). 
Porém, além dessa validação no cadastrado, também é possível utilizar o **"Antifraude"**.

O sistema "Antifraude" trata-se de uma verificação mais severa. É um conjunto de recursos destinados a aumentar a segurança em pagamentos feitos via gateway de pagamentos (cartão de crédito).
Nesse tipo de validação antifraude, é consultada mais informações que a validação por CPF faz no momento do cadastro. 
Essas informações são consultadas no momento em que um cliente realiza o cadastro do cartão de crédito, e são consultados os: dados do cartão, data de aniversário, nome da mãe.

Atenção: O Antifraude trata-se de uma função opcional. Para ativar, é necessário a contratação e configuração de um serviço de validação de CPF.

- A contratação deve ser feita diretamente com a DevBase. Nesse caso, utilizamos os serviços da empresa **"NewDbase"**.   
O valor é aproximadamente R$ 0,17 centavos por consulta.  
Caso faça a contratação, esse valor será adicionado na mensalidade da sua plataforma, conforme quantidade de utilização (consultas).

Após contratado o serviço e configurado na plataforma, será possivel escolher entre uma validação "livre", "média" ou "Severa" 

A diferença entre os tipos de validações, é apenas no funcionamento, pois o valor por consulta não é alterado.
Se necessário, é possível alterar o tipo validação sempre que desejar, pela tela de "Configurações > Sistema".

- O **"Modo Livre:"** utiliza a validação padrão para pagamentos via cartão de crédito, ou seja, faz a verificação dos dados do cartão com o gateway de pagamento no momento da criação/finalização da corrida.

- O **"Modo Médio"** (Validação Média): além da validação padrão, exige validações adicionais para cadastrar um novo cartão: informação do CPF e nome da mãe do titular. Exemplo: ele permite que uma pessoa utilize o cartão de outra, desde que ela tenha todos os dados necessários do dono do cartão (dados do cartão, data nascimento, nome da mãe).

- O **"Modo Severo"** (Validação Severa): Semelhante ao modo médio, porém exige que o cartão seja de titularidade do cliente (não permite cartões de terceiros), ou seja, somente o dono do cartão conseguirá utilizar o cartão, pois os dados do cadastro, precisam ser exatamente conforme os dados que forem validados com a consulta realizada no Antifraude.
 
**Importante: A modalidade Antifraude, fará a consulta apenas 1 vez por usuário.**  
Ou seja, após configurado na plataforma, a consulta será feita apenas na primeira vez que os novos usuários cadastrarem o cartão de crédito, ou para os casos de usuários "antigos", a consulta será na primeira vez que for utilizar o cartão após o antifraude estar configurado.  
Se o mesmo usuário cadastrar outros cartões após isso, a consulta não será realizada.  
Quando o antifraude está utilizando o modo "severo", o aplicativo só permite que o usuário, cadastre um cartão em mesmo nome desse usuário.
Exemplo: quando o João cadastra o primeiro cartão, o sistema busca os dados na receita (nome completo, cpf, nome da mãe, data de nascimento) e armazena no sistema. Esse usuário pode apagar o cartão, e cadastrar outro, que o sistema não vai consultar de novo na receita, pois já tem os dados.
O antifraude consiste em conferir se a pessoa que está informando os dados do cartão é realmente o dono.

**Atenção:** O sistema Antifraude, verifica apenas os cadastros dos Passageiros, não afeta os Prestadores.

Caso o admin da plataforma, queira liberar o antifraude para algum determinado cliente, ele poderá acessar o cadastro desse cliente e marcar a opção ("flag") "Cliente Verificado". Dessa forma esse cliente, será considerado "já verificado" e vai poder adicionar cartões com titular de outras pessoas


