# RotaBoa — Documentação Arquitetural

**Projeto final de Arquitetura de Software (Semana 04).** Documentação completa da arquitetura de
um **app de delivery de comida**: diagrama de componentes, diagrama de implantação (UML), atributos
de qualidade priorizados e as decisões que ligam uma coisa à outra. Entrega 100% conceitual — sem
código.

> Entregas anteriores: [semana1-arq](https://github.com/felipefecuryt/semana1-arq) ·
> [semana2-arq](https://github.com/felipefecuryt/semana2-arq) ·
> [semana3-arq](https://github.com/felipefecuryt/semana3-arq)

## Conteúdo do repositório

| Pasta | O que tem |
|---|---|
| [`docs/`](docs/) | Descrição do sistema, análise de requisitos e **rubrica de peer review** |
| [`diagramas/`](diagramas/) | Componentes e Implantação — `.drawio` editável + PDF/SVG/PNG |
| [`apresentacao/`](apresentacao/) | `pitch-arquitetura-rotaboa.pdf` — pitch de 10 a 15 min |

> **Sobre a descrição do sistema.** O enunciado prevê que o professor forneça a descrição textual
> do sistema. Como ela não chegou ao grupo até a data desta entrega, escrevemos o briefing nós
> mesmos, a partir do primeiro exemplo citado no enunciado (app de delivery), e o registramos em
> [`docs/00-descricao-do-sistema.md`](docs/00-descricao-do-sistema.md). Tudo o que está aqui deriva
> daquele documento. Se a descrição oficial chegar e divergir, o briefing é o único arquivo que
> precisa ser trocado — o resto do raciocínio se recalcula a partir dele.

---

## Parte 1 — Cenário, requisitos e atributos de qualidade

Análise completa em
[`docs/01-requisitos-e-atributos.md`](docs/01-requisitos-e-atributos.md).

### O cenário em três frases

RotaBoa é um app de delivery de comida operando em 12 cidades, com **três públicos** que usam o
mesmo sistema de formas diferentes: cliente, entregador e restaurante. A meta do ano é **30 mil
pedidos por dia**, com **70% do volume concentrado entre 19h e 22h** — o sistema vive de três horas
por dia. Um pedido é uma transação com quatro partes (cliente, restaurante, entregador e
plataforma) que precisam enxergar o mesmo estado praticamente ao mesmo tempo.

### Restrições

Estas não são requisitos técnicos, mas limitam a arquitetura tanto quanto eles:

| Restrição | Consequência arquitetural direta |
|---|---|
| **Equipe de 24 pessoas em 4 squads** | Dá para operar alguns serviços, não vinte. Foi esta restrição, sozinha, que limitou o desenho a **7 serviços** |
| **Orçamento de série A, sem time de infra dedicado** | Serviços **gerenciados** em vez de autogerenciados; **uma região só**, sem multi-região |
| **70% da carga em 3 horas** | Dimensionar para o pico o tempo todo é desperdício; não dimensionar é perder a receita do dia → elasticidade é obrigatória |
| **Dados de cartão e localização de pessoas** | Cartão delegado a adquirente PCI-DSS; localização com retenção curta e acesso restrito |

### Atributos de qualidade priorizados (ISO/IEC 25010)

| # | Atributo | Meta verificável | Justificativa da posição |
|---|---|---|---|
| **1** | **Confiabilidade** — disponibilidade | 99,9% entre 19h e 22h (≤ 11 min/mês na janela crítica) | Pedido perdido no pico é receita perdida **e** restaurante parceiro insatisfeito. Não existe segunda chance no horário do jantar: o cliente pede em outro app em 30 segundos |
| **2** | **Segurança** — confidencialidade | Zero dado de cartão em base própria; localização retida por 30 dias com acesso auditado | Guardamos dado pessoal e **localização de pessoas em tempo real**. É sério o bastante para ser o nº 2 |
| **3** | **Eficiência de desempenho** — comportamento temporal | Busca de restaurantes p95 ≤ 300 ms; posição do entregador com atraso ≤ 2 s | Acima disso o cliente abandona o carrinho; e um mapa que atrasa gera ligação para o restaurante, que é custo de operação |
| **4** | **Manutenibilidade** — modularidade | 4 squads publicando sem coordenar release | Importa de verdade, mas cede para os três acima quando há conflito |
| **5** | **Eficiência** — capacidade | Absorver 3x o volume base no pico de sexta | Decorre da restrição de carga, mas é consequência do nº 1 mais do que um fim em si |

**Por que segurança não é o nº 1?** O exemplo do enunciado sugere que seja, por causa dos dados de
cartão — e discordamos justificadamente: **dado de cartão não passa pelos nossos sistemas**. O app
envia os dados tokenizados direto ao adquirente certificado PCI-DSS, e o Serviço de Pagamentos
manipula apenas um token de cobrança. O que de fato guardamos (identidade e localização) exige
controles rigorosos — criptografia, retenção curta, acesso auditado — mas esses controles **não
mudam o estilo arquitetural**. Disponibilidade muda: ela é a razão de haver réplicas de tudo,
Multi-AZ no banco e três brokers no barramento.

Registramos o contra-argumento: se o grupo tivesse optado por processar cartão internamente, ou se
a localização fosse tratada como dado sensível de alto risco, segurança assumiria o nº 1 e a
arquitetura mudaria — provavelmente com isolamento de rede mais forte e um domínio de pagamento
separado até no nível de conta de nuvem.

---

## Parte 2 — A documentação arquitetural

### Diagrama de componentes

![Diagrama de componentes](diagramas/01-diagrama-de-componentes.svg)

**Responsabilidade de cada componente:**

| Componente | Responsabilidade | Interface que expõe |
|---|---|---|
| **App do Cliente** | Busca, carrinho, checkout e acompanhamento da entrega | — (consome) |
| **App do Entregador** | Recebe ofertas de entrega e envia a posição a cada 5 s | — (consome) |
| **Portal do Restaurante** | Aceita pedidos, gerencia cardápio e horário de funcionamento | — (consome) |
| **Load Balancer** | Distribui o tráfego entre as réplicas do gateway e tira de rotação quem falhar no health check | — |
| **API Gateway** | Porta única: valida o token, aplica rate limit e roteia para o serviço dono do assunto. Esconde dos apps a divisão interna | `IRequisicaoHTTP` |
| **Serviço de Autenticação** | Cadastro, login, emissão e renovação de token. Único componente que lê credenciais | `IAutenticacao` |
| **Serviço de Catálogo** | Restaurantes, cardápios, preços e horários. Responde à busca e à vitrine | `ICatalogo` |
| **Serviço de Pedidos** | Carrinho, checkout e ciclo de vida do pedido (criado → confirmado → em preparo → a caminho → entregue) | `IPedidos` |
| **Serviço de Pagamentos** | Autoriza, captura e estorna cobranças junto ao adquirente. Não armazena cartão | `IPagamentos` |
| **Serviço de Rastreamento** | Recebe a posição do entregador e a distribui ao cliente por WebSocket | `IRastreamento` |
| **Serviço de Entregas** | Despacho: casa cada pedido com o entregador mais adequado e calcula rota e ETA | `IEntregas` |
| **Serviço de Notificações** | Push, e-mail e SMS para as três pontas. Consome eventos, não bloqueia ninguém | — (consumidor) |
| **Serviço de Analytics** | Tempo de entrega, taxa de cancelamento e painel do restaurante | — (consumidor) |
| **Barramento de Eventos** | Transporta os eventos de domínio entre serviços de forma assíncrona e durável | — |
| **Cache Geoespacial** | Última posição conhecida de cada entregador, com consulta por proximidade | — |
| **Bancos por serviço** | Cada serviço é dono do seu. **Nenhum serviço lê o banco do vizinho** | — |

**Como eles se comunicam.** Duas formas, deliberadamente separadas:

- **Síncrona (REST/HTTPS e SQL)** — tudo que o usuário está esperando na tela. As setas tracejadas
  cinzas do diagrama, que apontam sempre de quem chama para quem é chamado.
- **Assíncrona (eventos)** — tudo que pode acontecer depois. As setas âmbar. Quando um pedido é
  criado, `PedidoCriado` é publicado e notificação, analytics e despacho reagem no próprio ritmo,
  sem que o cliente espere nenhum deles.

**O fluxo de um pedido, ponta a ponta:**

1. O cliente busca um restaurante. O **App do Cliente** chama o **API Gateway**, que valida o token
   e roteia para o **Serviço de Catálogo**.
2. O cliente finaliza o pedido. O gateway roteia para o **Serviço de Pedidos**, que grava no
   **BD de Pedidos** e publica `PedidoCriado`.
3. O **Serviço de Pagamentos** autoriza a cobrança no adquirente e publica `PagamentoAprovado`.
   Só então o restaurante é avisado — **ninguém cozinha sem pagamento aprovado**.
4. O **Serviço de Entregas** consulta a **API de Mapas** e casa o pedido com um entregador próximo,
   usando o **Cache Geoespacial** para encontrar quem está perto.
5. O **App do Entregador** envia a posição a cada 5 s; o **Serviço de Rastreamento** a grava no
   cache e a repassa ao **App do Cliente** por WebSocket, pelo mesmo gateway.
6. Entregue, o **Serviço de Entregas** publica `EntregaConcluida`; **Notificações** fecha o ciclo e
   **Analytics** contabiliza — ambos depois de o cliente já ter visto tudo na tela.

### Diagrama de implantação (UML)

![Diagrama de implantação](diagramas/02-diagrama-de-implantacao.svg)

**Consistência entre os dois diagramas** — cada componente do primeiro tem endereço no segundo:

| Componente | Onde roda |
|---|---|
| Apps do cliente e do entregador | `«device»` smartphone — app nativo |
| Portal do Restaurante | `«device»` navegador, com estáticos servidos pelo CloudFront |
| Load Balancer | `«device»` Application Load Balancer (TLS e health check) |
| API Gateway e os 7 serviços | `«artifact»` contêineres Docker, em pods no cluster Kubernetes (EKS) |
| BD Usuários, Catálogo, Pedidos, Entregas | Schemas no **Amazon RDS PostgreSQL 16**, Multi-AZ com réplica de leitura |
| Cache Geoespacial | **ElastiCache Redis** |
| Barramento de Eventos | **Amazon MSK (Kafka)**, 3 brokers em 3 zonas |
| Provedor de Pagamento e API de Mapas | Fora da nossa nuvem — sistemas de terceiros |

O número de réplicas de cada pod está no diagrama e não é decorativo: catálogo tem 8 e analytics
tem 2 porque o pico é de leitura de vitrine, não de relatório.

### Rastreabilidade: como a arquitetura atende cada atributo

Esta é a tabela que amarra a Parte 1 à Parte 2. Se um atributo priorizado não puder ser apontado no
diagrama, a decisão não foi tomada — foi torcida.

| Atributo | Decisão arquitetural | Onde aparece |
|---|---|---|
| **1. Disponibilidade** | Réplicas múltiplas por serviço; RDS Multi-AZ; MSK com 3 brokers em 3 zonas; falha isolada por serviço; o barramento enfileira em vez de derrubar | Implantação: **nenhum componente do caminho do pedido tem instância única** |
| **2. Segurança** | Cartão tokenizado direto ao adquirente; token validado em porta única; localização com TTL curto; bancos em sub-rede privada | Componentes: o dado de cartão sai pelo Serviço de Pagamentos e **nunca entra em um BD nosso** |
| **3. Desempenho** | Índice geoespacial em memória; CDN para estáticos; WebSocket em vez de *polling*; cada serviço escala conforme seu perfil | Implantação: CloudFront e ElastiCache; Componentes: Cache Geoespacial |
| **4. Manutenibilidade** | 7 serviços por domínio, um banco por serviço, integração por evento | Componentes: nenhuma seta liga um serviço ao banco de outro |
| **5. Capacidade** | Autoescalonamento por CPU e profundidade de fila, com réplicas desiguais por serviço | Implantação: contagem de réplicas por pod |

### Por que esta arquitetura, e não outra

**Por que não um monolito modular?** Foi considerado com seriedade — é mais barato de operar e, com
24 pessoas, seria defensável. Perdeu por causa do atributo nº 1 combinado com o perfil de carga:
no pico, o que satura é a vitrine (leitura de catálogo) e o rastreamento (WebSockets abertos),
não o sistema inteiro. Em um artefato único, escalar a vitrine significaria replicar também
pagamentos e analytics — e, pior, **um defeito em analytics poderia derrubar o checkout no
jantar**. O isolamento de falhas foi o argumento decisivo, mais até do que a escala.

**Por que apenas 7 serviços?** Porque a restrição de equipe é real. A fronteira foi traçada onde os
dados e o ritmo de mudança mudam, não onde daria para subdividir. Notificações e analytics não
viraram serviços por serem "grandes", mas por serem puramente reativos.

**Por que eventos?** Porque o pós-pedido tem quatro reações independentes. Encadeá-las de forma
síncrona faria o cliente esperar o pior dos quatro tempos e qualquer falha derrubaria a venda.

**Por que uma região só?** Porque multi-região custaria cerca do dobro da conta de nuvem e não cabe
nesta fase. É um risco aceito conscientemente, com gatilho de revisão registrado abaixo.

### Trade-offs e riscos aceitos

| Risco / custo | Gravidade | O que fazemos a respeito |
|---|---|---|
| **Região única** — falha de região derruba a operação | **Alta** | Aceito nesta fase. *Gatilho de revisão:* quando o faturamento de um dia tornar o multi-região mais barato que uma hora parada |
| **Consistência eventual** — o painel do restaurante pode divergir do analytics por segundos | Média | Aceito. A tela do cliente e a do restaurante leem a fonte síncrona; só relatório é eventual |
| **Complexidade operacional** — 7 serviços são 7 painéis e 7 conjuntos de alerta | Média | Sustentável com 24 pessoas. *Gatilho:* se o tempo médio de diagnóstico dobrar, reduzir o número de serviços |
| **Dependência de terceiros** (adquirente, mapas) | Média | Segundo adquirente em espera; cache de rotas para degradar com elegância |
| **BD de Pedidos como gargalo de escrita a 10x** | Média | Plano escrito: particionar por cidade, que é a chave natural do negócio |

---

## Parte 3 — Apresentação e peer review

- **Pitch:** [`apresentacao/pitch-arquitetura-rotaboa.pdf`](apresentacao/pitch-arquitetura-rotaboa.pdf) — 12 slides para 10 a 15 min, estruturado para "vender" a arquitetura aos stakeholders: cenário, restrições, atributos priorizados, os dois diagrams, a rastreabilidade e, por último, **a fatura**.
- **Rubrica de peer review:** [`docs/02-rubrica-peer-review.md`](docs/02-rubrica-peer-review.md) — instrumento que usamos para avaliar os projetos dos outros grupos, com os critérios, a escala e um formulário pronto para preencher.

---

## Parte 4 — Reflexão

### Qual a importância do diagrama de implantação para a equipe de infraestrutura/DevOps?

Porque é o único diagrama que responde à pergunta que o time de infraestrutura precisa responder:
**onde isso roda, e quanto custa?**

O diagrama de componentes é uma verdade lógica. Ele diz que existe um "Serviço de Pagamentos" e que
ele conversa com um adquirente. Isso é suficiente para quem vai escrever o serviço, e insuficiente
para quem vai colocá-lo no ar. Quem provisiona precisa saber em qual cluster o contêiner roda, em
qual sub-rede, com quantas réplicas, atrás de qual balanceador, falando em qual porta, com qual
banco, em quantas zonas de disponibilidade. Nada disso cabe no diagrama de componentes — e tudo
isso é o diagrama de implantação.

Na prática, ele é o artefato que:

- **Traduz software em conta de nuvem.** Dá para estimar custo olhando para ele: 9 pods, um RDS
  Multi-AZ, um Redis, três brokers Kafka. O diagrama de componentes não permite estimar nada.
- **Torna a disponibilidade verificável.** Nosso atributo nº 1 é disponibilidade, e a prova de que
  ele foi endereçado está nesse diagrama: é lá que se vê que nenhum componente do caminho do pedido
  tem instância única. Essa afirmação é impossível de fazer olhando só para componentes.
- **Expõe a superfície de segurança.** Mostra o que está exposto à internet (CDN e balanceador), o
  que está em sub-rede privada (bancos) e onde o tráfego sai para terceiros. É o mapa a partir do
  qual se escrevem as regras de firewall.
- **Define o que é código de infraestrutura.** Cada nó do diagrama vira um recurso no Terraform.
  Ele é, literalmente, o esboço do que o DevOps vai escrever.

Por isso o enunciado insiste em consistência entre os dois: um "Serviço de Pagamentos" que existe
no diagrama lógico e não tem endereço no diagrama físico é um serviço que ninguém sabe implantar.

### Por que o peer review é uma ferramenta poderosa de aprendizado?

Porque avaliar é uma habilidade diferente de produzir, e só se desenvolve avaliando.

Quando o grupo desenha a própria arquitetura, ele vê um caminho — o que escolheu — e se convence
dele. Ao ler o projeto de outro grupo, vê um segundo caminho, tomado a partir de requisitos
parecidos, e precisa responder *por que o nosso é diferente*. Essa pergunta é mais produtiva do que
qualquer revisão interna, porque ninguém de dentro faz uma pergunta que o grupo inteiro já decidiu
não fazer.

Três ganhos concretos:

**Ver o mesmo problema resolvido de outra forma quebra a ilusão de solução única.** Nada ensina mais
rápido que "não existe bala de prata" do que ler cinco respostas diferentes e defensáveis para o
mesmo enunciado.

**Criticar o alheio treina o olho para o próprio trabalho.** Depois de escrever "este diagrama não
mostra como o API Gateway escala, o que pode criar acoplamento", fica difícil não olhar para o
próprio diagrama e procurar o mesmo buraco. O defeito que a gente aprende a nomear no trabalho dos
outros é o que a gente passa a enxergar no nosso.

**Obriga a usar o vocabulário com precisão.** "Achei legal" não é avaliação. Dizer que uma escolha
atende a um requisito mas deixa um ponto único de falha exige entender os dois conceitos de
verdade. A rubrica que montamos existe justamente para forçar essa precisão — ela pede evidência,
não impressão.

E há o ganho profissional: revisão por pares é exatamente como funciona uma *design review* na
indústria. Aprender a receber crítica sem defender posição, e a dar crítica sem atacar pessoa, é
parte do ofício — e é mais difícil de treinar depois.

---

## Ferramentas

Diagramas feitos em [draw.io](https://app.diagrams.net) com as bibliotecas UML. Os arquivos-fonte
`.drawio` estão versionados junto com as exportações em PDF, SVG e PNG, para que possam ser
editados sem precisar refazê-los.
