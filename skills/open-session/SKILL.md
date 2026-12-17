---
name: open-session
description: "Open a coding-agent or shell session on one of the user's Polvo Cloud machines, give it work or an Anchors task, and follow it to the end, handling its permission requests with the user. Use when the user asks to start an agent (Claude Code, Codex, Antigravity) or a shell on a machine, run a project's next task, or follow a session until it finishes. / Abrir uma sessão de agente ou de shell numa máquina do Polvo Cloud, dar o trabalho e acompanhar até o fim. Use quando a pessoa pedir para abrir um agente ou um shell numa máquina, rodar a próxima tarefa de um projeto ou acompanhar uma sessão."
---

# Opening a session and following it

## English

### Choose where

1. `list_machines`: only online machines can open a session; prefer the one the user named, else offer
   the least loaded.
2. For a project, `project_copies` gives the machine, path and branch of each copy: use that path as
   `cwd`. Otherwise ask the user for the folder; the machine's policy decides which folders are allowed.

### Open it

3. `open_session` with `machine_id`, `agent` (`claude-code`, `codex`, `antigravity` or `shell`) and
   `cwd`. `credentials` optionally names vault credentials for this session; without any, the agent uses
   the machine's local login. Say which machine, folder, agent and credentials you will use before you
   open it.
4. For an Anchors task, `dispatch_task` is better: the machine reserves exactly that task and opens the
   session with its prompt, or returns Anchors' refusal with the reason (`list_tasks` shows the tasks).

### Give it work and follow it

5. `send_prompt` sends the user's request to the idle agent. Show the prompt if you wrote it.
6. Follow with `wait_for` (`until`: `turn_end`, `pattern` or `quiet`; `timeout_seconds` up to 600) and
   `read_events` with the cursor. Report progress in short lines, not raw logs.
7. While waiting, check `list_permission_requests`. A request blocks the agent: show it to the user and
   follow the `questions` skill.
8. When the turn ends, summarise what the agent did and what it says is next. Leave the session open
   unless the user asks to close it.

For a shell session, `send_input` types into the terminal and `read_screen` reads it back. To run one
command without a session, `run_command` then `read_command`.

### When to ask for confirmation

Reading (`list_machines`, `project_copies`, `read_events`, `wait_for`, `read_screen`,
`read_command`) needs none. `open_session`, `dispatch_task` and `send_prompt` start work on a machine:
do them when the user asked for it, stating machine, folder, agent and prompt in one line first.
`run_command`, `send_input`, `answer_permission` and `close_session` are destructive: show the exact
command, text, option or session and wait for an explicit yes each time.

## Português

### Escolher onde

1. `list_machines`: só máquina online abre sessão; prefira a que a pessoa disse, senão ofereça a menos
   carregada.
2. Para um projeto, `project_copies` dá a máquina, o caminho e a branch de cada cópia: use esse caminho
   como `cwd`. Senão, pergunte a pasta; a política da máquina decide que pastas são permitidas.

### Abrir

3. `open_session` com `machine_id`, `agent` (`claude-code`, `codex`, `antigravity` ou `shell`) e `cwd`.
   `credentials` pode nomear credenciais do cofre para esta sessão; sem nenhuma, o agente usa o login
   local da máquina. Diga a máquina, a pasta, o agente e as credenciais antes de abrir.
4. Para uma tarefa do Anchors, `dispatch_task` é melhor: a máquina reserva exatamente essa tarefa e abre
   a sessão com o prompt dela, ou devolve a recusa do Anchors com o motivo (`list_tasks` mostra as
   tarefas).

### Dar o trabalho e acompanhar

5. `send_prompt` manda o pedido da pessoa ao agente ocioso. Mostre o prompt se foi você quem escreveu.
6. Acompanhe com `wait_for` (`until`: `turn_end`, `pattern` ou `quiet`; `timeout_seconds` até 600) e
   `read_events` com o cursor. Conte o andamento em linhas curtas, não em logs crus.
7. Enquanto espera, olhe `list_permission_requests`. Um pedido trava o agente: mostre à pessoa e siga a
   skill `questions`.
8. No fim do turno, resuma o que o agente fez e o que ele diz que vem depois. Deixe a sessão aberta, a
   menos que a pessoa peça para encerrar.

Numa sessão de shell, `send_input` digita no terminal e `read_screen` lê de volta. Para um comando só,
sem sessão, `run_command` e depois `read_command`.

### Quando pedir confirmação

Ler (`list_machines`, `project_copies`, `read_events`, `wait_for`, `read_screen`, `read_command`) não
pede. `open_session`, `dispatch_task` e `send_prompt` começam trabalho numa máquina: faça quando a
pessoa pediu, dizendo antes numa linha a máquina, a pasta, o agente e o prompt. `run_command`,
`send_input`, `answer_permission` e `close_session` são destrutivas: mostre o comando, o texto, a opção
ou a sessão exatos e espere um sim explícito a cada vez.
