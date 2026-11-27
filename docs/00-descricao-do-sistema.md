# Descrição do sistema — RotaBoa (briefing)

> **Observação sobre a origem deste documento.** O enunciado da Semana 04 prevê que o professor
> forneça a descrição textual do sistema a ser modelado. Como ela não havia chegado ao grupo até a
> data desta entrega, escrevemos o briefing nós mesmos, a partir do primeiro exemplo citado no
> enunciado ("app de delivery"), e o registramos aqui para que toda a documentação tenha uma fonte
> declarada. **Toda a arquitetura deriva deste texto.** Se a descrição oficial chegar e divergir
> deste briefing, este é o único arquivo que precisa ser substituído.

---

## O negócio

A **RotaBoa** é uma startup de delivery de comida. Ela conecta três públicos:

- **Clientes**, que pedem comida pelo aplicativo;
- **Restaurantes parceiros**, que recebem e preparam os pedidos;
- **Entregadores autônomos**, que fazem a entrega.

A plataforma ganha uma comissão sobre cada pedido e uma taxa de entrega. Não opera cozinha própria
nem frota própria.

Hoje a empresa está presente em **12 cidades** de porte médio no interior, onde a concorrência das
grandes plataformas é menor. A estratégia declarada é crescer em cidades onde já opera antes de
abrir novas praças.

## Metas do ano

- **30 mil pedidos por dia** ao final do ano (hoje, cerca de 9 mil).
- Tempo médio de entrega abaixo de 35 minutos.
- Taxa de cancelamento por falha da plataforma abaixo de 0,5%.

## Como o sistema é usado

O perfil de uso é extremamente concentrado:

- **70% dos pedidos acontecem entre 19h e 22h.** Fora dessa janela, a carga é confortável.
- Sexta e sábado somam cerca de 40% do volume da semana.
- Campanhas promocionais produzem picos adicionais previsíveis (data e hora conhecidas de antemão).

Os três públicos usam o sistema de formas bem diferentes:

| Público | Padrão de uso | Implicação |
|---|---|---|
| Cliente | Rajadas curtas: navega, pede, acompanha. Muita **leitura** de catálogo | Leitura domina o pico |
| Entregador | Sessão longa, envia **posição a cada 5 segundos** enquanto está em rota | Escrita constante e de alta frequência |
| Restaurante | Sessão longa no portal, aceita pedidos e precisa ser avisado **na hora** | Notificação confiável é crítica |

Um pedido é uma transação com quatro partes — cliente, restaurante, entregador e plataforma — e
todas precisam enxergar o mesmo estado praticamente ao mesmo tempo. Quando divergem, o resultado é
uma ligação telefônica, que é custo de operação.

## O ciclo de vida de um pedido

1. O cliente escolhe o restaurante e monta o carrinho.
2. Finaliza o pedido e paga pelo app (cartão de crédito, Pix ou carteira digital).
3. **Com o pagamento aprovado**, o restaurante recebe o pedido no portal e aceita.
4. A plataforma procura um entregador próximo e oferece a corrida.
5. O entregador aceita, retira no restaurante e entrega ao cliente.
6. O cliente acompanha a posição do entregador em um mapa, em tempo real.
7. Entregue, as três partes são notificadas e o pedido é contabilizado.

A regra de negócio mais importante aqui é a do passo 3: **nenhum restaurante começa a cozinhar sem
pagamento aprovado.** Comida preparada e pagamento recusado é prejuízo do parceiro, e parceiro
insatisfeito sai da plataforma.

## Restrições do projeto

Estas restrições são tão determinantes quanto os requisitos funcionais e foram declaradas pela
empresa:

**Equipe.** 24 pessoas de engenharia, organizadas em 4 squads (experiência do cliente, operação de
entrega, plataforma/pagamentos e dados). Não há time de infraestrutura dedicado; a operação é
responsabilidade dos próprios squads.

**Orçamento.** Capital de série A. Há dinheiro para nuvem, mas não para desperdício: a diretoria
cobra custo por pedido. Isso empurra a decisão para **serviços gerenciados** (banco, cache e
mensageria como serviço) em vez de infraestrutura autogerenciada, e **inviabiliza multi-região**
nesta fase.

**Prazo.** A arquitetura precisa suportar o crescimento do ano corrente, não os próximos dez anos.
Decisões podem e devem ser revisitadas.

**Conformidade.** A operação lida com dados pessoais e com **localização de pessoas em tempo real**,
sujeitos à LGPD. Pagamentos com cartão envolvem exigências do PCI-DSS — razão pela qual a empresa
já decidiu, antes deste projeto, **não processar nem armazenar dados de cartão**, delegando a um
adquirente certificado.

**Disponibilidade.** A empresa considera inaceitável ficar fora do ar entre 19h e 22h. Fora dessa
janela, uma indisponibilidade curta é tolerável.

## O que está fora do escopo

Para manter a documentação em nível arquitetural, estes assuntos foram declarados fora do escopo
desta entrega: programa de fidelidade e cupons, marketplace de mercado (não-restaurantes),
precificação dinâmica da taxa de entrega, atendimento ao cliente (*help desk*) e o aplicativo
interno de gestão de parceiros. Todos existem no produto real; nenhum altera as decisões
estruturais analisadas aqui.

## Perguntas que o briefing deixa em aberto

Registradas por honestidade — em um projeto real seriam levadas ao cliente antes de fechar a
arquitetura:

1. Qual o prejuízo financeiro estimado por hora de indisponibilidade no horário de pico? A resposta
   calibraria diretamente a decisão sobre multi-região.
2. Há exigência contratual de SLA com os restaurantes parceiros?
3. Qual o volume de dados históricos que precisa ficar consultável no painel do restaurante?
4. A expansão para novas cidades no ano que vem está confirmada? Isso afeta a escolha da chave de
   particionamento do banco de pedidos.
