# 1 · Contexto e qualidade

Antes de comparar soluções, é preciso saber que problema se quer resolver. Este documento delimita o backend da Loja Aurora e define os cenários de qualidade que servirão de critério para as decisões das partes 2 a 7.

Os dados sobre a Loja Aurora e os incidentes vêm do enunciado. As metas, os prazos e os volumes de teste são propostos neste trabalho e podem ser revistos quando houver medições reais.

## 1. Contexto

**Problema:** uma aplicação única atende o site, o aplicativo e um marketplace parceiro. No último ano, ela esteve envolvida em seis incidentes, que afetaram vendas, estoque e atendimento.

**Dimensão:** a loja vende utilidades domésticas e pequenos eletrônicos. O catálogo tem 40 mil itens, e a média é de 3 mil pedidos por dia. Na última Black Friday foram 28 mil pedidos no dia, com pico de 120 pedidos por minuto.

**Objetivo:** substituir a aplicação única por uma nova arquitetura de backend que proteja os atributos de qualidade afetados pelos incidentes.

### Diagrama de contexto

```mermaid
flowchart LR
  subgraph USO["Pessoas e canais"]
    direction TB
    CLI["<b>Cliente</b><br/>site e aplicativo"]
    ATE["<b>Atendimento</b><br/>suporte ao cliente"]
    LOG["<b>Operação logística</b><br/>centro de distribuição"]
    MKT["<b>Marketplace parceiro</b><br/>canal de venda externo"]
  end

  B["<b>Backend da Loja Aurora</b><br/><br/>catálogo<br/>carrinho<br/>pedidos<br/>pagamentos<br/>estoque<br/>entrega<br/>nota fiscal<br/>notificações"]

  subgraph EXT["Sistemas externos"]
    direction TB
    PAG["<b>Provedor de pagamento</b><br/>guarda os dados de pagamento"]
    TRA["<b>Transportadora</b><br/>leva o pedido ao cliente"]
    NF["<b>Emissor de nota fiscal</b><br/>emite o documento fiscal"]
  end

  CLI -->|consulta e compra| B
  ATE -->|consulta pedidos| B
  LOG -->|separa e despacha| B
  MKT -->|envia pedidos| B
  B -->|solicita autorização| PAG
  B -->|solicita entrega| TRA
  B -->|solicita emissão| NF

  classDef pessoa fill:#DBEAFE,stroke:#2563EB,stroke-width:1.5px,color:#1E3A8A
  classDef sistema fill:#1E3A8A,stroke:#172554,stroke-width:2px,color:#FFFFFF
  classDef externo fill:#F1F5F9,stroke:#64748B,stroke-width:1.5px,stroke-dasharray:5 3,color:#1E293B
  class CLI,ATE,LOG,MKT pessoa
  class B sistema
  class PAG,TRA,NF externo
  style USO fill:transparent,stroke:#93C5FD
  style EXT fill:transparent,stroke:#94A3B8
```

*Figura 1 — Contexto do backend da Loja Aurora.*

**Leitura textual da figura:** à esquerda, em azul-claro, estão as pessoas e os canais que usam o backend: cliente, atendimento, operação logística e marketplace parceiro. No centro está o backend, com as oito capacidades em escopo. À direita, com borda tracejada, estão os sistemas externos dos quais ele depende e que a Loja Aurora não controla: provedor de pagamento, transportadora e emissor de nota fiscal.

### Escopo

- **Incluído:** catálogo, carrinho, pedidos, pagamentos, estoque, entrega, nota fiscal e notificações.
- **Fora:** recomendação de produtos, marketing e contabilidade.
- **Limite da entrega:** o sistema cota o frete, solicita a entrega, registra o despacho e envia o código de rastreio ao cliente. O transporte depois do despacho é executado pela transportadora e fica fora do sistema.

### Restrições

- A equipe tem três times de cinco pessoas e nenhum time dedicado a infraestrutura.
- Os dados pessoais do cliente seguem a LGPD.
- Os dados do meio de pagamento ficam somente no provedor de pagamento.

## 2. Atributos de qualidade trabalhados

