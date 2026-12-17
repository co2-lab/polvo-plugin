---
name: board
description: "Show and manage a Polvo Cloud project's boards and roadmap - the repository board kept by Anchors, the Polvo boards managed in the cloud, their cards, tasks and issues, and the plans and phases of the roadmap. Use when the user asks about a project's board, kanban, cards, tasks, backlog, plans, phases, roadmap, forecast, or wants to create or change a Polvo board or card. / Ver e gerir os boards e o roadmap de um projeto no Polvo Cloud. Use quando a pessoa perguntar do board, do kanban, dos cards, das tarefas, dos planos, das fases ou do roadmap, ou quiser criar ou mudar um board ou card do Polvo."
---

# A project's boards and roadmap

## English

Every tool takes `project` as the project's name, key or id; `list_projects` lists them.

### Two kinds of board

- **The repository board** reflects Anchors and the repository's issues; the repository is the truth.
  It is read-only in Polvo Cloud and is never edited or deleted there. Without `board`, the card tools
  work on it.
- **Polvo boards** live in the cloud: columns, cards and data, every change audited. Each has a key of
  2 to 5 capital letters (such as `DSG`) and cards coded `DSG-1`, `DSG-2`... Keys and codes are never
  reused. Pass `board` (the id or the key) to the card tools to work on one.

### Reading

1. `list_boards`: the repository board first, then the Polvo boards with key, columns, the agents
   switch and the version.
2. `project_board`: the whole repository board (cards, workflow, columns, transitions, time and block of
   each card); with `board`, a Polvo board with each card's version.
3. `list_cards` (filter by `column`, or `doubts: true` for cards with a question) and `read_card` for one
   card with its trail.
4. `list_tasks` and `list_issues` (findings, bugs, decisions), for one plan or all.
5. `project_roadmap`: plans and phases with planned, baseline and actual dates, tasks, dependencies,
   versions, milestones and the forecast. If it is missing, the answer says why: tell the user.
6. `project_status` for the progress and mode in one look.

Summarise as the user asked: a board by column with counts and blocked or waiting cards first; a roadmap
by plan and phase with what is late against the baseline.

### Changing

- Polvo boards: `create_board` (name, key, template `standard`, `repository` or `custom`; it starts with
  the agents switch off), `update_board` (name, description, `agents`: whether `claim_next_card` may take
  its cards), `archive_board`, `restore_board`, `set_columns` (cards of removed columns go where `moves`
  says), `create_card`, `update_card`, `move_card`.
- The calls that change a Polvo board or card carry the `version` you read. If the server reports a
  conflict, read again, show the user what changed, and only then retry.
- On the repository board, moving cards is the agents' work through Anchors (`claim_next_card`,
  `move_card`, `finish_card`); call these only when the user explicitly asks.

### When to ask for confirmation

Reading needs no confirmation. Create, change, move, archive or restore only what the user asked for,
saying in one line what you are about to do. `delete_board`, `delete_card` and `discard_card` are
destructive: show the board or card (name, key or code, how many cards go with a board), say that the
key or code is never reused, and wait for an explicit yes. `delete_board` also needs the board's exact
name, and only admins may delete. Turning the agents switch on lets agents take cards: confirm it too.

## Português

Toda ferramenta recebe `project` com o nome, a chave ou o id do projeto; `list_projects` lista os
projetos.

### Dois tipos de board

- **O board do repositório** reflete o Anchors e as issues do repositório; a verdade é o repo. No Polvo
  Cloud ele é só leitura, nunca é editado nem excluído. Sem `board`, as ferramentas de card agem nele.
- **Os boards do Polvo** moram no cloud: colunas, cards e dados, com toda mudança na auditoria. Cada um
  tem uma chave de 2 a 5 letras maiúsculas (como `DSG`) e cards `DSG-1`, `DSG-2`... Chave e código nunca
  voltam a ser usados. Passe `board` (o id ou a chave) às ferramentas de card para agir num deles.

### Ler

1. `list_boards`: o board do repositório primeiro, depois os do Polvo com a chave, as colunas, o
   interruptor dos agentes e a versão.
2. `project_board`: o board do repositório inteiro (cards, workflow, colunas, transições, tempo e
   bloqueio de cada card); com `board`, um board do Polvo com a versão de cada card.
3. `list_cards` (filtre por `column`, ou `doubts: true` para os cards com dúvida) e `read_card` para um
   card com a trilha.
4. `list_tasks` e `list_issues` (achados, bugs, decisões), de um plano ou de todos.
5. `project_roadmap`: os planos e as fases com o planejado, a linha de base e o real, as tarefas, as
   dependências, as versões, os marcos e a previsão. Se não houver, a resposta diz por quê: conte isso.
6. `project_status` para o progresso e o modo de uma vez.

Resuma como a pessoa pediu: o board por coluna, com as contagens e primeiro os cards bloqueados ou
esperando; o roadmap por plano e fase, com o que está atrasado em relação à linha de base.

### Mudar

- Boards do Polvo: `create_board` (nome, chave, modelo `standard`, `repository` ou `custom`; nasce com o
  interruptor dos agentes desligado), `update_board` (nome, descrição, `agents`: se `claim_next_card`
  pode pegar cards dele), `archive_board`, `restore_board`, `set_columns` (os cards das colunas que saem
  vão para onde `moves` diz), `create_card`, `update_card`, `move_card`.
- As chamadas que mudam um board ou card do Polvo levam a `version` lida. Se o servidor acusar conflito,
  leia de novo, mostre à pessoa o que mudou e só então tente outra vez.
- No board do repositório, quem move os cards são os agentes pelo Anchors (`claim_next_card`,
  `move_card`, `finish_card`); chame essas só quando a pessoa pedir explicitamente.

### Quando pedir confirmação

Ler não pede confirmação. Crie, mude, mova, arquive ou restaure só o que a pessoa pediu, dizendo numa
linha o que vai fazer. `delete_board`, `delete_card` e `discard_card` são destrutivas: mostre o board ou
o card (nome, chave ou código, quantos cards vão junto com um board), diga que a chave ou o código não
volta a ser usado e espere um sim explícito. `delete_board` pede ainda o nome exato do board, e só admin
exclui. Ligar o interruptor dos agentes deixa os agentes pegarem cards: confirme isso também.
