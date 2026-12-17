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
  the organization and the permissions; nothing is stored in this plugin, and you can revoke the access
  at any time in the Polvo Cloud portal.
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
  organização e as permissões; nada fica guardado neste plugin, e o acesso pode ser revogado a qualquer
  momento no portal do Polvo Cloud.
- **Seis skills**, em português e em inglês, que ensinam o Claude a usar bem as ferramentas: as máquinas
  e a carga (`/polvo:machines`); as sessões e o que cada uma faz (`/polvo:sessions`); os boards e o
  roadmap de um projeto (`/polvo:board`); a Qualidade (`/polvo:quality`); as dúvidas e os pedidos de
  permissão dos agentes (`/polvo:questions`); abrir uma sessão numa máquina e acompanhar
  (`/polvo:open-session`).

Toda skill manda o Claude ler à vontade, agir só quando você pediu aquela ação e pedir a sua confirmação
explícita antes de qualquer ferramenta que o Polvo Cloud marca como destrutiva (por exemplo rodar um
comando, digitar num terminal, responder um pedido de permissão, encerrar uma sessão ou excluir um card).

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
