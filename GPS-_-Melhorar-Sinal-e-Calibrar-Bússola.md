- [**Como melhorar o sinal de GPS e calibrar a bússola do smartphone**](#como-melhorar-o-sinal-de-gps-e-calibrar-a-bússola-do-smartphone)
  * [**Melhorar sinal GPS - Alta Precisão**](#melhorar-sinal-gps---alta-precisão)
  * [**Calibrar a Bússola**](#calibrar-a-bússola)
    + [**Calibrar bússola pelo App do Prestador**](#calibrar-bússola-pelo-app-do-prestador)
- [**Permissão para o app acessar o local do dispositivo**](#permissão-para-o-app-acessar-o-local-do-dispositivo)

# **Como melhorar o sinal de GPS e calibrar a bússola do smartphone**

Depois de um tempo de uso das funcionalidades no smartphone, o sinal do GPS pode apresentar falhas e a bússola apontar para direções incorretas. Isso faz com que a rota registrada no mapa, fique incorreta e sem precisão. Veja exemplo abaixo:

<img src="./.attachments/image-6656b563-e241-4f06-928f-5da2b8a5747e.png">

Infelizmente, esse tipo de situação, ocorre por **falha no GPS** do prestador, e **não por um problema no sistema**. 
A falha ocorre entre a comunicação do GPS com o "satélite" e as torres, na hora de identificar a geolocalização.
Essa falha, torna a geolocalização sem precisão. O **sistema apenas registra essas localizações** (que foram geradas e recebidas pelo GPS) e monta a rota no mapa.

Uma maneira de minimizar esse tipo de situação, e as vezes até corrigir o problema, é realizar os procedimentos explicados abaixo, no GPS e Bússola do smartfone.

- **Atenção: esses passos não garantem que a situação será resolvida 100%, pois além disso existem outros fatores que podem interferir nesse processo, como por exemplo: Memória de processamento no celular, Tempo Nublado (nuvens espessas), túneis, distância e prédios entre as torres de comunicação, internet, etc ...**


## **Melhorar sinal GPS - Alta Precisão**

Para melhorar o sinal e precisão do GPS, vá até "Configurações > Localização" e verifique se o aparelho já está usando a função “Alta Precisão”. Caso não, é só ativá-la. 
Os textos e termos no exemplo abaixo, podem ser diferentes em cada celular.
Este recurso, apesar de consumir um pouco mais de bateria, utiliza diversas redes disponíveis para obter o melhor sinal possível.

<img src="./.attachments/image-9b78717d-3f22-4417-93d5-9f6f37bad327.png" width="350">


## **Calibrar a Bússola**

Para calibrar a bússola, abra o aplicativo "Google Maps" no seu smartphone. No centro do app, terá um pequeno ponto azul indicando sua atual localização (veja imagema abaixo). Toque nesse ponto.
Os textos e termos no exemplo abaixo, podem ser diferentes em cada celular. 

<img src="./.attachments/image-d4aece10-7bf9-4558-bd08-f931c4dba839.png" width="350">

Após clicar nesse ícone (ponto azul), toque em “Calibrar bússola”, como indica a imagem abaixo.

<img src="./.attachments/image-79fd7784-ccf5-420d-9731-dfe9e735eba2.png" width="350">


Será apresentado uma animação, mostrando exatamente movimento que deve ser feito para calibrar a bússola. Execute esse procedimento, e após finalizar, irá aparecer um novo status “alta”, em "verde" no nível de precisão da bússola.

<img src="./.attachments/image-28d4cd02-5e14-4f97-a692-b16dd6bf8c1d.png" width="650">

Após isso, os apps, deverão voltar a funcionar melhor e com mais precisão, e com isso registrar uma melhor rota.

### **Calibrar bússola pelo App do Prestador**

Além da maneira explicada acima, também é possível calibrar a bússola do GPS através do app do prestador.
Para isso, dentro do app do prestador, clique no menu "Configurações", depois nas opções finais será apresentado a parte de "Suporte", clique em "Calibrar GPS".

- **Atenção:** Apesar do nome ser "Calibrar GPS" para facilitar o entendimento, esse recurso trata-se de uma calibragem da Bússola do aparelho. 
Infelizmente, nem todos os aparelhos possuem a bússola magnética, que é a responsável por essa função (calibragem). 
**Se o aparelho não tiver essa bússola, a opção "Calibrar GPS" NÃO estará disponível** nas configurações do app, pois o app realiza essa verificação antes de apresentar a opção ao prestador.

<img src="./.attachments/image-96e8820d-044e-4645-aec8-173a5c232f7a.png" width="250">

- Após isso, bastar seguir as orientações apresentadas na tela, e verificar se a mensagem "Precisão do GPS" é alterada para "Alta". Veja imagem abaixo:

<img src="./.attachments/image-332ebfe6-b64f-4ef8-a9b4-7871eba95966.png" width="250">

- Talvez seja necessário repetir o processo algumas vezes, para melhorar a precisão da bussola do GPS.

# **Permissão para o app acessar o local do dispositivo**

***Leia mais informações no tópico: [Permissão para o app acessar o local do dispositivo](https://github.com/devbasetecnologia/devservicos/wiki/Permissão-para-o-app-acessar-o-local-do-dispositivo).***

Nas versões mais recentes do android, ao acessar o app (cliente E prestador) pela primeira vez, o celular solicita a permissao de utilizar a localização do dispositivo (ativar o GPS). 

Normalmente a pergunta é: **"Pemitir que este app acesse o local deste dispositivo?"**.
O usuário pode escolher entre essas opções: 
- **"Permitir o tempo todo"**, ou; 
- "Permitir durante o uso do app (ou apenas quando o app estiver aberto)". 
- Além da opção "Negar". 

*(veja imagem de exemplo abaixo, pode ser diferente em outros celulares)*.

<img src="./.attachments/image-943a9145-e2ee-40d4-bd10-9b320f80de09.png" width="350">

Para que o app funcione corretamente, o prestador (principalmente) precisa escolher a opção **"PERMITIR O TEMPO TODO"**. 
Atenção: Não marque a opção "apenas durante o uso" e muito menos a opção "negar".

Caso não lembre qual opção foi escolhida, ou queira confirmar, é possível verificar se a permissão está correta, porém, o menu de cada celular pode ser diferente. 
Segue um exemplo do caminho para fazer essa verificação:
**No Android acesse: => Configurações -> Aplicativos -> {*Nome do app do prestador*} -> Permissões -> "Local"**

<img src="./.attachments/image-4face85e-f43e-4f74-92eb-900e11b91151.png" width="250">

**Atenção:** Lembrando que cada celular pode ser diferente, e algumas versões podem não apresentar essas opções.


