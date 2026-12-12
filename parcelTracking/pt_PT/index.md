---
layout: default
title: Plugin de Acompanhamento de Encomendas - Documentação
lang: pt_PT
pluginId: parcelTracking
---

# Apresentação

Este plugin permite-lhe acompanhar as suas encomendas provenientes das principais transportadoras francesas e internacionais (La Poste, Mondial Relay, Relais Colis, Colis Privé, Aliexpress, Shein, Amazon, eBay, FedEx, UPS, ...) através da sua conta [**17Track**](https://www.17track.net/).

A conta gratuita do 17Track permite acompanhar até **40 encomendas ao mesmo tempo**, sem limite mensal: cada encomenda arquivada liberta um espaço. O plugin arquiva automaticamente as encomendas 15 dias após a sua entrega.

Algumas transportadoras (Mondial Relay, Colis Privé, ...) solicitam um **código postal** para disponibilizar o acompanhamento, informação que a conta 17Track não permite transmitir. Para estas transportadoras, o plugin pode utilizar, em complemento, a API da [**Ship24**](https://www.ship24.com) (opcional, oferta gratuita de 10 encomendas por mês).

> **Dica**
>
> A **versão mínima do Jeedom** necessária para o bom funcionamento do plugin é a **versão 4.4**
> O plugin já é compatível com a **versão 4.6** do Jeedom, bem como com as **versões Debian 12**

# Instalação

O plugin instala-se como qualquer outro plugin no Jeedom, através do Market.

# Configuração

## Definições do 17track

1. Crie uma conta gratuita em [www.17track.net](https://www.17track.net/) ou utilize a sua conta já existente
2. Na página de configuração do plugin, introduza o **e-mail** e a **palavra-passe** da sua conta 17Track
3. Clique no botão **Verificar**: o plugin testa a ligação e apresenta o número de encomendas em acompanhamento na sua conta (máximo de 40)
4. A **lista de transportadoras** provém diretamente do 17Track. É atualizada diariamente durante a execução da tarefa cron diária, e pode atualizá-la a qualquer momento através do botão específico

## Parâmetros Ship24 (opcional)

O Ship24 é utilizado apenas para as transportadoras que exigem um código postal (Mondial Relay, Colis Privé, etc.). Todas as outras encomendas continuam a ser acompanhadas através do 17Track.

1. Crie uma conta gratuita em [www.ship24.com](https://www.ship24.com) e ative a oferta gratuita no separador **Tracking API** (10 encomendas por mês, API incluída)
2. Copie a sua chave API a partir do seu [painel de controlo Ship24](https://dashboard.ship24.com/) e cole-a na configuração do plugin
3. Clique no botão **Verificar**: o plugin testa a chave e apresenta o número de encomendas Ship24 utilizadas este mês
4. A **lista de transportadoras Ship24** é carregada automaticamente ao guardar a configuração e, em seguida, atualizada diariamente. O plugin associa automaticamente as transportadoras 17Track a essa lista. Pode atualizá-la a qualquer momento através do botão específico

> **Dica**
>
> Apenas a criação de um registo de envio consome a quota da Ship24: as atualizações subsequentes são gratuitas. Quando a quota mensal for atingida, as novas encomendas são automaticamente rastreadas através do 17Track (sem código postal, o rastreio poderá ficar incompleto).

## Parâmetros opcionais do plugin

- **Objeto pai por predefinição**: adição automática do objeto especificado aquando da criação de novas encomendas
- **Período de retenção do equipamento após a entrega (em dias)**: eliminação automática do equipamento X dias após a sua entrega

## Definições das notificações

Preencha estes parâmetros se pretender ser informado sempre que houver um novo acontecimento relacionado com as suas encomendas.

- As duas primeiras linhas dizem respeito ao envio de notificações através de um comando de ação do tipo mensagem

Opção: pode personalizar a mensagem utilizando as seguintes etiquetas: `#name#`, `#trackingId#`, `#carrier#`, `#status#`, `#lastState#`, `#date#`, `#time#`, `#location#` e `#url#`

Pode testar o bom funcionamento enviando uma notificação de teste
- As duas últimas linhas dizem respeito ao envio de notificações através de um cenário

Pode utilizar as seguintes etiquetas: `#name#`, `#object#`, `#trackingId#`, `#carrier#`, `#status#`, `#lastState#`, `#date#`, `#time#`, `#location#` e `#url#`

Funcionam da seguinte forma: `nomedotag=#name#`, em que «nomedotag» é o nome da etiqueta e «#name#» é o valor da etiqueta

## Parâmetros do widget

4 opções possíveis:

- Sem widgets (receberá apenas as notificações)
- Um widget por encomenda
- Um widget único para todas as encomendas
- Um widget por encomenda + o widget único

Não se esqueça de **guardar** a configuração.

![Configuração do parcelTracking](../images/config_parcelTracking.png)

> **Dica**
>
> Para facilitar um pedido de assistência remota, recomenda-se definir os registos no **modo de depuração**.

# Utilização

1. Inicie o plugin que se encontra na categoria **Organização** do menu **Plugins**
2. Adicione um dispositivo, tal como qualquer outro equipamento no Jeedom, ou diretamente a partir dos widgets (ícone <img src="../images/plus-solid.svg" class="inline-img" width="15" height="15">)
3. Indique o nome da sua encomenda, o número de rastreio e, se souber, a empresa de transporte. Para encontrar a empresa de transporte, introduza pelo menos 2 caracteres no campo de pesquisa: será apresentada a lista das empresas de transporte correspondentes (um alfinete indica as empresas de transporte que exigem um parâmetro adicional)
4. Se a transportadora solicitar um código postal e estiver indicada uma chave Ship24, o campo **Código postal** aparece: introduza o código postal do destinatário
5. Antes do registo, a linha **Acompanhamento** indica-lhe através de que serviço a encomenda será acompanhada (17Track ou Ship24) e, no caso do Ship24, o número de encomendas já utilizadas este mês
6. Guarde e, em seguida, inicie um **registo** para que a encomenda seja registada e certifique-se de que esta ação foi bem-sucedida (notificação verde). A linha **Fonte atual** indica, em seguida, o serviço que está efetivamente a acompanhar a encomenda

> **Dica**
>
> Se a transportadora solicitar um parâmetro diferente do código postal (últimos 4 dígitos do número de telefone, data de envio, etc.), ou se não for introduzida nenhuma chave Ship24, é exibido um aviso: a encomenda é rastreada através do 17Track e o rastreio poderá não ser bem-sucedido.

> **Dica**
>
> Se, após o primeiro registo **bem-sucedido**, precisar de alterar a transportadora, pode fazê-lo através do botão de atualização. Se adicionar ou alterar o código postal, basta reiniciar um **registo**: a encomenda passará para o Ship24. Atenção: por vezes, após uma atualização, as informações de acompanhamento podem não aparecer imediatamente. Aguarde 1 a 2 horas. Passado esse tempo, é preferível eliminar a encomenda e recriá-la **com todos os parâmetros atualizados desde o primeiro registo**

![Eqt parcelTracking](../images/eqt_parcelTracking.png)

# Comandos

Existem atualmente vários comandos, que são descritos abaixo.

> **Dica**
>
> Se o comando devolver «indisponível», significa que a informação correspondente não consta do acompanhamento da encomenda.

## Informações

| Comando | Descrição |
|---|---|
| **Estado da encomenda** | estado da encomenda: NotFound (não encontrado), InfoReceived (recebido), InTransit (em trânsito), OutForDelivery (em entrega), AvailableForPickup (disponível para levantamento), DeliveryFailure (falha na entrega), Delivered (entregue), Exception, Expired (caducado) |
| **Transportadora** | nome da transportadora principal |
| **Origem** | país de origem da encomenda |
| **Destino** | país de destino da encomenda |
| **Estados** | lista de todas as etapas da entrega |
| **Último evento** | data e hora do último evento enviado pela transportadora. Utilizado para o envio de notificações |
| **Último estado** | último estado enviado pela transportadora. Utilizado para o envio de notificações |
| **Data de entrega** | disponível apenas quando a encomenda tiver sido entregue |
| **Fonte de rastreio** | serviço que rastreia a encomenda: 17track ou ship24 |

> **Dica**
>
> Os estados **InfoReceived** e **OutForDelivery** só são fornecidos para as encomendas rastreadas através do Ship24. A conta 17Track não transmite estas etapas.

## Ação

| Comando | Descrição |
|---|---|
| **Atualizar** | atualiza todas as informações da encomenda |

# Painel de controlo

O plugin inclui 2 widgets personalizados que permitem visualizar todas as informações relativas às encomendas. Pode escolher entre:

- um widget por encomenda: transportadora, percurso, datas de envio e entrega, etapas e progresso, último acontecimento e histórico completo

![widget](../images/widget.png)

- um widget único para todas as encomendas, com filtros por estado (em curso, a levantar, com incidentes, entregues)

![widget global](../images/widget_global.png)

- os widgets acima em paralelo

Em cada widget, o logótipo do serviço de acompanhamento (17Track ou Ship24) abre diretamente o respetivo painel de controlo. No widget único, este logótipo também é apresentado em cada encomenda.

Em qualquer caso, tem a possibilidade de eliminar os pacotes (ícone <img src="../images/trash-solid.svg" class="inline-img" width="15" height="15">) ou de adicionar um novo (ícone <img src="../images/plus-solid.svg" class="inline-img" width="15" height="15">) diretamente a partir dos widgets.

> **Atenção**
>
> O widget único está visível na página de equipamentos do plugin. Não deve, em caso algum, ser eliminado. Se for eliminado por engano, basta forçar uma reinstalação do plugin (sem perda de dados) e este será recriado.

# Atualização

## Automático

- As informações sobre as encomendas são atualizadas **a cada 10 minutos**
- Uma tarefa CRON diária arquiva as encomendas entregues nos últimos 15 dias (17Track e Ship24), elimina as encomendas de acordo com o período de retenção configurado e atualiza as listas de transportadoras e os contadores do 17Track e do Ship24

## Manual

Pode utilizar a qualquer momento o comando **Atualizar** para atualizar as informações das encomendas.

# Plano de desenvolvimento e suporte

Este plugin irá evoluir ao longo do tempo, de acordo com os vossos pedidos e com as possibilidades das APIs 17Track e Ship24.

> **Dica**
>
> Pode enviar o seu pedido de melhoria criando uma issue de «melhoria» no [GitHub](https://github.com/Xav-74/parcelTracking/issues/new).
> Não hesite também em vir trocar ideias sobre este plugin na Comunidade Jeedom!

Em caso de avaria, pode criar diretamente um tópico na Comunidade a partir da página principal do plugin. As informações úteis do Jeedom e do plugin são adicionadas automaticamente. Não hesite também em copiar os registos do parcelTracking (modo de depuração) para uma resolução mais rápida!

![Comunidade](../images/community.png)
