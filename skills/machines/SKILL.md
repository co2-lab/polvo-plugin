---
name: machines
description: "See the machines of a Polvo Cloud organization, which are online and how loaded they are, and where each project is checked out. Use when the user asks about their machines, computers, servers, load, capacity or which machine is free on Polvo Cloud. / Ver as máquinas da organização no Polvo Cloud, quais estão online, a carga de cada uma e onde cada projeto está. Use quando a pessoa perguntar das máquinas, da carga ou de qual máquina está livre."
---

# Machines and load

## English

1. Call `list_machines`. Each machine comes with `online` and, when it is online and reported it, `load`
   for the last minute. Show a short table: name, online or offline, load. Point out the busiest and the
   freest online machine when the user wants to pick one.
2. To know what is running on a machine, call `list_sessions` with its `machine_id` (see the `sessions`
   skill).
3. To know which projects are on a machine and on which branch, call `list_projects` and then
   `project_copies` for the project: it gives the machine, the path, the open branch and whether the copy
   is the collector.
4. To find a machine, project or session by part of its name, use `search`.
5. Screen of a machine: `screenshot` only reads (one PNG). `scroll` changes the screen; `click`, `type`
   and `key` are destructive.

Never guess a machine's state: if `list_machines` does not show it, say so.

### When to ask for confirmation

Read tools (`list_machines`, `list_sessions`, `list_projects`, `project_copies`, `search`,
`screenshot`) need no confirmation. Use `scroll` only when the user asked to move the screen. Before
`click`, `type` or `key`, which the server marks as destructive, tell the user the machine, the exact
point or text and what you expect to happen, and wait for an explicit yes, every time.

## Português

1. Chame `list_machines`. Cada máquina vem com `online` e, quando está online e mandou, `load`, a carga
   do último minuto. Mostre uma tabela curta: nome, online ou não, carga. Aponte a mais ocupada e a mais
   livre entre as online quando a pessoa quiser escolher uma.
2. Para saber o que roda numa máquina, chame `list_sessions` com o `machine_id` dela (veja a skill
   `sessions`).
3. Para saber que projetos estão numa máquina e em que branch, chame `list_projects` e depois
   `project_copies` do projeto: ele traz a máquina, o caminho, a branch aberta e se a cópia é a coletora.
4. Para achar uma máquina, um projeto ou uma sessão por parte do nome, use `search`.
5. Tela da máquina: `screenshot` só lê (um PNG). `scroll` muda a tela; `click`, `type` e `key` são
   destrutivas.

Nunca suponha o estado de uma máquina: se `list_machines` não a mostra, diga isso.

### Quando pedir confirmação

As ferramentas de leitura (`list_machines`, `list_sessions`, `list_projects`, `project_copies`,
`search`, `screenshot`) não pedem confirmação. Use `scroll` só quando a pessoa pediu para mexer na tela.
Antes de `click`, `type` ou `key`, que o servidor marca como destrutivas, diga a máquina, o ponto ou o
texto exato e o que você espera que aconteça, e espere um sim explícito, toda vez.
