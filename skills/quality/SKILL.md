---
name: quality
description: "Report the Quality of a Polvo Cloud project - Anchors gates and what fails, long runs, progress trend, divergences and pending findings, and the state of pull requests and pipelines. Use when the user asks how a project is doing, about gates, checks, CI, failing pipelines, divergences, findings, bugs or what is pending. / A Qualidade de um projeto no Polvo Cloud - gates, divergências, pendências, PRs e pipelines. Use quando a pessoa perguntar dos gates, dos checks, do CI, das divergências ou do que está pendente."
---

# Quality: gates, divergences and pending work

## English

All tools here only read. Each takes `project` (name, key or id).

1. `project_quality`: the gates with their result, the long runs and the progress trend. Lead with what
   fails or got worse; one line per gate that is not green, with its reason.
2. `project_status`: the Anchors state of the default branch (progress, mode, gates) and which copy sent
   it. If it is old or from an unexpected copy, say so; `project_copies` shows every copy and its last
   state, and other project tools accept `machine_id` and `path` to look at one copy.
3. Divergences and pending work: `list_issues` gives findings, bugs and decisions, for one plan or all;
   `list_tasks` gives the tasks. Group what is open by plan; give counts first, then the items that
   block something.
4. Code flow: `project_pull_requests` (state, review, checks, whether the branch flow allows it),
   `project_pipelines` (running, failed or passed, with the reason of a failure) and `project_branches`.
5. Questions waiting for a person are also pending work: `list_cards` with `doubts: true` (see the
   `questions` skill).

Give a short verdict first (green, attention, red) and then the evidence. Do not invent causes: quote the
reason the tool returns.

### When to ask for confirmation

These tools never change anything, so no confirmation is needed. If the user then wants to act (re-run,
move a card, open a session to fix something), switch to the matching skill and follow its confirmation
rules.

## Português

Todas as ferramentas aqui só leem. Cada uma recebe `project` (nome, chave ou id).

1. `project_quality`: os gates com o resultado, as execuções longas e a tendência do progresso. Comece
   pelo que falha ou piorou; uma linha por gate que não está verde, com o motivo.
2. `project_status`: o estado do Anchors da branch padrão (progresso, modo, gates) e de que cópia veio.
   Se estiver velho ou vier de uma cópia inesperada, diga; `project_copies` mostra todas as cópias e o
   último estado de cada uma, e as outras ferramentas de projeto aceitam `machine_id` e `path` para olhar
   uma cópia.
3. Divergências e pendências: `list_issues` traz os achados, os bugs e as decisões, de um plano ou de
   todos; `list_tasks` traz as tarefas. Agrupe o que está aberto por plano; primeiro as contagens, depois
   os itens que bloqueiam algo.
4. O fluxo do código: `project_pull_requests` (estado, revisão, checks, se o fluxo de branches permite),
   `project_pipelines` (rodando, com falha ou aprovadas, com o motivo da falha) e `project_branches`.
5. Dúvidas esperando uma pessoa também são pendência: `list_cards` com `doubts: true` (veja a skill
   `questions`).

Dê primeiro um veredito curto (verde, atenção, vermelho) e depois a evidência. Não invente causas: cite o
motivo que a ferramenta devolve.

### Quando pedir confirmação

Estas ferramentas nunca mudam nada, então não pedem confirmação. Se a pessoa quiser agir depois (mover
um card, abrir uma sessão para corrigir algo), passe para a skill certa e siga as regras de confirmação
dela.