Um atributo de qualidade descreve como o sistema se comporta, além do que ele faz. Cada cenário deste documento protege pelo menos um deles. A pergunta de projeto vem da [referência de atributos de qualidade](https://marco-mendes.github.io/arquitetura-software/referencia/atributos-de-qualidade/) do curso. Os atributos marcados com ¹ vêm da tabela de incidentes do enunciado e não constam dessa referência; suas perguntas foram escritas para este trabalho.

| Atributo de qualidade | Pergunta de projeto | Problema na Loja Aurora | Cenário |
|---|---|---|---|
| Consistência do estoque ¹ | O sistema vende somente o que existe em estoque? | 312 pedidos cancelados por falta de produto | 3.1 Estoque |
| Desempenho | A resposta chega no tempo necessário sob carga conhecida? | Página de produto lenta na Black Friday | 3.2 Pico |
| Interoperabilidade | Sistemas distintos trocam informações com significado preservado? | Aplicativo antigo deixou de exibir pedidos | 3.3 Contrato |
| Modificabilidade | Uma mudança pode ser localizada e implantada com risco controlado? | Aplicação única, em que uma mudança pode atingir todas as capacidades | 3.4.1 Incluir uma transportadora |
| Disponibilidade | A capacidade permanece utilizável diante de uma falha? | Compra parada durante a queda da transportadora | 3.2 Pico, 3.4.2 Queda de uma transportadora e 3.5 Provedor de pagamento |
| Efeito único ¹ | Repetir a mesma operação produz um só resultado? | Clique duplo gerou dois pedidos e duas autorizações | 3.6 Clique duplo |
| Operabilidade (rastreabilidade) | A equipe consegue compreender e controlar o sistema em execução? | Dois dias para achar onde um pedido falhou | 3.7 Rastreabilidade |

A **segurança** aparece nesta parte como restrição (LGPD e dados de pagamento somente no provedor) e será detalhada na parte 5. A **testabilidade** aparece na linha "Coleta" de cada cenário, que diz como a medida será verificada.

## 3. Cenários de qualidade

Os cenários 3.1, 3.2, 3.3 e 3.4.1 são os pedidos para esta parte, em ordem de prioridade conforme o impacto nas vendas. Os demais cobrem os outros incidentes do enunciado e a dependência do provedor de pagamento.

| Cenário | Origem |
|---|---|
| 3.1 Estoque | Incidente: itens já vendidos exibidos no site e 312 pedidos cancelados |
| 3.2 Pico | Incidente: página de produto lenta na Black Friday |
| 3.3 Contrato | Incidente: aplicativo antigo deixou de exibir pedidos |
| 3.4.1 Modificabilidade: incluir uma transportadora | Pedido do enunciado, sem incidente direto |
| 3.4.2 Disponibilidade: queda de uma transportadora | Incidente: compra parada por 40 minutos |
| 3.5 Falha do provedor de pagamento | Dependência externa identificada neste trabalho |
| 3.6 Clique duplo | Incidente: dois pedidos e duas autorizações |
| 3.7 Rastreabilidade | Incidente: dois dias para localizar uma falha |

Todos seguem a mesma leitura: o problema, o cenário com a medida, a ideia de organização, quando ela ajuda e qual é o seu limite. As ideias são candidatas, e não decisões: a escolha será feita nas partes seguintes, comparando alternativas pela medida do cenário.

### 3.1 Estoque

**Atributo de qualidade:** consistência do estoque.

**Problema:** o site exibiu itens já vendidos, e 312 pedidos foram cancelados por falta de produto. Verificar o saldo e só depois gerar o pedido deixa um intervalo em que duas pessoas compram a mesma unidade.

**Cenário:**

| Campo | Conteúdo |
|---|---|
| Fonte | 50 clientes |
| Estímulo | Finalizam ao mesmo tempo a compra da última unidade de um item |
| Ambiente | Pico de vendas |
| Artefato | Estoque e pedidos |
| Resposta | Um cliente obtém a reserva e tem o pedido registrado; os demais são avisados da indisponibilidade antes da cobrança |
| Medida | 0 vendas acima do saldo em 1.000 tentativas concorrentes |
| Coleta | Teste automatizado de concorrência que compara as unidades reservadas com o saldo inicial |

**Ideia de organização:** reservar a unidade no momento em que o cliente finaliza a compra, em uma única operação. A reserva e o registro do pedido acontecem dentro da Loja Aurora, antes da chamada ao provedor de pagamento.

**Quando ajuda:** várias pessoas disputam as últimas unidades, ou o provedor de pagamento demora a responder. O cliente sabe se conseguiu o produto antes de ser cobrado.

**Limite e tensão:** a unidade fica presa por até 60 minutos após uma recusa e, na falha do provedor, até o pagamento, o cancelamento ou a decisão da equipe.

Os estados do pedido e as regras do pagamento estão na seção 5.1.

### 3.2 Pico

**Atributo de qualidade:** desempenho e disponibilidade.

**Problema:** a página de produto ficou lenta na Black Friday porque busca, carrinho e pedido disputavam o mesmo banco.

**Cenário:**

| Campo | Conteúdo |
|---|---|
| Fonte | Clientes no site e no aplicativo |
| Estímulo | 120 pedidos por minuto, com buscas e carrinhos simultâneos |
| Ambiente | Pico de Black Friday |
| Artefato | Catálogo, carrinho e pedidos |
| Resposta | A capacidade aumenta conforme a demanda, a página de produto abre e os pedidos são registrados |
| Medida | 95% das páginas de produto respondem em até 500 ms e pelo menos 99,5% dos pedidos são registrados sem erro, durante 30 minutos |
| Coleta | Teste de carga com busca, carrinho e pedido simultâneos |

**Ideia de organização:** dividir a carga e aumentar a capacidade somente onde e quando for preciso.

- **Bancos separados:** catálogo, carrinho, estoque e pedidos têm bancos próprios, para que o excesso de buscas não atrase as reservas nem o registro de pedidos.
- **Cache:** as descrições e as buscas mais frequentes são entregues sem consultar o banco.
- **Escala horizontal na nuvem:** réplicas das partes mais exigidas são acrescentadas no pico e retiradas depois. É a opção principal, porque também mantém o sistema no ar se uma réplica falhar.
- **Escala vertical:** os recursos de uma mesma réplica são aumentados. É complementar, porque tem um limite e não protege contra a falha dessa réplica.

**Quando ajuda:** a carga varia muito. Em datas conhecidas, como a Black Friday, a capacidade é aumentada antes do pico, porque novas réplicas levam um tempo para ficar prontas; o ajuste automático cobre a variação.

**Limite e tensão:** acrescentar réplicas da aplicação sem separar os bancos só aumentaria a disputa. A escala reduz a capacidade ociosa, mas torna o custo variável. Bancos separados exigem mais operação de uma equipe sem time dedicado a infraestrutura e impedem uma transação única entre carrinho, pedido e estoque.

A escala de cada banco e as regras do cache estão na seção 5.2.

### 3.3 Contrato

**Atributo de qualidade:** interoperabilidade (evolução de contrato).

**Problema:** um campo mudou de nome no backend, e a versão antiga do aplicativo deixou de exibir os pedidos. Três causas se somaram: o aplicativo dependia diretamente do formato do backend, a loja não consegue atualizar os aplicativos já instalados e nada verificou o contrato antes da publicação.

**Quem depende do contrato:** a loja tem um controle diferente sobre cada consumidor.

| Consumidor | Quem controla a atualização | Risco em uma mudança |
|---|---|---|
| Site | A loja | Baixo: todos recebem a versão nova |
| Aplicativo | O cliente, que decide quando atualizar | Alto: versões antigas continuam em uso |
| Marketplace parceiro | Outra empresa, com código e prazos próprios | Mais alto: a loja pode deixar de receber os pedidos dele |

Por isso, a loja não pode contar com a atualização de todos ao mesmo tempo. O contrato precisa ser estável nos dados que entrega e nos pedidos que recebe.

**Cenário:**

| Campo | Conteúdo |
|---|---|
| Fonte | Time da Loja Aurora que mantém a API de Pedidos |
| Estímulo | Muda o formato dos dados de pedidos no backend |
| Ambiente | Evolução do sistema, com versões antigas e novas em uso |
| Artefato | Contrato de pedidos com o site, o aplicativo e o marketplace |
| Resposta | Os consumidores que não foram atualizados continuam exibindo e enviando pedidos; uma mudança que os quebraria é bloqueada antes da produção |
| Medida | 0 pedidos deixam de ser exibidos ou aceitos por causa da mudança, em todas as versões em uso |
| Coleta | Teste de contrato a cada publicação, para cada versão em uso; para conferir a proteção, um campo é renomeado de propósito, e a publicação deve ser recusada |

**Ideia de organização:** adaptar a mudança do lado da loja, em uma camada entre o backend e cada consumidor. O site e o aplicativo têm um BFF (*backend for frontend*) cada um, e o marketplace usa uma API de parceiros. A camada traduz o formato do backend para o formato que o consumidor conhece, e o contrário nos pedidos recebidos.

**Quando ajuda:** a informação existe nos dois formatos, e só o nome ou a organização dela mudou. O consumidor nem percebe a mudança, e a loja corrige uma falha sem esperar que alguém atualize o aplicativo.

**Limite e tensão:** a camada não elimina o problema sozinha: se o backend mudar e ela não for adaptada, ela também falha, e por isso o teste de contrato é necessário. A tradução também é impossível quando o contrato novo exige um dado que não existia no anterior. Além disso, cada camada é mais um componente para três times manterem.

As regras de proteção, transição e desligamento estão na seção 5.3.

### 3.4 Transportadora: modificabilidade e disponibilidade

**Problema:** a loja depende de sistemas que não controla, e isso aparece de duas formas. Cada transportadora tem uma API diferente, e incluir uma nova pode obrigar a alterar a finalização, os pedidos, a nota fiscal e as notificações. Além disso, uma transportadora pode cair: a compra já parou por 40 minutos por esse motivo.

**Ideia de organização:** deixar os detalhes de cada transportadora em um adaptador, dentro da capacidade de entrega. O adaptador traduz a API dela para um formato único da loja. A finalização recebe uma lista de opções nesse formato, e o cliente escolhe por preço, prazo e modalidade.

Essa organização é a base dos dois cenários a seguir. O formato único e as regras de entrega estão na seção 5.4.

#### 3.4.1 Modificabilidade: incluir uma transportadora

**Atributo de qualidade:** modificabilidade.

**Por que esta mudança:** a loja tende a incluir transportadoras mais vezes do que troca de provedor de pagamento, porque preço, prazo e região atendida variam entre elas.

**Cenário:**

| Campo | Conteúdo |
|---|---|
| Fonte | Operação logística |
| Estímulo | Pede a inclusão de mais uma transportadora entre as opções de entrega |
| Ambiente | Evolução do sistema, com a loja em operação |
| Artefato | Entrega |
| Resposta | A nova transportadora aparece como opção na finalização, sem alterar as outras capacidades e sem interromper a compra |
| Medida | 1 das 8 capacidades alterada (entrega); no máximo 2 sprints de duas semanas até a produção; 0 minutos de interrupção da compra |
| Coleta | Lista de módulos alterados no repositório, datas de início e de implantação e monitoramento da compra durante a mudança |

**Quando ajuda:** a nova transportadora faz o mesmo tipo de entrega que as atuais. Incluí-la passa a ser acrescentar um adaptador, e as outras partes não percebem a mudança.

**Limite e tensão:** um tipo novo de entrega, como a retirada em um ponto de coleta da transportadora, muda o formato único e atinge também a finalização e as notificações. Além disso, cada parceira exige um adaptador para construir, testar e manter.

#### 3.4.2 Disponibilidade: queda de uma transportadora

**Atributo de qualidade:** disponibilidade.

**O que se acrescenta à ideia:** a finalização mostra somente as transportadoras que responderem. Se não sobrar nenhuma opção, a loja consulta a cópia da tabela de cada transportadora que falhou, com os preços e as regiões atendidas. A entrega é solicitada depois da compra.

**Cenário:**

| Campo | Conteúdo |
|---|---|
| Fonte | Transportadora |
| Estímulo | Fica fora do ar por 40 minutos |
| Ambiente | Operação normal, com clientes finalizando compras |
| Artefato | Pedidos e entrega |
| Resposta | O cliente vê somente as opções de entrega que pode contratar e finaliza a compra; a entrega é solicitada quando a transportadora escolhida estiver disponível |
| Medida | 0 compras impedidas pela falha; 100% das entregas pendentes solicitadas em até 30 minutos após o retorno; 100% dos pedidos despachados com código de rastreio enviado ao cliente |
| Coleta | Teste com as transportadoras simuladas fora do ar, uma e depois todas, que compara pedidos confirmados, entregas solicitadas e códigos de rastreio enviados |

**Quando ajuda:** uma ou todas as transportadoras ficam indisponíveis durante a finalização. Ter várias reduz o efeito de uma queda, e a tabela mantém a venda se todas caírem.

**Limite e tensão:** vender com a API fora do ar significa confiar na tabela. Se ela estiver desatualizada, a margem de lucro pode diminuir ou a entrega pode ser recusada, com risco de cancelar o pedido. O prazo mostrado é apenas estimado.

### 3.5 Falha do provedor de pagamento

**Atributo de qualidade:** disponibilidade.

**Problema:** a finalização depende de um sistema externo, que pode ficar fora do ar justamente no pico de vendas.

**Cenário:**

| Campo | Conteúdo |
|---|---|
| Fonte | Provedor de pagamento |
| Estímulo | Fica fora do ar por 40 minutos |
| Ambiente | Pico de vendas, com clientes finalizando compras |
| Artefato | Pedidos, pagamentos e estoque |
| Resposta | O pedido é registrado com a unidade reservada; o cliente é avisado e pode cancelar; a cobrança é repetida automaticamente |
| Medida | 0 pedidos perdidos; 0 autorizações duplicadas; 100% das cobranças pendentes repetidas em até 30 minutos após o retorno |
| Coleta | Teste com o provedor simulado fora do ar, que compara pedidos registrados com autorizações recebidas |

**Ideia de organização:** registrar o pedido e a reserva antes de chamar o provedor e repetir a cobrança automaticamente quando ele falhar.

**Quando ajuda:** a falha é temporária e o provedor volta em pouco tempo.

**Limite e tensão:** a loja continua recebendo pedidos, mas acumula cobranças pendentes e unidades reservadas até o provedor voltar. Repetir a cobrança só é seguro se não gerar uma segunda autorização.

As regras do pagamento estão na seção 5.1.

### 3.6 Clique duplo

**Atributo de qualidade:** efeito único.

**Problema:** um clique duplo em "Finalizar compra" gerou dois pedidos e duas autorizações de pagamento.

**Cenário:**

| Campo | Conteúdo |
|---|---|
| Fonte | Cliente no site ou no aplicativo |
| Estímulo | Envia duas vezes a mesma finalização de compra em menos de um segundo |
| Ambiente | Operação normal |
| Artefato | Pedidos e pagamentos |
| Resposta | O primeiro envio registra o pedido; o segundo recebe o mesmo pedido como resposta |
| Medida | 1 pedido e no máximo 1 autorização por compra, em 1.000 envios duplicados |
| Coleta | Teste automatizado que repete cada envio e conta pedidos e autorizações |

**Ideia de organização:** identificar cada intenção de compra com uma chave. Quando a mesma chave chega de novo, o sistema devolve o pedido já registrado.

**Quando ajuda:** o cliente repete o clique ou a rede reenvia a mesma solicitação.

**Limite e tensão:** é preciso guardar as chaves por um prazo e distinguir uma repetição de uma segunda compra feita de propósito.

### 3.7 Rastreabilidade

**Atributo de qualidade:** operabilidade.

**Problema:** a equipe levou dois dias para achar em qual sistema um pedido falhou.

**Cenário:**

| Campo | Conteúdo |
|---|---|
| Fonte | Atendimento |
| Estímulo | Informa o número de um pedido que falhou |
| Ambiente | Operação normal |
| Artefato | Todas as capacidades por onde o pedido passa |
| Resposta | A equipe localiza a etapa e o sistema em que o pedido falhou |
| Medida | Etapa localizada em até 15 minutos, contra os dois dias do incidente; 100% das etapas do pedido registradas com o mesmo identificador |
| Coleta | Teste que provoca uma falha em uma etapa escolhida e mede o tempo até localizá-la |

**Ideia de organização:** dar a cada pedido um identificador de correlação, que acompanha todas as chamadas e aparece em todos os logs e traces, e reunir esses sinais em uma plataforma de observabilidade. As candidatas são o serviço do próprio provedor de nuvem, como o Amazon CloudWatch, e uma ferramenta de terceiros, como o Datadog. Um padrão aberto de coleta, como o OpenTelemetry, permite trocar de plataforma sem reescrever os serviços.

**Quando ajuda:** um pedido passa por várias capacidades e sistemas externos, e o atendimento precisa de uma resposta rápida.

**Limite e tensão:** a ferramenta não substitui o identificador: sem ele, os logs ficam reunidos, mas sem ligação entre si. O custo cresce com o volume de registros, e os dados pessoais protegidos pela LGPD não devem ser enviados nos logs.

## 4. Mapa das próximas decisões

O mapa usa as quatro famílias de decisão do [módulo 1](https://marco-mendes.github.io/arquitetura-software/modulo-1-visao-geral/conceitos/) do curso. Ele não indica uma ordem nem uma lista de tecnologias: parte da pergunta e mostra em que parte ela será respondida. Uma escolha em uma família não impõe a escolha nas demais.

| Família | Pergunta que vem antes da tecnologia | Cenários | Mecanismos a avaliar | Parte |
|---|---|---|---|---|
| Organização interna | Como as capacidades colaboram dentro do backend? | 3.4.1 | Limites entre módulos | 2 |
| Decomposição por domínio | Quem é dono de cada dado e onde termina cada capacidade? | 3.1, 3.2 | Banco por serviço, SAGA, réplicas de leitura e CQRS | 4 |
| Integração e comunicação | Qual contrato liga o backend aos canais e aos sistemas externos? | 3.3, 3.4.1, 3.4.2, 3.5, 3.6 | BFF, OpenAPI, testes de contrato e versionamento; adaptadores; prazo de espera, nova tentativa, disjuntor e resposta alternativa; chave de idempotência, outbox e inbox | 3, 4, 5 e 6 |
| Execução e operação | Onde o backend roda, como escala e como é observado? | 3.2, 3.7 | Escala horizontal e vertical, cache e limite de tráfego; correlação, logs, traces e plataforma de observabilidade | 5 e 7 |

## 5. Regras detalhadas

Esta seção detalha as ideias dos cenários. As regras valem como proposta até serem confirmadas nas partes indicadas no mapa.

### 5.1 Estados do pedido e pagamento

| Passo | O que acontece | Estado do pedido | O que o cliente vê |
|---|---|---|---|
| 1 | O cliente finaliza a compra; a unidade é reservada e o pedido é registrado | Aguardando pagamento | "Recebemos seu pedido" |
| 2a | O provedor autoriza o pagamento | Confirmado | "Pagamento aprovado" |
| 2b | O provedor recusa o pagamento; a reserva é mantida por 60 minutos para o cliente tentar de novo ou trocar a forma de pagamento | Pagamento recusado | "Pagamento recusado. Tente novamente em até 60 minutos" |
| 2c | Os 60 minutos terminam sem pagamento autorizado; a unidade volta ao estoque | Cancelado | "Pedido cancelado por falta de pagamento" |
| 3a | O provedor está fora do ar; a reserva é mantida e o sistema repete a cobrança automaticamente | Aguardando pagamento | "Estamos com um problema no pagamento. Seu pedido está reservado e tentaremos de novo. Se preferir, você pode cancelar" |
| 3b | O cliente cancela enquanto espera; as tentativas param e a unidade volta ao estoque | Cancelado | "Pedido cancelado a seu pedido" |
| 3c | A falha passa de 2 horas; a equipe toma uma única decisão para todos os pedidos afetados: esperar mais ou cancelar | Aguardando pagamento ou Cancelado | Aviso com a decisão tomada |

Se não houver saldo no passo 1, o pedido não é registrado e nada é cobrado.

**Regras do pagamento**

- **Prazo após recusa:** a reserva é mantida por 60 minutos, prazo usado como padrão pelo WooCommerce para pedidos não pagos.
- **Falha do provedor:** o prazo de 60 minutos não se aplica, porque a causa não é do cliente.
- **Novas tentativas:** repetir a cobrança não pode gerar duas autorizações para o mesmo pedido.
- **Cancelamento pelo cliente:** se uma autorização chegar depois do cancelamento, ela é desfeita.
- **Decisão manual:** é tomada por incidente, e não por pedido. No pico de 120 pedidos por minuto, 40 minutos de falha deixariam cerca de 4.800 pedidos em espera.

### 5.2 Bancos e cache

O catálogo guarda o que o produto é: nome, descrição, imagens e preço. O estoque guarda quantas unidades restam. A página de produto junta os dois. Cada banco escala conforme o seu uso:

| Banco | Uso no pico | Como escala |
|---|---|---|
| Catálogo | Muitas leituras e poucas alterações | Réplicas de leitura, acrescentadas antes do pico e retiradas depois |
| Carrinho | Muitas leituras e gravações curtas | Divisão dos carrinhos entre vários servidores (nós), cada um com uma parte deles e uma cópia de segurança em outro |
| Estoque | Reservas concorrentes, que precisam ser exatas | Mais recursos no banco principal antes do pico |
| Pedidos | Gravações que não podem ser perdidas | Mais recursos no banco principal antes do pico; réplicas para consultas e para assumir em caso de falha |

O cache guarda por um tempo curto as respostas mais pedidas, para entregá-las sem consultar o banco. Ele atende primeiro, e as réplicas de leitura recebem somente o que não estiver guardado:

| Dado | Usa cache? | Regra |
|---|---|---|
| Nome, imagens e descrição do produto | Sim | Validade de 1 hora; renovado quando o produto é alterado |
| Resultados das buscas mais frequentes | Sim | Validade de 1 minuto |
| Preço e disponibilidade | Não | Consultados no banco ao abrir a página e conferidos de novo na finalização |
| Reserva de estoque, pedido e pagamento | Não | Sempre no banco principal |

- **Dado desatualizado:** o cache e as réplicas de leitura podem ficar alguns instantes atrasados. Por isso, a reserva é sempre feita no banco principal do estoque.
- **Falha do cache:** a consulta segue para as réplicas de leitura, mais lenta, mas disponível.
- **Preço alterado:** se o preço mudar antes da finalização, o sistema mostra o novo valor e pede a confirmação do cliente antes de registrar o pedido.

### 5.3 Evolução do contrato

```mermaid
flowchart LR
  APPA["Aplicativo<br/>versão antiga"] --> BA
  APPN["Aplicativo<br/>versão nova"] --> BA
  SITE["Site"] --> BS
  MKT["Marketplace<br/>parceiro"] --> PUB
  BA["<b>BFF do aplicativo</b>"] --> API
  BS["<b>BFF do site</b>"] --> API
  PUB["<b>API de parceiros</b>"] --> API
  API["<b>API de Pedidos</b>"]

  classDef canal fill:#DBEAFE,stroke:#2563EB,stroke-width:1.5px,color:#1E3A8A
  classDef borda fill:#FEF3C7,stroke:#D97706,stroke-width:1.5px,color:#78350F
  classDef sistema fill:#1E3A8A,stroke:#172554,stroke-width:2px,color:#FFFFFF
  class APPA,APPN,SITE,MKT canal
  class BA,BS,PUB borda
  class API sistema
```

*Figura 2 — Uma camada de adaptação para cada consumidor.*

**Leitura textual da figura:** as versões antiga e nova do aplicativo chamam o BFF do aplicativo. O site chama o BFF do site. O marketplace parceiro chama a API de parceiros. As três camadas consultam a API de Pedidos e traduzem os dados para o formato que cada consumidor conhece.

**Exemplo de tradução:** o backend renomeia um campo, a camada é adaptada, e o aplicativo instalado não muda.

| Momento | Backend envia | Aplicativo recebe |
|---|---|---|
| Antes | `status` | `status` |
| Depois | `situacao` | `status` |

**Proteção em três momentos**

| Momento | O que protege |
|---|---|
| Antes de publicar | O teste de contrato bloqueia uma mudança que quebraria uma versão em uso |
| Durante uma falha | A camada mostra um erro claro e alerta a equipe, em vez de entregar uma lista de pedidos vazia |
| Depois da falha | A correção é feita na camada, sem depender da atualização do aplicativo |

**Quando a tradução é impossível**

Se a loja passar a exigir o telefone de quem vai receber a entrega, por exemplo, nenhuma tradução consegue criar esse dado. A exigência é introduzida em fases:

| Fase | Versão nova | Versão antiga |
|---|---|---|
| 1. Opcional | Envia o dado novo | O pedido é aceito sem ele; a loja usa o telefone do cadastro ou o pede depois |
| 2. Aviso | Envia o dado novo | Continua funcionando; o usuário é informado de que há uma versão mais atual, e o parceiro recebe a data final |
| 3. Obrigatório | Envia o dado novo | É desligada: o aplicativo pede a atualização, e o parceiro já migrou |

Os pedidos já criados continuam visíveis, mesmo sem o dado novo.

**Desligamento de uma versão antiga do aplicativo**

O desligamento acompanha a queda no uso da versão antiga, medida pela parte dos pedidos diários que ainda vem dela. Os volumes consideram a média de 3 mil pedidos por dia.

| Uso da versão antiga | Pedidos por dia | O que a loja faz |
|---|---|---|
| Até 10% | Até 300 | Dá mais destaque ao aviso e incentiva o uso da versão nova |
| Até 8% | Até 240 | Define e comunica a data do desligamento |
| Até 2% | Até 60 | Desliga a versão antiga |

**Regras do desligamento**

- **Prazo mínimo:** nenhuma versão é desligada antes de 90 dias do primeiro aviso, mesmo que o uso já esteja abaixo de 2%. O prazo vale para o aplicativo e para o marketplace.
- **Marketplace:** o formato antigo é desligado quando o parceiro confirma a migração.
- **Quem decide:** cumpridos os critérios, o time dono do contrato desliga a versão. Se a data chegar sem que eles sejam cumpridos, a diretoria da área decide se adia ou aceita a perda.

O aviso de atualização precisa existir no aplicativo antes de ser necessário, porque não pode ser acrescentado às versões já instaladas.

### 5.4 Opções de entrega

```mermaid
flowchart LR
  FIN["<b>Finalização</b>"] -->|pede opções| ENT
  subgraph CAP["Capacidade de entrega"]
    direction LR
    ENT["<b>Entrega</b><br/>formato único"] --> A1["Adaptador 1"]
    ENT --> A2["Adaptador 2"]
    ENT --> TAB["Tabelas de preço<br/>e regiões"]
  end
  A1 --> T1["Transportadora 1"]
  A2 --> T2["Transportadora 2"]

  classDef sistema fill:#1E3A8A,stroke:#172554,stroke-width:2px,color:#FFFFFF
  classDef adaptador fill:#FEF3C7,stroke:#D97706,stroke-width:1.5px,color:#78350F
  classDef externo fill:#F1F5F9,stroke:#64748B,stroke-width:1.5px,stroke-dasharray:5 3,color:#1E293B
  class FIN,ENT sistema
  class A1,A2,TAB adaptador
  class T1,T2 externo
  style CAP fill:transparent,stroke:#93C5FD
```

*Figura 3 — Um adaptador para cada transportadora.*

**Leitura textual da figura:** a finalização pede as opções à capacidade de entrega e recebe a resposta no formato único. Dentro da entrega, cada adaptador conversa com uma transportadora, e as tabelas guardam os preços e as regiões atendidas por elas. A finalização não conhece nenhuma transportadora diretamente.

**Formato único de uma opção**

| Informação | Para que serve |
|---|---|
| Transportadora, modalidade, valor e prazo | O cliente compara e escolhe |
| Prazo confirmado ou estimado | O cliente sabe se o prazo veio da transportadora ou da tabela |
| Código da opção | A loja solicita a entrega conforme a escolha do cliente |

**Regras da cotação**

1. A finalização consulta todas as transportadoras. O adaptador diferencia duas situações: a transportadora **não atende** o CEP ou **não respondeu** dentro do prazo de espera.
2. As que responderem com uma opção são mostradas. As demais não aparecem, sem mensagem de erro para o cliente.
3. Se não sobrar nenhuma opção, a loja consulta a tabela de cada transportadora que não respondeu. Se a tabela indicar que ela atende o CEP, a opção é mostrada com prazo **estimado**.
4. Se nem assim houver opção, a venda não é feita. O cliente é avisado de que a loja ainda não entrega no CEP e pode falar com o suporte.
5. O valor mostrado ao cliente é o valor cobrado.
6. Se a cotação ficar mais de 10% distante da tabela da mesma transportadora, a opção não é mostrada, e a equipe recebe um alerta. O limite deve ser ajustado com as cotações reais.

**Regras depois da compra**

1. Se a transportadora escolhida cair antes do despacho, a solicitação de entrega é repetida automaticamente.
2. Se ela continuar fora do ar por 24 horas ou recusar a entrega, a loja troca de transportadora. O preço pago pelo cliente não aumenta, e ele é avisado se o prazo mudar.
3. Se nenhuma transportadora atender, o pedido é cancelado, o dinheiro é devolvido e o cliente é avisado.
4. No despacho, o cliente recebe o código de rastreio para acompanhar o pedido com a transportadora. A partir daí, uma falha na API dela não afeta a compra nem o despacho.

**Entrada e saída de uma transportadora**

| Momento | O que a loja faz |
|---|---|
| Antes de publicar | Testa o adaptador com respostas reais da transportadora e valores conhecidos |
| Entrada | Libera a opção para 5% dos clientes e, sem erros, para todos |
| Erro identificado | Retira a opção na hora, por configuração e sem nova publicação; as outras transportadoras continuam |
| Encerramento | Processa em até 1 semana os pedidos já feitos com ela e só então desliga a integração |

Se um valor errado chegar a ser cobrado, a loja mantém o preço e assume a diferença.
