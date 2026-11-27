# Parte 1 — Requisitos não-funcionais e atributos de qualidade

Extração e detalhamento dos RNFs a partir de
[`00-descricao-do-sistema.md`](00-descricao-do-sistema.md), com a priorização dos atributos de
qualidade segundo a **ISO/IEC 25010** e a justificativa de cada posição.

Regra adotada em todo o documento: **RNF com número, não com adjetivo.** "Precisa ser rápido" não é
verificável; "busca com p95 ≤ 300 ms" é. Cada meta abaixo pode ser medida e, portanto, cobrada.

---

## 1. Requisitos não-funcionais extraídos

### Disponibilidade

| RNF | Meta | De onde vem no briefing |
|---|---|---|
| RNF-01 | 99,9% de disponibilidade do fluxo de pedido **na janela 19h–22h** (≤ 11 min/mês nessa janela) | "A empresa considera inaceitável ficar fora do ar entre 19h e 22h" |
| RNF-02 | 99,5% fora da janela de pico | "Fora dessa janela, uma indisponibilidade curta é tolerável" |
| RNF-03 | Falha de um serviço não pode interromper o checkout | Decorre de 70% do volume estar em 3 horas |
| RNF-04 | Notificação ao restaurante entregue em ≤ 10 s, com reentrega automática em caso de falha | "precisa ser avisado na hora"; parceiro insatisfeito sai da plataforma |

Repare que RNF-01 e RNF-02 são metas **diferentes para o mesmo sistema**, em horários diferentes.
Isso é intencional: uma única meta de disponibilidade anual esconderia exatamente o que importa.
Nove minutos fora do ar às 4h da manhã e nove minutos fora do ar às 20h de uma sexta-feira têm o
mesmo tamanho na planilha e consequências completamente diferentes no negócio.

### Segurança

| RNF | Meta | De onde vem |
|---|---|---|
| RNF-05 | **Zero** dado de cartão armazenado ou trafegado em sistema próprio | Decisão prévia da empresa + PCI-DSS |
| RNF-06 | Localização do entregador retida por no máximo 30 dias, com acesso auditado | LGPD + "localização de pessoas em tempo real" |
| RNF-07 | Autenticação com token de curta duração, validada em toda requisição | Três públicos com permissões distintas |
| RNF-08 | Bancos em sub-rede privada, sem rota para a internet | Boa prática exigida pela conformidade |
| RNF-09 | Entregador vê apenas os dados do pedido que aceitou (endereço liberado só após o aceite) | Minimização de dados da LGPD |

RNF-09 costuma passar despercebido e é de arquitetura, não de interface: exige que o Serviço de
Entregas controle a liberação do endereço, e não o aplicativo.

### Desempenho

| RNF | Meta | De onde vem |
|---|---|---|
| RNF-10 | Busca de restaurantes: p95 ≤ 300 ms, inclusive no pico | Abandono de carrinho |
| RNF-11 | Posição do entregador no mapa do cliente com atraso ≤ 2 s | "acompanha em tempo real"; atraso gera ligação |
| RNF-12 | Confirmação de pedido (incluindo autorização de pagamento) em ≤ 5 s | Percepção de confiabilidade no momento mais sensível |
| RNF-13 | Despacho: encontrar entregador candidato em ≤ 1 s | Impacta o tempo total de entrega (meta de 35 min) |

### Capacidade e escalabilidade

| RNF | Meta | De onde vem |
|---|---|---|
| RNF-14 | Suportar 30 mil pedidos/dia com 70% concentrados em 3 h (≈ 2 pedidos/s médios no pico, com rajadas de 10/s) | Meta do ano |
| RNF-15 | Absorver 3x o volume base em pico de sexta e de campanha | Padrão de uso declarado |
| RNF-16 | Suportar ~1.500 entregadores simultâneos enviando posição a cada 5 s (≈ 300 escritas/s contínuas) | Padrão de uso do entregador |
| RNF-17 | Devolver capacidade fora do pico | Restrição de orçamento: custo por pedido é cobrado |

RNF-16 é o requisito mais subestimado do sistema: **a escrita de localização é maior, em
frequência, do que a de pedidos.** Foi ele que justificou um serviço de rastreamento separado, com
armazenamento em memória em vez de banco relacional.

### Manutenibilidade

| RNF | Meta | De onde vem |
|---|---|---|
| RNF-18 | 4 squads publicando sem coordenar release entre si | Estrutura de equipe declarada |
| RNF-19 | Nenhum módulo acessa a base de dados de outro | Consequência de RNF-18 |
| RNF-20 | A arquitetura deve ser operável por squads, sem time de infra dedicado | Restrição de equipe e orçamento |

