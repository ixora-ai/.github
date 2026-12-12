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

> [!NOTE]
> 🎉 **ixora was recently open sourced!** Issues and pull requests are welcome.

> [!WARNING]
> **Experimental project. Not for production use.**
>
> ixora is an experimental open source project. Its design, interfaces and behavior can change at any time, without notice.

## What ixora is

ixora is a fully functioning, self-hosted agent runtime for databases. With it you can build an agent, deploy it, run it against the databases your applications already use, and manage it as it becomes part of your existing workloads. The agents do their work through SQL, which is why ixora can work with Postgres, MySQL, SQLite, IBM i and [many other databases](https://ixora-docs.mintlify.app/features/supported-databases). ixora is built on [Agno AgentOS](https://docs.agno.com/agent-os/introduction).

ixora is also an experiment, and it started on IBM i. The project began with one question: what does it take to build an agent runtime for the IBM i system, and what could that runtime look like? ixora now asks the same question about databases in general. The [background](https://ixora-docs.mintlify.app/home/background) page tells the full story.

## Set it up with a coding agent

Paste this prompt into a coding agent, such as Claude Code, IBM Bob or Cursor:

```text
Set up Ixora on this machine. Download
https://github.com/ixora-ai/ixora/releases/latest/download/setup.md
with curl, read the whole file, and follow it exactly.
```

The agent installs the CLI, downloads the latest release into `~/ixora` and starts the instance. It then gives you the commands that create the admin user and sign the CLI in, so you type the admin password yourself. The [installation guide](https://ixora-docs.mintlify.app/home/installation) covers the other ways to install, and the [quickstart](https://ixora-docs.mintlify.app/home/quickstart) takes you from a running instance to your first agent.

## Where to go next

- [**Build your first agent**](https://ixora-docs.mintlify.app/guides/build/first-agent): write SQL tools, preview the change, and apply it.
- [**Dash**](https://github.com/ixora-ai/ixora-dash): a demo data team for ixora, with an Analyst and an Engineer agent that answer questions about a sample company in Postgres.
- [**Cookbook**](https://github.com/ixora-ai/cookbook): example agents and teams for Postgres, MySQL and SQLite.
- [**IBM i examples**](https://github.com/ixora-ai/ibmi-examples): example agents and a team for IBM i.
