# Rubrica de Peer Review — Documentação Arquitetural

Instrumento usado pelo grupo para avaliar os projetos dos outros grupos. Foi feito para ser
**preenchível em 15 minutos** por projeto e para forçar avaliação com evidência, não com impressão.

## Como usar

1. Leia o README do grupo avaliado e abra os dois diagramas antes de pontuar qualquer coisa.
2. Pontue cada critério de 0 a 4 usando a escala abaixo.
3. **Toda nota abaixo de 3 exige uma justificativa com evidência** — apontando onde, no documento ou
   no diagrama, está o problema. Nota baixa sem evidência não é avaliação, é opinião.
4. Preencha os três campos finais: o que está forte, o que melhoraria e a pergunta que você faria na
   apresentação.

## Escala

| Nota | Significado |
|---|---|
| **4** | Atende plenamente e com justificativa explícita. Daria para implementar a partir deste documento |
| **3** | Atende, mas a justificativa é rasa ou está implícita |
| **2** | Atende parcialmente; há lacuna relevante |
| **1** | Mencionado, mas sem desenvolvimento |
| **0** | Ausente |

---

## Critérios

### Bloco A — Requisitos e atributos de qualidade (peso 3)

| # | Critério | O que procurar |
|---|---|---|
| A1 | Os RNFs foram **extraídos da descrição** do sistema, e não genéricos | Dá para rastrear cada RNF a uma frase do enunciado? |
| A2 | Os RNFs são **verificáveis** (têm número) | "Precisa ser rápido" vale 1. "p95 ≤ 300 ms" vale 4 |
| A3 | Os atributos de qualidade estão **priorizados**, com um nº 1 claro | Se tudo é prioridade 1, nada é |
| A4 | A priorização está **justificada pelo negócio** | "Segurança é nº 1 porque lida com cartão" é justificativa. "Segurança é importante" não é |
| A5 | As **restrições** (orçamento, equipe, prazo) foram consideradas | Restrição de equipe costuma ser esquecida e é a mais limitante |

### Bloco B — Diagrama de componentes (peso 3)

| # | Critério | O que procurar |
|---|---|---|
| B1 | Os componentes têm **responsabilidade declarada** | Caixa com nome não é componente, é rótulo |
| B2 | As **interfaces e protocolos** estão explícitos | A seta diz *como* conversam (REST, SQL, evento, WebSocket)? |
| B3 | A **direção das setas** está correta | A dependência aponta de quem chama para quem é chamado |
| B4 | A granularidade é de **alto nível**, coerente com o porte do time | 20 serviços para um time de 8 pessoas é sinal de alerta |
| B5 | O diagrama é **compreensível sem explicação oral** | Alguém de fora entende o fluxo só olhando? |

### Bloco C — Diagrama de implantação (peso 3)

| # | Critério | O que procurar |
|---|---|---|
| C1 | **Consistência com o diagrama de componentes** | Todo componente lógico tem endereço físico? Sobra ou falta alguma caixa? |
| C2 | A infraestrutura está **nomeada e concreta** | "Servidor" vale 1; "RDS PostgreSQL 16 Multi-AZ" vale 4 |
| C3 | Os **protocolos e portas** dos caminhos de comunicação aparecem | É o que o time de infra usa para escrever as regras de firewall |
| C4 | Usa **notação UML de implantação** (`«device»`, `«execution environment»`, `«artifact»`) | Ou ao menos distingue nó de artefato implantado |
| C5 | Dá para **estimar custo e disponibilidade** olhando o diagrama | Réplicas, zonas e serviços gerenciados estão visíveis? |

### Bloco D — Decisões e trade-offs (peso 4)

Este é o bloco de maior peso. É aqui que se separa documentação de propaganda.

| # | Critério | O que procurar |
|---|---|---|
| D1 | A arquitetura está **justificada pelos requisitos levantados**, e não pela moda | Dá para apontar qual RNF motivou cada decisão? |
| D2 | **Alternativas descartadas** aparecem, com o motivo | Quem não descartou nada provavelmente não escolheu nada |
| D3 | As **consequências negativas** estão escritas | Se não há lado ruim declarado, a credibilidade cai — toda escolha tem preço |
| D4 | Existe **rastreabilidade atributo → decisão → diagrama** | O atributo nº 1 pode ser apontado no desenho? |
| D5 | **Riscos aceitos** estão nomeados, com mitigação ou gatilho de revisão | Risco aceito e registrado é maturidade; risco não mencionado é descuido |

