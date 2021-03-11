- [**API de Integração**](#api-de-integração)
- [**Calcular Valores de Solicitação de Viagem**](#calcular-valores-de-solicitação-de-viagem)
- [**Calcular Valores de Solicitação de Entrega**](#calcular-valores-de-solicitação-de-entrega)
- [**Criação de Solicitação de Viagem**](#criação-de-solicitação-de-viagem)
- [**Criação de Solicitação de Entrega**](#criação-de-solicitação-de-entrega)
- [**Cancelar Solicitação**](#cancelar-solicitação)
- [**Consultar Status da Solicitação**](#consultar-status-da-solicitação)
- [**Consultar Agrupamentos de Veículo**](#consultar-agrupamentos-de-veículo)
- [**Consultar Formas de Pagamento**](#consultar-formas-de-pagamento)
- [**Consultar Forma de Pagamento por ServicoItem**](#consultar-forma-de-pagamento-por-servicoitem)
- [**Consultar Forma de Pagamento por Serviço e Região**](#consultar-forma-de-pagamento-por-serviço-e-região)
- [**Referência**](#referência)
- [**Códigos de Erros da API**](#códigos-de-erros-da-api)

# **API de Integração**

Este é o manual para que você possa integrar sua empresa à Plataforma Digital da DevBase.

Sugerimos que este documento seja lido com atenção, e usado como guia de referência para quaisquer dúvidas não somente no momento da implementação da integração de sua plataforma com a API da DevBase, mas para quaisquer mudanças nos sistemas.

O conteúdo deste Manual de Integração se destina a programadores e desenvolvedores de plataformas de mobilidade urbana e/ou entregas que desejam realizar a criação de solicitações por integração via API no sistemas da família DevMobility e DevEntregas.

Neste documento o desenvolvedor/analista terá acesso a todos os passos e processos referentes à integração via as funcionalidades da API.

Sugerimos também que, periodicamente e sempre que for iniciar um desenvolvimento relacionado à criação de solicitações, utilize este portal para acompanhamento de mudanças e versionamento dos produtos de nossa plataforma.

# Autenticação da WebApi

Todo consumo da webapi deve ser realizado acompanhando do envio das credenciais de autenticação. O sistema de autenticação utilizado é o Basic Authentication (Basic Auth), e deve ser feito em uma requisição segura HTTPS (TLS 1.2).

<IMG  src="https://i.stack.imgur.com/8B6Dh.png"/>

# Obtenção de chaves de autenticação
Suas credencias de autenticação para o ambiente de produção devem ser solicitadas diretamente para o administrador da plataforma.

# Obtenção de parâmetros internos
- **"ServicoItemID"**: ID do Serviço por região (solicitar ao administrador da plataforma);
- **"TipoPagamentoID"**: ID da forma de pagamento (solicitar ao administrador da plataforma);
- **"CategoriaMercadoriaID"** (Somente para solicitação de entregas): ID da categoria de mercadoria (solicitar ao administrador da plataforma);


# **Calcular Valores de Solicitação de Viagem**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/CalcularValoresViagem](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/CalcularValoresViagem)
Método: POST

Ex. de consumo:

Header: 
```
POST /api/External/CalcularValoresViagem HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic aHDCQHNlVXNyVDV0OkcqT1U2czQwOCYldXNrMHMkIypnY2xqZg==
Content-Type: application/json
Cookie: ARRAffinity=0de3dfe0f956df48d150a3cc8506c1efae6a5e5a5e673891639f0556803020f3
```
JSON de requisição:
```
{
    "ClienteID":"1",
    "EnderecoOrigem":"R. Tv. 1, 61 - Leblon, Catalão - GO, Brasil",
    "ListaDestinoCidade":[
    {
                "Latitude": "-18.164714",
                "Longitude": "-47.94141800000001"
    }]
}
```

## ParamCalculoValores

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
ServicoItemID	|	Inteiro	|		|	Não	|	O código do serviço desejado (opcional, se não informado, serão listados todos os serviços disponíveis.	
ClienteID	|	Inteiro	|		|	Sim *	|	Obrigatório para acessos de empresa (* Não é necessário informar esse campo se o cadastro de integração for de cliente) 	.
Latitude	|	Texto	|	20	|	Não	|	Latitude do endereço. ¹	
Longitude	|	Texto	|	20	|	Não	|	Longitude do endereço. ¹	
EnderecoOrigem	|	Texto	|	300	|	Sim	|		
ListaDestinoCidade	|	List\<EnderecoDestino\>	|		|	Sim	|	Lista de destinos. Obrigatória a informação de ao menos 1 destino.	


¹ Se latitude/longitude não forem informadas, serão definidas automaticamente com base nas informações do endereço.									

## EnderecoDestino									
Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	Propriedade
|-----------|:-----------|:-----------|:-----------|:-----------|							
Endereco	|	Texto	|	300	|	Sim	|	Logradouro com número.
Latitude	|	Texto	|	20	|	Não	|	Latitude do endereço. ¹	
Longitude	|	Texto	|	20	|	Não	|	Longitude do endereço. ¹	


¹ Se latitude/longitude não forem informadas, serão definidas automaticamente com base nas informações do endereço.

Ex. de retorno bem sucedido:

## Status: <font color="green">200</font> OK
```
{
    "RetornoCalculoValores": {
        "Latitude": "-18.1498",
        "Longitude": "-47.93871",
        "EnderecoOrigem": "Travessa Um, Residencial Leblon, Catalão - GO, 75703-490, Brasil",
        "ListaDestinoCidade": [
            {
                "Endereco": "Rua João Boaventura, 217, São João, Catalão - GO, 75703-260, Brasil",
                "Peso": null,
                "AlturaCM": null,
                "LarguraCM": null,
                "ComprimentoCM": null,
                "Latitude": "-18.16493",
                "Longitude": "-47.9415"
            }
        ],
        "ListaServicoValor": [
            {
                "ServicoItemID": 1,
                "ServicoNome": "X",
                "Valor": 7.99
            }
        ]
    }
}
```

Ex. de retorno com erro:
## Status: <font color="red">400</font> Bad Request
```
{
    "message": "Endereço de origem não econtrado. Por favor, informe um endereço de origem válido."
}
```

# **Calcular Valores de Solicitação de Entrega**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/CalcularValoresEntrega](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/CalcularValoresEntrega)
Método: POST

Ex. de consumo:

Header: 
```
POST /api/External/CalcularValoresEntrega HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic aHDCQHNlVXNyVDV0OkcqT1U2czQwOCYldXNrMHMkIypnY2xqZg==
Content-Type: application/json
Cookie: ARRAffinity=0de3dfe0f956df48d150a3cc8506c1efae6a5e5a5e673891639f0556803020f3
```
JSON de requisição:
```
{
    "ClienteID":"1",
    "ServicoItemID":"201",
    "EnderecoOrigem":"R. Tv. 1, 61 - Leblon, Catalão - GO, Brasil",
    "AgrupamentoVeiculoID":"2",
    "ListaDestinoCidade":[
    {
        "Endereco": "Rua João Boaventura, 217, São João, Catalão - GO, 75703-260, Brasil",
        "Peso":"1",
        "AlturaCM":"1",
        "LarguraCM":"1",
        "ComprimentoCM":"1"
    }]
}
```

## ParamCalculoValores

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
ClienteID	|	Inteiro	|		|	Sim *	|	Obrigatório para acessos de empresa (* Não é necessário informar esse campo se o cadastro de integração for de cliente).
ServicoItemID	|	Inteiro	|		|	Não	|	O código do serviço desejado (opcional, se não informado, serão listados todos os serviços disponíveis).	
AgrupamentoVeiculoID	|	Inteiro	|		|	Sim	|	O código do agrupamento de veículos.	
Latitude	|	Texto	|	20	|	Não	|	Latitude do endereço. ¹	
Longitude	|	Texto	|	20	|	Não	|	Longitude do endereço. ¹	
EnderecoOrigem	|	Texto	|	300	|	Sim	|		
ListaDestinoCidade	|	List\<EnderecoDestino\>	|		|	Sim	|	Lista de destinos. Obrigatória a informação de ao menos 1 destino.	


¹ Se latitude/longitude não forem informadas, serão definidas automaticamente com base nas informações do endereço.									

## EnderecoDestino									
Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	Propriedade
|-----------|:-----------|:-----------|:-----------|:-----------|							
Endereco	|	Texto	|	300	|	Sim	|	Logradouro com número.
Latitude	|	Texto	|	20	|	Não	|	Latitude do endereço. ¹	
Longitude	|	Texto	|	20	|	Não	|	Longitude do endereço. ¹	
Peso	|	Decimal	|	15,3	|	Sim	|	Peso da mercadoria	
AlturaCM	|	Inteiro	|		|	Sim ²		|	Altura da mercadoria	
LarguraCM	|	Inteiro	|		|	Sim ²		|	Largura da mercadoria	
ComprimentoCM	|	Inteiro	|		|	Sim ²		|	Comprimento da mercadoria	

¹ Se latitude/longitude não forem informadas, serão definidas automaticamente com base nas informações do endereço.

² Obrigatórios caso o serviço esteja parametrizado para exigir informação das medidas.




Ex. de retorno bem sucedido:

## Status: <font color="green">200</font> OK
```
{
    "RetornoCalculoValores": {
        "Latitude": "-18.1498",
        "Longitude": "-47.93871",
        "EnderecoOrigem": "Travessa Um, Residencial Leblon, Catalão - GO, 75703-490, Brasil",
        "ListaDestinoCidade": [
            {
                "Endereco": "Rua João Boaventura, 217, São João, Catalão - GO, 75703-260, Brasil",
                "Peso": 1.0,
                "AlturaCM": null,
                "LarguraCM": null,
                "ComprimentoCM": null,
                "Latitude": "-18.16483",
                "Longitude": "-47.94152"
            }
        ],
        "ListaServicoValor": [
            {
                "ServicoItemID": 201,
                "ServicoNome": "Entrega Agora",
                "Valor": 24.67
            }
        ]
    }
}
```

Ex. de retorno com erro:
## Status: <font color="red">400</font> Bad Request
```
{
    "message": "Veículos não compatíveis com a carga definida. Por favor verifique os volumes (tamanho/peso/quantidade) e tente novamente."
}
```


# **Criação de Solicitação de Viagem**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/CriarSolicitacaoViagem](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/CriarSolicitacaoViagem)
Método: POST

Ex. de consumo:

Header: 
```
POST /api/External/CriarSolicitacaoViagem HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic aHDCQHNlVXNyVDV0OkcqT1U2czQwOCYldXNrMHMkIypnY2xqZg==
Content-Type: application/json
Cookie: ARRAffinity=0de3dfe0f956df48d150a3cc8506c1efae6a5e5a5e673891639f0556803020f3
```
JSON de requisição:
```
{
    "ClienteID": 3,
    "ServicoItemID": 5,
    "TipoPagamentoID": 4,
    "Valor": 12.54,
    "enderecoOrigem": {
        "Endereco": "Rua da Padroeira, 200 - Centro",
        "CEP": "13218230",
        "Cidade": "Jundiaí ",
        "EstadoSigla": "SP",
        "Observacao": "Próximo à padaria"
    },
    "lstDestino": [
        {
            "Endereco": "R. Euclídes da Cunha, 70 - Centro, Jundiaí - SP, 13201-833",
            "CEP": "13201-833",
            "Cidade": "Jundiaí",
            "EstadoSigla": "SP",
            "Observacao": "PA Unimed"
        },
        {
            "Endereco": "R. Onze de Junho, 169 - Centro",
            "CEP": "13201-038",
            "Cidade": "Jundiaí",
            "EstadoSigla": "SP"
        }
    ]
}
```

## Solicitacao

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
ServicoItemID	|	Inteiro	|		|	Sim	|	O código do serviço desejado.	
ClienteID	|	Inteiro	|		|	Sim *	|	Obrigatório para acessos de empresa (* Não é necessário informar esse campo se o cadastro de integração for de cliente) 	.
enderecoOrigem	|	EnderecoSolicitacao	|		|	Sim	|		
lstDestino	|	List\<EnderecoSolicitacao\>	|		|	Sim	|	Lista de destinos. Obrigatória a informação de ao menos 1 destino.	
DataHoraAgendamento	|	Datahora	|		|	Não	|	Data/hora para agendamento da solicitação. Opcional. Se não informado, a solicitação será executada imediatamente.	
Valor	|	Decimal	|	15,2	|	Não	|	Se o campo "Valor" não for informado, será calculado automaticamente pelo sistema com base nos parâmetros de preço do serviço.	
TipoPagamentoID	|	Inteiro	|		|	Sim	|	ID do tipo de pagamento.	
									
									
									
## EnderecoSolicitacao									
Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	Propriedade
|-----------|:-----------|:-----------|:-----------|:-----------|							
CEP	|	Texto	|	9	|	Sim	|	CEP do endereço.
Endereco	|	Texto	|	300	|	Sim	|	Logradouro com número.
Cidade	|	Texto	|	100	|	Sim	|	Cidade do endereço.
EstadoSigla	|	Texto	|	100	|	Sim	|	Sigla do estado (SP, RJ, MG, etc)
Latitude	|	Texto	|	20	|	Não	|	Latitude do endereço. ¹	
Longitude	|	Texto	|	20	|	Não	|	Longitude do endereço. ¹	
Observacao	|	Texto	|	300	|	Não	|		

¹ Se latitude/longitude não forem informadas, serão definidas automaticamente com base nas informações do endereço.

Ex. de retorno bem sucedido:

## Status: <font color="green">201</font> Created
```
{
    "Resultado": {
        "ok": true,
        "descricao": "Solicitação criada com sucesso.",
        "resultado": {
            "SolicitacaoID": 2086,
            "DataHoraCriacao": "2020-05-22T18:33:24.1178131"
        }
    }
}
```

Ex. de retorno com erro:
## Status: <font color="red">400</font> Bad Request
```
{
    "Resultado": {
        "ok": false,
        "descricao": "Verifique a mensagem de erro.",
        "resultado": {
            "codigo": 131,
            "mensagemErro": "enderecoOrigem não pode ser nulo."
        }
    }
}
```

# **Criação de Solicitação de Entrega**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/CriarSolicitacaoEntrega](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/CriarSolicitacaoEntrega)
Método: POST

Ex. de consumo:

Header:
```
POST /api/External/CriarSolicitacaoEntrega HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic aHDCQHNlVXNyVDV0OkcqT1U2czQwOCYldXNrMHMkIypnY2xqZg==
Content-Type: application/json
Cookie: ARRAffinity=0de3dfe0f956df48d150a3cc8506c1efae6a5e5a5e673891639f0556803020f3
```
JSON de requisição:
```
{
    "ClienteID": 10,
    "ServicoItemID": 201,
    "TipoPagamentoID": 25,
    "Valor": 16.14,
    "enderecoOrigem": {
        "Endereco": "Rua do Rosário, 100 - Centro",
        "CEP": "13218230",
        "Cidade": "Jundiaí ",
        "EstadoSigla": "SP",
        "Observacao": "Portão cinza",
        "NomeContato": "João",
        "CelularContato": "11937732528",
        "EmailContato": "joao@teste.com.br"
    },
    "lstDestino": [
        {
            "Endereco": "Avenida Antônio Frederico Ozanan, 6000, Vila Rio Branco",
            "CEP": "13215900",
            "Cidade": "Jundiaí",
            "EstadoSigla": "SP",
            "Observacao": "Casa dos fundos",
            "NomeContato": "José",
            "CelularContato": "11937362598",
            "EmailContato": "jose@gmail.com",
            "lstMercadoria": [
                {
                    "CategoriaMercadoriaID": 1,
                    "Quantidade": 1,
                    "Peso": 1.35,
                    "Valor": 1200.35,
                    "Altura": 65,
                    "Largura": 112,
                    "Comprimento": 15,
                    "Descricao": "Televisão"
                }
            ]
        },
        {
            "Endereco": "Rua Coronel Boaventura Mendes Pereira, 45 - Vila Boaventura",
            "CEP": "13201-801",
            "Cidade": "Jundiaí",
            "EstadoSigla": "SP",
            "lstMercadoria": [
                {
                    "CategoriaMercadoriaID": 1,
                    "Quantidade": 1,
                    "Peso": 0.45,
                    "Valor": 750.99,
                    "Altura": 20,
                    "Largura": 10,
                    "Comprimento": 1,
                    "Descricao": "Celular"
                },
                {
                    "CategoriaMercadoriaID": 2,
                    "Quantidade": 2,
                    "Peso": 0.312,
                    "Valor": 35,
                    "Altura": 2,
                    "Largura": 2,
                    "Comprimento": 20,
                    "Descricao": "Cabos"
                }
            ]
        }
    ]
}
```
## Solicitacao

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
ServicoItemID	|	Inteiro	|		|	Sim	|	O código do serviço desejado.	
ClienteID	|	Inteiro	|		|	Sim *	|	Obrigatório para acessos de empresa (* Não é necessário informar esse campo se o cadastro de integração for de cliente) 	.
enderecoOrigem	|	EnderecoSolicitacao	|		|	Sim	|		
lstDestino	|	List\<EnderecoSolicitacao\>	|		|	Sim	|	Lista de destinos. Obrigatória a informação de ao menos 1 destino.	
DataHoraAgendamento	|	Datahora	|		|	Não	|	Data/hora para agendamento da solicitação. Opcional. Se não informado, a solicitação será executada imediatamente.	
Valor	|	Decimal	|	15,2	|	Não	|	Se o campo "Valor" não for informado, será calculado automaticamente pelo sistema com base nos parâmetros de preço do serviço.	
TipoPagamentoID	|	Inteiro	|		|	Sim		|	ID do tipo de pagamento.	
									
									
									
## EnderecoSolicitacao									
Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	Propriedade
|-----------|:-----------|:-----------|:-----------|:-----------|							
CEP	|	Texto	|	9	|	Sim	|	CEP do endereço.
Endereco	|	Texto	|	300	|	Sim	|	Logradouro com número.
Cidade	|	Texto	|	100	|	Sim	|	Cidade do endereço.
EstadoSigla	|	Texto	|	100	|	Sim	|	Sigla do estado (SP, RJ, MG, etc)
Latitude	|	Texto	|	20	|	Não	|	Latitude do endereço. ¹	
Longitude	|	Texto	|	20	|	Não	|	Longitude do endereço. ¹	
Observacao	|	Texto	|	300	|	Não	|		
NomeContato	|	Texto	|	150	|	Não	|		
EmailContato	|	Texto	|	100	|	Não	|		
CelularContato	|	Texto	|	20	|	Não	|		
lstMercadoria	|	List\<Mercadoria\>	|		|	Sim *	|	Obrigatoriedade definida de acordo com a parametrização do Serviço. Se não obrigatório, será desconsiderado.	

¹ Se latitude/longitude não forem informadas, serão definidas automaticamente com base nas informações do endereço.
									
## Mercadoria									
Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
Descricao	|	Texto	|	150	|	Sim	|	Descrição da mercadoria.	
Altura	|	Inteiro	|		|	Sim ¹		|	Altura da mercadoria	
Largura	|	Inteiro	|		|	Sim ¹		|	Largura da mercadoria	
Comprimento	|	Inteiro	|		|	Sim ¹		|	Comprimento da mercadoria	
Quantidade	|	Inteiro	|		|	Sim	|	Quantidade de itens.	
Peso	|	Decimal	|	15,3	|	Sim	|	Peso da mercadoria	
Valor	|	Decimal	|	15,2	|	Sim	|	Valor da mercadoria.	
CategoriaMercadoriaID	|	Inteiro	|	|	Sim		|	ID da categoria de mercadoria.	

¹ Obrigatórios caso o serviço esteja parametrizado para exigir informação das medidas.

Ex. de retorno bem sucedido:
## Status: <font color="green">201</font> Created
```
{
    "Resultado": {
        "ok": true,
        "descricao": "Solicitação criada com sucesso.",
        "resultado": {
            "SolicitacaoID": 2087,
            "DataHoraCriacao": "2020-05-22T18:36:48.1178131"
        }
    }
}
```

Ex. de retorno com erro:
## Status: <font color="red">400</font> Bad Request
```
{
    "Resultado": {
        "ok": false,
        "descricao": "Verifique a mensagem de erro.",
        "resultado": {
            "codigo": 102,
            "mensagemErro": "lstMercadoria - ServicoItemID exige que sejam informadas as medidas (Altura, Largura e Comprimento) das mercadorias."
        }
    }
}
```

# **Cancelar Solicitação**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/CancelarSolicitacao?solicitacaoID={id}&tipo={string}&cancEngano={boolean}&cliNaoEncontrado={boolean}](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/CancelarSolicitacao)
Método: POST

## Parâmetros

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
solicitacaoID	|	Inteiro	|		|	Sim 	|	
tipo	|	String	|	1	|	Sim 	|	Indica se o cancelamento foi por iniciativa do Cliente ("C") ou do prestador ("P"). Valores aceitos: "C" ou "P".
cancEngano	|	Boolean	|		|	Não	|	Indica se o cancelamento foi feito devido ao aceite da solicitação por engano. Considerado apenas em cancelamentos por iniciativa do prestador. Default: false.
cliNaoEncontrado	|	Boolean	|		|	Não	|	Indica se o cancelamento foi feito devido ao cliente não ter sido encontrado no endereço informado. Considerado apenas em cancelamentos por iniciativa do prestador.Default: false.


Ex. de consumo:

Header: 
```
POST /api/External/CancelarSolicitacao?solicitacaoID=4&tipo=P&cancEngano=false&cliNaoEncontrado=true HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic aHDCQHNlVXNyVDV0OkcqT1U2czQwOCYldXNrMHMkIypnY2xqZg==
Content-Type: application/json
Cookie: ARRAffinity=0de3dfe0f956df48d150a3cc8506c1efae6a5e5a5e673891639f0556803020f3
```

Ex. de retorno bem sucedido:

## Status: <font color="green">200</font> OK
```
{
    "message": "OK"
}
```

Ex. de outros retornos:
## Status: <font color="red">404</font> Not Found
```
{
    "message": "Solicitação não encontrada"
}
```

# **Consultar Status da Solicitação**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/SolicitacaoStatus?solicitacaoID={id}](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/SolicitacaoStatus={id})
Método: GET

Ex. de consumo:

Header: 
```
GET /api/External/SolicitacaoStatus?solicitacaoID=67563 HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic NCQhVnpMJnA0Wmo1OjVualBlJretc1QyYQ==
```

Ex. de retorno bem sucedido:

## Status: <font color="green">200</font> OK
```
{
    "SolicitacaoStatus": {
        "SolicitacaoID": 10,
        "TipoSolicitacaoID": 4,
        "TipoSolicitacaoDesc": "Entrega",
        "StatusSolicitacaoID": 4,
        "StatusSolicitacaoDesc": "Solicitação Finalizada"
    }
}
```

Ex. de retorno com erro:
## Status: <font color="red">400</font> Bad Request
```
{
    "Message": "The request is invalid.",
    "MessageDetail": "The parameters dictionary contains a null entry for parameter 'solicitacaoID' of non-nullable type 'System.Int64' for method 'System.Net.Http.HttpResponseMessage GetSolicitacaoStatus(Int64)' in 'WebApi.Controllers.ExternalController'. An optional parameter must be a reference type, a nullable type, or be declared as an optional parameter."
}
```

# **Consultar Agrupamentos de Veículo**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/AgrupamentoVeiculo](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/AgrupamentoVeiculo)
Método: GET

Ex. de consumo:

Header: 
```
GET /api/External/AgrupamentoVeiculo HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic NCQhVnpMJnA0Wmo1OjVualBlJretc1QyYQ==
```

Ex. de retorno bem sucedido:

## Status: <font color="green">200</font> OK
```
{
    "AgrupamentoVeiculo": [
        {
            "AgrupamentoVeiculoID": 1,
            "AgrupamentoVeiculoDesc": "Moto",
            "ImagemAgrupamento": "https://sacluber.blob.core.windows.net/imagens/moto-de-entrega-preto.png",
            "Ativo": true,
            "Mensagem": "Entrega Expressa (mesmo dia). Pequenos volumes de até 40 x 30 x 30 cm e 20 kg.",
            "InformaMedidas": false,
            "InformaPeso": false,
            "FatorCubagem": 300,
            "InformaProdutos": false,
            "ProdutoUnico": false
        },
        {
            "AgrupamentoVeiculoID": 2,
            "AgrupamentoVeiculoDesc": "Cargas",
            "ImagemAgrupamento": "https://sacluber.blob.core.windows.net/imagens/truck-preto.png",
            "Ativo": true,
            "Mensagem": "Entregas de cargas e pacotes de maior volume/dimensão. Serviços de entrega no mesmo dia, ou dia seguinte (consultar disponibilidade na cidade de origem).",
            "InformaMedidas": true,
            "InformaPeso": true,
            "FatorCubagem": 300,
            "InformaProdutos": true,
            "ProdutoUnico": false
        }
    ]
}
```

Ex. de retorno com erro:
## Status: <font color="red">401</font> Unauthorized
```
{
    "error": {
        "code": 401,
        "message": "Não Autorizado: Acesso negado devido a credenciais inválidas."
    }
}
```

# **Consultar Formas de Pagamento**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/FormaPagamento?clienteID={id}&servicoItemID={id}&valor={decimal}](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/FormaPagamento)
Método: GET

## Parâmetros

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
clienteID	|	Inteiro	|		|	Sim 	|	
servicoItemID	|	Inteiro	|		|	Não 	|	Se informado, lista as formas de pagamento disponíveis para o serviço específico. Se não informado, lista todas as formas de pagamento de todos os serviços.
valor	|	Decimal	|	15,2	|	Não	|	Se informado, só lista a forma de pagamento Saldo em Carteira comportar o valor (i.e., se o valor do saldo for igual ou superior o valor informado).	

Ex. de consumo:

Header: 
```
GET /api/External/FormaPagamento?clienteID=314&servicoItemID=213&valor=10.23 HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic NCQhVnpMJnA0Wmo1OjVualBlJretc1QyYQ==
```

Ex. de retorno bem sucedido:

## Status: <font color="green">200</font> OK
```
{
    "FormaPagamento": [
        {
            "BandeiraCartaoImg": null,
            "objCartaoCredito": null,
            "TipoPagamentoID": 4,
            "TipoPagamentoDesc": "Maquina de Cartão",
            "Ativo": false,
            "DependePrestador": false,
            "TaxaFixa": null,
            "TaxaPorcentagem": null,
            "PossePagamento": 2,
            "Viagem": false,
            "Entrega": false,
            "ReceberColetaOuEntrega": null,
            "CalcularRetorno": false
        },
        {
            "BandeiraCartaoImg": null,
            "objCartaoCredito": null,
            "TipoPagamentoID": 5,
            "TipoPagamentoDesc": "Dinheiro",
            "Ativo": false,
            "DependePrestador": false,
            "TaxaFixa": null,
            "TaxaPorcentagem": null,
            "PossePagamento": 2,
            "Viagem": false,
            "Entrega": false,
            "ReceberColetaOuEntrega": null,
            "CalcularRetorno": true
        },
        {
            "BandeiraCartaoImg": null,
            "objCartaoCredito": null,
            "TipoPagamentoID": 25,
            "TipoPagamentoDesc": "Boleto",
            "Ativo": false,
            "DependePrestador": false,
            "TaxaFixa": null,
            "TaxaPorcentagem": null,
            "PossePagamento": 3,
            "Viagem": false,
            "Entrega": false,
            "ReceberColetaOuEntrega": null,
            "CalcularRetorno": false
        },
        {
            "BandeiraCartaoImg": null,
            "objCartaoCredito": null,
            "TipoPagamentoID": 26,
            "TipoPagamentoDesc": "Transferência",
            "Ativo": false,
            "DependePrestador": false,
            "TaxaFixa": null,
            "TaxaPorcentagem": null,
            "PossePagamento": 3,
            "Viagem": false,
            "Entrega": false,
            "ReceberColetaOuEntrega": null,
            "CalcularRetorno": false
        },
        {
            "BandeiraCartaoImg": null,
            "objCartaoCredito": null,
            "TipoPagamentoID": 27,
            "TipoPagamentoDesc": "Maquina de Cartão (pagamento na coleta)",
            "Ativo": false,
            "DependePrestador": false,
            "TaxaFixa": null,
            "TaxaPorcentagem": null,
            "PossePagamento": 2,
            "Viagem": false,
            "Entrega": false,
            "ReceberColetaOuEntrega": null,
            "CalcularRetorno": true
        },
        {
            "BandeiraCartaoImg": null,
            "objCartaoCredito": null,
            "TipoPagamentoID": 29,
            "TipoPagamentoDesc": "Faturado (sem retorno)",
            "Ativo": false,
            "DependePrestador": false,
            "TaxaFixa": null,
            "TaxaPorcentagem": null,
            "PossePagamento": 3,
            "Viagem": false,
            "Entrega": false,
            "ReceberColetaOuEntrega": null,
            "CalcularRetorno": false
        },
        {
            "BandeiraCartaoImg": null,
            "objCartaoCredito": null,
            "TipoPagamentoID": 30,
            "TipoPagamentoDesc": "Faturado (com retorno)",
            "Ativo": false,
            "DependePrestador": false,
            "TaxaFixa": null,
            "TaxaPorcentagem": null,
            "PossePagamento": 3,
            "Viagem": false,
            "Entrega": false,
            "ReceberColetaOuEntrega": null,
            "CalcularRetorno": true
        }
    ]
}
```

Ex. de retorno com erro:
## Status: <font color="red">401</font> Unauthorized
```
{
    "error": {
        "code": 401,
        "message": "Não Autorizado: Acesso negado devido a credenciais inválidas."
    }
}
```

# **Consultar Forma de Pagamento por ServicoItem**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/PagamentoPorServicoItem?tipoPagamentoID={id}&servicoItemID={id}&valor={decimal}](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/PagamentoPorServicoItem)
Método: GET

## Parâmetros

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
tipoPagamentoID	|	Inteiro	|		|	Sim 	|	
servicoItemID	|	Inteiro	|		|	Não 	|	Se informado, só retorna os detalhes da forma de pagamento se ela estiver ativa para o servicoItem informado. Caso contrário, lista os detalhes se a forma de pagamento estiver aprovada para pelo menos um serviço.
valor	        |	Decimal	|	15,2	|	Não	|	Se informado, só lista a forma de pagamento Saldo em Carteira comportar o valor (i.e., se o valor do saldo for igual ou superior o valor informado).	

Ex. de consumo:

Header: 
```
GET /api/External/PagamentoPorServicoItem?tipoPagamentoID=4&servicoItemID=213&valor=10.23 HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic NCQhVnpMJnA0Wmo1OjVualBlJretc1QyYQ==
```

Ex. de retorno bem sucedido:

## Status: <font color="green">200</font> OK
```
{
    "TipoPagamento": {
        "RecargaAtiva": true,
        "TipoPagamentoID": 4,
        "TipoPagamentoDesc": "Maquina de Cartão",
        "Ativo": true,
        "DependePrestador": true,
        "TaxaFixa": 0.00,
        "TaxaPorcentagem": null,
        "PossePagamento": null,
        "Viagem": true,
        "Entrega": true,
        "ReceberColetaOuEntrega": "E",
        "CalcularRetorno": false
    }
}
```

Ex. de retorno com erro:
## Status: <font color="red">401</font> Unauthorized
```
{
    "error": {
        "code": 401,
        "message": "Não Autorizado: Acesso negado devido a credenciais inválidas."
    }
}
```

# **Consultar Forma de Pagamento por Serviço e Região**

URL: [https://webapiexterna-{NOMEAPP}.azurewebsites.net/api/External/PagamentoPorServicoERegiao?tipoPagamentoID={id}&servicoID={id}&regiaoID={id}&clienteID={id}](https://webapiexterna-NOMEAPP.azurewebsites.net/api/External/PagamentoPorServicoERegiao)
Método: GET
## Parâmetros

Propriedade	|	Tipo	|	Tamanho	|	Obrigatório	|	Descrição	
|-----------|:-----------|:-----------|:-----------|:-----------|									
tipoPagamentoID	|	Inteiro	|		|	Sim 	|	
servicoID   	|	Inteiro	|		|	Não 	|	Se informado, só retorna os detalhes da forma de pagamento se ela estiver ativa para o serviço informado. Caso contrário, lista os detalhes se a forma de pagamento estiver aprovada para pelo menos um serviço.
regiaoID    	|	Inteiro	|		|	Não 	|	Se informado, só retorna os detalhes da forma de pagamento se ela estiver ativa para a região informada. Caso contrário, lista os detalhes se a forma de pagamento estiver aprovada em pelo menos uma região.
clienteID    	|	Inteiro	|		|	Não 	|	Se informado, só retorna os detalhes da forma de pagamento se ela estiver disponível para o cliente informado. Caso contrário, lista os detalhes se a forma de pagamento estiver disponível para pelo menos um cliente.

Ex. de consumo:

Header: 
```
GET /api/External/PagamentoPorServicoERegiao?tipoPagamentoID=4&servicoID=1&regiaoID=1&clienteID=314 HTTP/1.1
Host: webapiexterna-cluber2.azurewebsites.net
Authorization: Basic NCQhVnpMJnA0Wmo1OjVualBlJretc1QyYQ==
```

Ex. de retorno bem sucedido:

## Status: <font color="green">200</font> OK
```
{
    "TipoPagamento": {
        "RecargaAtiva": true,
        "TipoPagamentoID": 4,
        "TipoPagamentoDesc": "Maquina de Cartão",
        "Ativo": true,
        "DependePrestador": true,
        "TaxaFixa": 0.00,
        "TaxaPorcentagem": null,
        "PossePagamento": null,
        "Viagem": true,
        "Entrega": true,
        "ReceberColetaOuEntrega": "E",
        "CalcularRetorno": false
    }
}
```

Ex. de retorno com erro:
## Status: <font color="red">401</font> Unauthorized
```
{
    "error": {
        "code": 401,
        "message": "Não Autorizado: Acesso negado devido a credenciais inválidas."
    }
}
```
	

# Referência

## StatusSolicitacaoID (Viagem)

|<font color="#25396C">**Código**</font>|<font color="#25396C">**Descrição**</font>
|-----------|:-----------|
|<font color="#25396C">**1**</font>   |Pedido criado
|<font color="#25396C">**2**</font>   |Aguardando Motorista
|<font color="#25396C">**3**</font>   |Em Viagem
|<font color="#25396C">**4**</font>   |Viagem Finalizada
|<font color="#25396C">**5**</font>   |Cancelado pelo Motorista
|<font color="#25396C">**6**</font>   |Cancelado pelo Cliente
|<font color="#25396C">**7**</font>   |Excedeu Tentativas
|<font color="#25396C">**8**</font>   |Excedeu Raio de atendimento
|<font color="#25396C">**9**</font>   |Cancelado pelo Administrador
|<font color="#25396C">**10**</font>  |Cancelado pelo Sistema

## StatusSolicitacaoID (Entregas)

|<font color="#25396C">**Código**</font>|<font color="#25396C">**Descrição**</font>
|-----------|:-----------|
|<font color="#25396C">**1**</font>   |Pedido Criado
|<font color="#25396C">**2**</font>   |Aguardando Coleta
|<font color="#25396C">**3**</font>   |Em Andamento
|<font color="#25396C">**4**</font>   |Solicitação Finalizada
|<font color="#25396C">**5**</font>   |Cancelado pelo Motorista
|<font color="#25396C">**6**</font>   |Cancelado pelo Cliente
|<font color="#25396C">**7**</font>   |Buscando Motorista
|<font color="#25396C">**8**</font>   |Procurando Motorista
|<font color="#25396C">**9**</font>   |Cancelado pelo Administrador
|<font color="#25396C">**10**</font>  |Cancelado pelo Sistema
|<font color="#25396C">**11**</font>  |Aguardando Confirmação
|<font color="#25396C">**12**</font>  |Aguardando Pagamento
|<font color="#25396C">**13**</font>  |Coleta Não Realizada
|<font color="#25396C">**14**</font>  |Entrega Não Realizada
|<font color="#25396C">**15**</font>  |Excluída


# Códigos de Erros da API

Códigos retornados em caso de erro, identificando o motivo do erro e suas respectivas mensagens.

|<font color="#25396C">**Código**</font>|<font color="#25396C">**Descrição do erro**</font>
|-----------|:-----------|
|<font color="#25396C">**100**</font> |ServicoItemID não pode ser nulo.
|<font color="#25396C">**101**</font> |ServicoItemID informado não foi encontrado no cadastro.
|<font color="#25396C">**102**</font> |enderecoOrigem não pode ser nulo.
|<font color="#25396C">**103**</font> |Não foi possivel recuperar as informações detalhadas com base no endereço de origem informado.
|<font color="#25396C">**104**</font> |Não foi possivel definir a latitude/longitude com base no endereço de origem informado.
|<font color="#25396C">**105**</font> |lstDestino não pode ser nulo.
|<font color="#25396C">**106**</font> |lstDestino deve possuir ao menos um endereço.
|<font color="#25396C">**107**</font> |Não foi possivel recuperar as informações detalhadas com base no endereço de destino informado.
|<font color="#25396C">**108**</font> |Não foi possivel definir a latitude/longitude com base no endereço de destino informado.
|<font color="#25396C">**110**</font> |TipoPagamentoID informado não foi encontrado no cadastro.
|<font color="#25396C">**111**</font> |TipoPagamentoID informado não pode ser 0 (zero) ou nulo.
|<font color="#25396C">**112**</font> |TipoPagamentoID informado não aceito pelo serviço.
|<font color="#25396C">**113**</font> |TipoPagamentoID informado não aceito por solicitação do tipo viagem.
|<font color="#25396C">**114**</font> |TipoPagamentoID informado não aceito em solicitações feitas via integração.
|<font color="#25396C">**115**</font> |TipoPagamentoID informado não aceito por solicitação do tipo entrega.
|<font color="#25396C">**120**</font> |ClienteID não pode ser nulo.
|<font color="#25396C">**121**</font> |ClienteID informado não foi encontrado no cadastro.
|<font color="#25396C">**122**</font> |ClienteID informado não está vinculado à empresa.
|<font color="#25396C">**123**</font> |ClienteID informado é diferente do cadastro de integração.
|<font color="#25396C">**124**</font> |ServicoItemID informado é do tipo conveniado, e não está vinculado ao cliente / empresa.
|<font color="#25396C">**125**</font> |ServicoItemID informado deve ser do tipo viagem.
|<font color="#25396C">**126**</font> |ServicoItemID informado deve ser do tipo entrega.
|<font color="#25396C">**130**</font> |lstMercadoria - ServicoItemID exige pelo menos uma mercadoria informada em cada endereço de destino.
|<font color="#25396C">**131**</font> |lstMercadoria - ServicoItemID exige que sejam informadas as medidas (Altura, Largura e Comprimento) das mercadorias.
|<font color="#25396C">**132**</font> |lstMercadoria - ServicoItemID exige que a Quantidade seja informada (não pode ser 0 (zero) ou nulo).
|<font color="#25396C">**133**</font> |lstMercadoria - ServicoItemID exige que o Valor seja informado (não pode ser 0 (zero) ou nulo).
|<font color="#25396C">**134**</font> |lstMercadoria - ServicoItemID exige que CategoriaMercadoriaID seja informado (não pode ser 0 (zero) ou nulo).
|<font color="#25396C">**135**</font> |lstMercadoria - CategoriaMercadoriaID informado não foi encontrado no cadastro.
|<font color="#25396C">**136**</font> |lstMercadoria - Descricao deve ser informado e possuir 3 (três) ou mais caracteres.
|<font color="#25396C">**137**</font> |lstMercadoria - ServicoItemID exige que o Peso seja informado (não pode ser 0 (zero) ou nulo).
|<font color="#25396C">**140**</font> |Servico não disponível. Verifique se os parâmetros e as configurações atendem aos requisitos da solicitação.
|<font color="#25396C">**199**</font> |Model ausente ou inválido. Verifique o layout do json de request, e se o Content-Length informado no header está correto.
|<font color="#25396C">**200**</font> |Ocorreu um erro no processamento da requisição. ID do log: 
