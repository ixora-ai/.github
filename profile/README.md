<p align="center">
  <a href="https://ixora-docs.mintlify.app">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ixora-ai/assets/main/ixora-wordmark-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ixora-ai/assets/main/ixora-wordmark-light.svg">
      <img src="https://raw.githubusercontent.com/ixora-ai/assets/main/ixora-wordmark-light.svg" alt="ixora" width="320">
    </picture>
  </a>
</p>

<p align="center">
  <b>An agent runtime for databases</b>
</p>

<div align="center">
  <a href="https://ixora-docs.mintlify.app/home/what-is-ixora">Read Docs</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ixora-ai/ixora">ixora</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ixora-ai/ixora-cli">ixora CLI</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ixora-ai/cookbook">Cookbook</a>
</div>

> [!WARNING]
> **Experimental project. Not for production use.**
>
> ixora is an experimental open source project. Its design, interfaces and behavior can change at any time, without notice.

## What ixora is

ixora is a self-hosted runtime for agents that work on databases. You write an agent as a YAML manifest that names its databases, its SQL tools and its instructions, apply it with the `ixora` CLI, and then run it, schedule it and manage it on your own instance. Agents work through SQL, so the database login an agent uses decides what it can read and change. ixora supports Postgres, MySQL, SQLite, IBM i and the other databases of [MCP Toolbox for Databases](https://github.com/googleapis/genai-toolbox), and it is built on [Agno AgentOS](https://docs.agno.com/agent-os/introduction).

ixora started on IBM i. It began as an attempt to build an agent runtime for the IBM i system, and the same design works for any database that an agent can reach through SQL. The [background](https://ixora-docs.mintlify.app/home/background) page tells that story.

## Quickstart

Install an instance and the CLI, add a model, connect a database, and run an agent:

```bash
curl -fsSL https://github.com/ixora-ai/ixora/releases/latest/download/install.sh | sh
ixora models providers add anthropic
ixora connections add shop_ro --type postgres --host db.example.com --database shop --user shop_ro
ixora agents init shop-assistant --source-type postgres
ixora agents apply ./shop-assistant
ixora agents run shop-assistant 'Which three products sold the most units?'
```

The [installation guide](https://ixora-docs.mintlify.app/home/installation) and the [quickstart](https://ixora-docs.mintlify.app/home/quickstart) walk through each step.

## Where to go next

- [**Build your first agent**](https://ixora-docs.mintlify.app/guides/build/first-agent): write SQL tools, preview the change, and apply it.
- [**Cookbook**](https://github.com/ixora-ai/cookbook): example agents and teams for Postgres, MySQL and SQLite.
- [**IBM i examples**](https://github.com/ixora-ai/ibmi-examples): example agents and a team for IBM i.