RNF-20 é uma restrição disfarçada de requisito, e é a mais limitante de todas: foi ela que fixou o
desenho em **7 serviços**, e não 20.

---

## 2. Priorização dos atributos de qualidade

### Método

Para cada atributo, a pergunta: **o que acontece com o negócio se ele falhar?** O atributo cujo
fracasso custa mais caro, e mais rápido, fica em primeiro.

### Resultado

| # | Atributo ISO/IEC 25010 | Subcaracterística | RNFs cobertos | Custo de falhar |
|---|---|---|---|---|
| **1** | **Confiabilidade** | Disponibilidade, tolerância a falhas | RNF-01 a 04 | Receita do dia + parceiro insatisfeito. **Irrecuperável**: o cliente pede em outro app em 30 s |
| **2** | **Segurança** | Confidencialidade, integridade | RNF-05 a 09 | Multa de LGPD, perda de certificação e dano reputacional. Alto, porém menos frequente |
| **3** | **Eficiência de desempenho** | Comportamento temporal | RNF-10 a 13 | Abandono de carrinho e aumento do custo de atendimento |
| **4** | **Manutenibilidade** | Modularidade, testabilidade | RNF-18 a 20 | Velocidade de entrega do time. Doloroso a médio prazo, não imediato |
| **5** | **Eficiência de desempenho** | Capacidade | RNF-14 a 17 | Consequência do nº 1, mais do que um fim em si |

### Justificativa da posição nº 1 — disponibilidade

É a decisão de priorização mais importante do documento, porque dela decorre quase toda a
arquitetura.

O negócio inteiro acontece em três horas. Dentro dessa janela, indisponibilidade não é adiada —
ela é **perdida**: o cliente não espera o sistema voltar, ele abre outro aplicativo. Pior, o
restaurante parceiro também perde a venda e passa a questionar a plataforma. Uma falha no jantar de
sexta custa receita e relacionamento ao mesmo tempo.

Da posição nº 1 decorrem diretamente: réplicas múltiplas de cada serviço, RDS em Multi-AZ,
mensageria com três brokers em três zonas, isolamento de falha por serviço e o barramento
enfileirando em vez de rejeitar. Nenhuma dessas decisões se justificaria por desempenho ou por
manutenibilidade.

### Justificativa da posição nº 2 — e por que segurança não é o nº 1

O próprio enunciado sugere que segurança seja o atributo nº 1 "pois lida com dados de cartão de
crédito". Discordamos, com fundamento:

**Dado de cartão não passa pelos nossos sistemas.** O briefing registra uma decisão prévia da
empresa: o app envia os dados tokenizados diretamente ao adquirente certificado, e o Serviço de
Pagamentos manipula apenas um token de cobrança. O requisito mais pesado de segurança foi, portanto,
**transferido** — e transferir risco é uma decisão arquitetural legítima.

O que de fato guardamos — identidade e localização em tempo real — é sério e justifica a posição
nº 2. Mas é endereçado por **controles** (criptografia, TTL, sub-rede privada, acesso auditado), e
controles não mudam o estilo arquitetural. Disponibilidade muda.

**Contra-argumento registrado.** Se a empresa decidisse processar cartão internamente, ou se
tratássemos a localização como dado de altíssimo risco, segurança assumiria o nº 1 e a arquitetura
seria outra: provavelmente com o domínio de pagamento isolado até no nível de conta de nuvem, rede
segmentada e um custo de conformidade muito maior. A conclusão muda com a premissa, e é por isso
que a premissa está escrita.

### Conflitos resolvidos

| Conflito | Vencedor | Raciocínio |
|---|---|---|
| Disponibilidade × custo | **Disponibilidade**, dentro do pico | Pagamos réplicas ociosas fora do pico para não perder o pico. Fora dele, o autoescalonamento devolve capacidade |
| Disponibilidade × consistência | **Disponibilidade**, com ressalva | O relatório pode divergir por segundos; a **tela do cliente e a do restaurante leem a fonte síncrona**, não a eventual |
| Desempenho × segurança | **Segurança** | Validar token em toda requisição custa latência. Pagamos |
| Manutenibilidade × simplicidade operacional | **Simplicidade** | Poderíamos ter 20 serviços "mais modulares"; paramos em 7 porque RNF-20 manda |
| Capacidade × custo | **Custo**, fora do pico | Região única e autoescalonamento agressivo. É o risco aceito mais relevante do projeto |

A última linha é a que o grupo mais discutiu, e está registrada como risco com gatilho de revisão no
[README](../README.md).
