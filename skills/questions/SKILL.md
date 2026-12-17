---
name: questions
description: "Find and answer what the AI agents on Polvo Cloud are waiting on - questions left on board cards and permission requests from running sessions. Use when the user asks whether the agents need them, what is blocked waiting for a person, or wants to answer a card's question or approve or deny a permission. / Achar e responder o que os agentes do Polvo Cloud esperam - as dúvidas nos cards e os pedidos de permissão das sessões. Use quando a pessoa perguntar se os agentes precisam dela ou quiser responder uma dúvida ou um pedido de permissão."
---

# Answering the agents' questions

## English

The agents wait for a person in two ways.

### Questions on cards

1. For each project (`list_projects`), call `list_cards` with `doubts: true`; add `board` for a Polvo
   board. Each card shows its question and whether it was already answered.
2. Call `read_card` on the one the user picks: show the question, the context in the card's brief and
   trail, and the options the agent offered, if any.
3. `answer_card` records the answer **in the user's name**. Send the user's own decision: if they gave
   it in their words, send it as they said it; if you drafted or rephrased it, show the final text and
   wait for their yes. After the answer the card goes back to its column and waits for the agent.
4. `release_decided` is the agent's step after the answer became a rule; do not call it for the user.

### Permission requests from sessions

1. `list_permission_requests` lists the requests waiting, with the session, what the agent wants to do
   and its options.
2. Show each one plainly: the machine and session, the command or file, and the options.
3. `answer_permission` (with `session_id`, `request_id` and an `option_id`, or no option to deny) is
   destructive: it lets an agent act on a machine. Always wait for the user's explicit choice of option
   for that request; never approve on your own, and never approve several at once without the user
   naming them.

### Questions in the portal's AI conversations

`list_conversations` and `read_conversation` show the user's conversations with the portal AI and the
tools in them that wait for confirmation. Those are confirmed in the Polvo Cloud portal, not here: give
the user the conversation's title and tell them where to confirm.

### When to ask for confirmation

Listing and reading need none. `answer_card` changes the card in the user's name: confirm any text you
wrote. `answer_permission` is destructive: confirm every time, request by request.

## Português

Os agentes esperam uma pessoa de dois jeitos.

### Dúvidas nos cards

1. Para cada projeto (`list_projects`), chame `list_cards` com `doubts: true`; ponha `board` para um
   board do Polvo. Cada card mostra a dúvida e se já foi respondida.
2. Chame `read_card` no que a pessoa escolher: mostre a dúvida, o contexto no resumo e na trilha do card
   e as opções que o agente deu, se houver.
3. `answer_card` grava a resposta **em nome da pessoa**. Mande a decisão dela: se ela disse com as
   palavras dela, mande como disse; se você redigiu ou reescreveu, mostre o texto final e espere o sim.
   Depois da resposta o card volta à coluna e espera o agente.
4. `release_decided` é o passo do agente depois que a resposta virou regra; não chame por ela.

### Pedidos de permissão das sessões

1. `list_permission_requests` lista os pedidos esperando, com a sessão, o que o agente quer fazer e as
   opções.
2. Mostre cada um com clareza: a máquina e a sessão, o comando ou o arquivo, e as opções.
3. `answer_permission` (com `session_id`, `request_id` e um `option_id`, ou sem opção para negar) é
   destrutiva: deixa um agente agir numa máquina. Espere sempre a escolha explícita da pessoa para
   aquele pedido; nunca aprove por conta própria, nem vários de uma vez sem que ela os nomeie.

### Dúvidas nas conversas com a IA do portal

`list_conversations` e `read_conversation` mostram as conversas da pessoa com a IA do portal e as
ferramentas que esperam confirmação nelas. Essas se confirmam no portal do Polvo Cloud, não aqui: dê o
título da conversa e diga onde confirmar.

### Quando pedir confirmação

Listar e ler não pedem. `answer_card` muda o card em nome da pessoa: confirme qualquer texto que você
escreveu. `answer_permission` é destrutiva: confirme sempre, pedido a pedido.