### Bloco E — Comunicação (peso 2)

| # | Critério | O que procurar |
|---|---|---|
| E1 | O README **amarra** requisitos, diagramas e decisões em uma narrativa | Ou são três documentos soltos no mesmo repositório? |
| E2 | A apresentação traduz técnica em **impacto de negócio** | "Economiza com servidor ocioso" > "usa event-driven" |
| E3 | O repositório está **organizado e navegável** | Pastas claras, diagramas exportados (não só link de ferramenta) |
| E4 | Os diagramas estão **exportados em imagem ou PDF**, visualizáveis pelo avaliador | Link temporário de ferramenta não conta |

---

## Cálculo

```
Nota final = (média A × 3 + média B × 3 + média C × 3 + média D × 4 + média E × 2) / 15
```

Resultado em uma escala de 0 a 4. Como referência: **3,0 é um projeto sólido**; abaixo de 2,0 há
lacuna estrutural, não de acabamento.

---

## Formulário de avaliação

Copie o bloco abaixo e preencha um por grupo avaliado.

```markdown
## Avaliação — Grupo: ______________________
Avaliador: ______________________    Data: ___/___/______

### Notas
| Bloco | Critérios (0–4) | Média | Peso | Observações obrigatórias se nota < 3 |
|---|---|---|---|---|
| A — Requisitos      | A1:__ A2:__ A3:__ A4:__ A5:__ | ____ | 3 | |
| B — Componentes     | B1:__ B2:__ B3:__ B4:__ B5:__ | ____ | 3 | |
| C — Implantação     | C1:__ C2:__ C3:__ C4:__ C5:__ | ____ | 3 | |
| D — Trade-offs      | D1:__ D2:__ D3:__ D4:__ D5:__ | ____ | 4 | |
| E — Comunicação     | E1:__ E2:__ E3:__ E4:__       | ____ | 2 | |

**Nota final:** ______

### 1. Dois pontos fortes
Use o vocabulário da disciplina e aponte onde está a evidência.
- 
- 

### 2. Duas oportunidades de melhoria
Descreva o problema, a consequência técnica e uma sugestão concreta.
- 
- 

### 3. A pergunta que eu faria na apresentação
Uma pergunta que o documento não responde e que mudaria a avaliação se fosse respondida.
- 
```

---

## Como escrever um comentário útil

A diferença entre uma avaliação que ajuda e uma que não ajuda está na estrutura do comentário.

**Comentário raso (não aceito nesta rubrica):**

> "Achei o diagrama bem feito, ficou legal."

Não diz o que está bom, não é acionável e não usa nenhum conceito da disciplina.

**Comentário útil — observação + consequência + sugestão:**

> "A escolha de microsserviços atende ao requisito de escalabilidade elástica (RNF-02), mas o
> diagrama não mostra como o API Gateway escala. Se ele rodar em instância única, vira um ponto
> único de falha justamente no componente pelo qual todo o tráfego passa — o que contradiz o
> atributo nº 1 declarado. Sugestão: explicitar réplicas do gateway atrás de um balanceador no
> diagrama de implantação."

Repare na estrutura: **reconhece o acerto**, aponta **onde** está a lacuna, explica **qual
consequência técnica** ela traz, liga ao **requisito que o próprio grupo declarou**, e termina com
uma **sugestão concreta**. É mais trabalhoso de escrever — e é a única forma que realmente ensina
quem recebe.

**Três hábitos a evitar:**

1. **Avaliar a ferramenta em vez da arquitetura.** "Usaram draw.io e ficou bonito" não é critério.
2. **Punir escolha diferente da sua.** Monolito modular não é erro. Monolito modular sem justificativa
   é. O que se avalia é o raciocínio, não a conclusão.
3. **Elogiar para evitar conflito.** Nota alta em tudo não ajuda ninguém e desperdiça a única chance
   que o grupo tem de receber um olhar de fora.
