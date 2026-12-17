---
name: sessions
description: "List the agent and shell sessions of a Polvo Cloud organization and explain what each one is doing, from its recent events and screen. Use when the user asks what their agents or sessions are doing, which are idle, stuck or waiting, or wants a status of the work in progress. / Listar as sessões de agentes e de shell no Polvo Cloud e dizer o que cada uma está fazendo. Use quando a pessoa perguntar o que os agentes ou as sessões estão fazendo, quais estão paradas ou esperando."
---

# Sessions and what each one is doing

## English

1. Call `list_sessions` (all machines, or one `machine_id`). Sessions opened by hand on a machine come
   apart and are read-only: you can read them, not drive them.
2. For each session the user cares about, call `read_events` with a small `limit` (for example 50) and
   summarise in one or two lines: the agent (`claude-code`, `codex`, `antigravity` or `shell`), the
   machine and folder, what it was asked, what it did last, and whether it is working, idle, or waiting.
   Keep the `cursor` you got so a later call reads only what is new.
3. For a shell session, `read_screen` gives the terminal as text.
4. Call `list_permission_requests`: a session waiting for a permission is blocked. Report it and offer
   the `questions` skill.
5. To wait for a session, use `wait_for` with `until` set to `turn_end`, `pattern` (with `pattern`) or
   `quiet` (with `quiet_seconds`), and a `timeout_seconds` of at most 600.

Summarise; do not paste long event logs unless asked.

### When to ask for confirmation

Reading (`list_sessions`, `read_events`, `read_screen`, `wait_for`, `list_permission_requests`) needs
no confirmation. `send_prompt` gives work to an idle agent: do it only when the user asked for that
prompt, and show the text you will send if you wrote it yourself. `send_input` (typing into a shell),
`answer_permission` and `close_session` are destructive: name the session and the exact text, option or
effect, and wait for an explicit yes before each one.

## Português

1. Chame `list_sessions` (todas as máquinas, ou uma `machine_id`). As sessões abertas à mão numa máquina
   vêm à parte e são só de leitura: dá para ler, não para conduzir.
2. Para cada sessão que interessa, chame `read_events` com um `limit` pequeno (por exemplo 50) e resuma
   em uma ou duas linhas: o agente (`claude-code`, `codex`, `antigravity` ou `shell`), a máquina e a
   pasta, o que pediram, o que fez por último e se está trabalhando, ociosa ou esperando. Guarde o
   `cursor` recebido para a próxima leitura trazer só o que é novo.
3. Numa sessão de shell, `read_screen` traz o terminal como texto.
4. Chame `list_permission_requests`: a sessão que espera uma permissão está parada. Diga isso e ofereça
   a skill `questions`.
5. Para esperar uma sessão, use `wait_for` com `until` em `turn_end`, `pattern` (com `pattern`) ou
   `quiet` (com `quiet_seconds`), e `timeout_seconds` de no máximo 600.

Resuma; não cole logs longos de eventos sem que peçam.

### Quando pedir confirmação

Ler (`list_sessions`, `read_events`, `read_screen`, `wait_for`, `list_permission_requests`) não pede
confirmação. `send_prompt` dá trabalho a um agente ocioso: faça só quando a pessoa pediu aquele prompt, e
mostre o texto se foi você quem o escreveu. `send_input` (digitar num shell), `answer_permission` e
`close_session` são destrutivas: diga a sessão e o texto, a opção ou o efeito exato, e espere um sim
explícito antes de cada uma.
