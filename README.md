# Polvo Cloud plugin for Claude

[Português](#português) · [English](#english)

![Polvo Cloud](assets/icon.png)

## English

This plugin connects Claude to your organization on [Polvo Cloud](https://polvocloud.dev), the place
where a team follows the machines, the coding-agent sessions and the projects it runs with
[Anchors](https://github.com/co2-lab/anchors). With it you can ask Claude, in plain words, things like
"which machines are busy?", "what is each session doing?", "show me the board and the roadmap of this
project", "how is Quality?" or "do the agents have questions for me?", and have Claude open a session on
one of your machines and follow it for you.

### What it contains

- **The Polvo Cloud connector** (`.mcp.json`): the remote MCP server at `https://api.polvocloud.dev/mcp`.
  On first use Claude opens the Polvo Cloud sign-in in your browser (OAuth 2.1 with PKCE). You choose
  the organization and the permissions; nothing is stored in this plugin. To cut the access, disconnect
  Polvo Cloud in Claude.
- **Six skills**, in English and Portuguese, that teach Claude how to use the tools well:

  | Skill | What it covers |
  | --- | --- |
  | `/polvo:machines` | the machines of the organization, online or not, and their load |
  | `/polvo:sessions` | the agent and shell sessions and what each one is doing |
  | `/polvo:board` | a project's boards (the repository board and Polvo boards) and its roadmap |
  | `/polvo:quality` | Quality: gates, long runs, findings, pull requests and pipelines |
  | `/polvo:questions` | the questions the agents left for you and their permission requests |
  | `/polvo:open-session` | opening a session on a machine, giving it work and following it |

Every skill tells Claude to read freely, to act only when you asked for that action, and to ask for your
explicit confirmation before any tool that Polvo Cloud marks as destructive (for example running a
command, typing into a terminal, answering a permission request, closing a session or deleting a card).

### What the tools can do in your name

Besides reading, the Polvo Cloud tools can act in your organization, always with your role and, for the
ones marked destructive, only after you confirm in Claude. In plain words, they can:

- **Run and type on your machines**: run a shell command on one of the organization's enrolled machines,
  inside the directories its policy allows (`run_command`); open an agent or shell session, send it a
  prompt or a key, type into its terminal and close it (`open_session`, `send_prompt`, `send_input`,
  `key`, `close_session`); see a machine's screen and click, scroll or type on it (`click`, `scroll`,
  `type`). These are how you troubleshoot what an agent hit during the project flow; every command goes
  to the organization's audit log.
- **Hand work to agents**: give an agent an Anchors task (`dispatch_task`), let agents take, finish or
  discard Polvo board cards (`claim_next_card`, `finish_card`, `discard_card`, `release_decided`).
- **Send answers on your behalf**: answer an agent's permission request or a question left on a card,
  or ask a person a question (`answer_permission`, `answer_card`, `ask_user`).
- **Create, change and delete project data**: create a project or clone a repository onto a machine
  (`create_project`, `import_repository`); create, edit, move and delete Polvo boards and cards, change
  their columns, archive and restore boards (`create_board`, `update_board`, `set_columns`,
  `archive_board`, `restore_board`, `delete_board`, `create_card`, `update_card`, `move_card`,
  `delete_card`).
- **Change access to secrets**: store, grant, ungrant and revoke vault credentials for machines and
  projects, and request an export of a credential that an admin must authorize in the portal
  (`set_credential`, `grant_credential`, `ungrant_credential`, `revoke_credential`, `export_credential`,
  `read_export`). Secret values are never returned otherwise.

The tools cannot pay, publish anything outside your organization, or reach machines that are not
enrolled in it.

### What it sends and where

The plugin runs no local code, hooks or scripts. Claude calls the tools of the Polvo Cloud MCP server
over HTTPS, at `api.polvocloud.dev`, with the token you granted at sign-in. What each tool can see or
change follows your role in the organization. See the [privacy policy](https://polvocloud.dev/privacidade)
and the [terms](https://polvocloud.dev/termos).

### Install

In Claude Code:

```
/plugin marketplace add co2-lab/polvo-plugin
/plugin install polvo@polvo-cloud
```

You need a Polvo Cloud account. Support: [polvocloud.dev/contato](https://polvocloud.dev/contato).

## Português

Este plugin liga o Claude à sua organização no [Polvo Cloud](https://polvocloud.dev), o lugar onde o
time acompanha as máquinas, as sessões dos agentes de código e os projetos tocados com o
[Anchors](https://github.com/co2-lab/anchors). Com ele você pergunta ao Claude, com as suas palavras,
coisas como "quais máquinas estão ocupadas?", "o que cada sessão está fazendo?", "mostre o board e o
roadmap deste projeto", "como está a Qualidade?" ou "os agentes têm dúvidas para mim?", e pede que ele
abra uma sessão numa das suas máquinas e acompanhe por você.

### O que tem dentro

- **O conector do Polvo Cloud** (`.mcp.json`): o servidor MCP remoto em `https://api.polvocloud.dev/mcp`.
  No primeiro uso o Claude abre o login do Polvo Cloud no navegador (OAuth 2.1 com PKCE). Você escolhe a
  organização e as permissões; nada fica guardado neste plugin. Para cortar o acesso, desconecte o
  Polvo Cloud no Claude.
- **Seis skills**, em português e em inglês, que ensinam o Claude a usar bem as ferramentas: as máquinas
  e a carga (`/polvo:machines`); as sessões e o que cada uma faz (`/polvo:sessions`); os boards e o
  roadmap de um projeto (`/polvo:board`); a Qualidade (`/polvo:quality`); as dúvidas e os pedidos de
  permissão dos agentes (`/polvo:questions`); abrir uma sessão numa máquina e acompanhar
  (`/polvo:open-session`).

Toda skill manda o Claude ler à vontade, agir só quando você pediu aquela ação e pedir a sua confirmação
explícita antes de qualquer ferramenta que o Polvo Cloud marca como destrutiva (por exemplo rodar um
comando, digitar num terminal, responder um pedido de permissão, encerrar uma sessão ou excluir um card).

### O que as ferramentas podem fazer em seu nome

Além de ler, as ferramentas do Polvo Cloud podem agir na sua organização, sempre com o seu papel e, nas
marcadas como destrutivas, só depois que você confirmar no Claude. Em palavras simples, elas podem:

- **Rodar e digitar nas suas máquinas**: rodar um comando no shell de uma máquina cadastrada na
  organização, dentro dos diretórios que a política dela permite (`run_command`); abrir uma sessão de
  agente ou de shell, mandar um prompt ou uma tecla, digitar no terminal e encerrá-la (`open_session`,
  `send_prompt`, `send_input`, `key`, `close_session`); ver a tela de uma máquina e clicar, rolar ou
  digitar nela (`click`, `scroll`, `type`). É assim que você resolve o que um agente encontrou no fluxo
  do projeto; todo comando vai para a auditoria da organização.
- **Entregar trabalho aos agentes**: dar a um agente uma tarefa do Anchors (`dispatch_task`), deixar os
  agentes pegarem, concluírem ou descartarem cards dos boards do Polvo (`claim_next_card`,
  `finish_card`, `discard_card`, `release_decided`).
- **Responder por você**: responder o pedido de permissão de um agente ou a dúvida deixada num card, ou
  perguntar algo a uma pessoa (`answer_permission`, `answer_card`, `ask_user`).
- **Criar, mudar e apagar dados de projeto**: criar um projeto ou clonar um repositório numa máquina
  (`create_project`, `import_repository`); criar, editar, mover e excluir boards e cards do Polvo, mudar
  as colunas, arquivar e restaurar boards (`create_board`, `update_board`, `set_columns`,
  `archive_board`, `restore_board`, `delete_board`, `create_card`, `update_card`, `move_card`,
  `delete_card`).
- **Mudar o acesso a segredos**: guardar, associar, desassociar e revogar credenciais do cofre para
  máquinas e projetos, e pedir a cópia de uma credencial que quem administra precisa autorizar no portal
  (`set_credential`, `grant_credential`, `ungrant_credential`, `revoke_credential`,
  `export_credential`, `read_export`). Fora isso, o valor de um segredo nunca volta.

As ferramentas não pagam nada, não publicam nada fora da sua organização e não alcançam máquinas que
não estejam cadastradas nela.

### O que ele envia e para onde

O plugin não roda código local, hooks nem scripts. O Claude chama as ferramentas do servidor MCP do Polvo
Cloud por HTTPS, em `api.polvocloud.dev`, com o token que você autorizou no login. O que cada ferramenta
vê ou muda segue o seu papel na organização. Veja a [política de privacidade](https://polvocloud.dev/privacidade)
e os [termos](https://polvocloud.dev/termos).

### Instalar

No Claude Code:

```
/plugin marketplace add co2-lab/polvo-plugin
/plugin install polvo@polvo-cloud
```

É preciso ter uma conta no Polvo Cloud. Suporte: [polvocloud.dev/contato](https://polvocloud.dev/contato).

## License

[Elastic License 2.0](LICENSE), like the other public CO2 Lab projects.
