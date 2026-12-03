<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ixora-ai/assets/main/ixora-wordmark-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ixora-ai/assets/main/ixora-wordmark-light.svg">
    <img src="https://raw.githubusercontent.com/ixora-ai/assets/main/ixora-wordmark-light.svg" alt="ixora" width="320">
  </picture>
</p>

<p align="center">
  <b>A multi-agent runtime for IBM i</b>
</p>

<div align="center">
  <a href="https://ixora-docs.mintlify.app/home/what-is-ixora">Read Docs</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ixora-ai/ixora">ixora</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ixora-ai/ixora-cli">ixora CLI</a>
</div>

> [!WARNING]
> **Experimental project. Not for production use.**
>
> ixora is an experimental open source project. It is an attempt to build an agent runtime for the IBM i system.
>
> - ixora is not designed for production use, and it is not intended for production use.
> - Use ixora to experiment with agentic concepts and to explore them. These concepts include the agent lifecycle, agent identity, authentication, permissions and guardrails.
> - The software is provided "as is", use it at your own risk.
> - The design, the interfaces and the behavior can change at any time, without notice.

## What ixora is

ixora is a fully functioning, self-hosted agent runtime for IBM i. You build an agent, deploy it, run it against an IBM i system, manage it, and integrate it into existing workloads and applications. The agents do their work on IBM i through SQL. ixora is built on [Agno AgentOS](https://docs.agno.com/agent-os/introduction).

ixora is also an experiment. The project asks one question: what does it take to build an agent runtime for the IBM i system, and what can that runtime look like? ixora is one attempt at an answer.

## Start here

- [**ixora**](https://github.com/ixora-ai/ixora). The runtime: the agent API, the web UI and a Postgres database.
- [**ixora-cli**](https://github.com/ixora-ai/ixora-cli). The `ixora` CLI, the main surface of the platform. It manages IBM i connections, builds and manages agents, inspects sessions and traces, and sets up schedules.
- [**Install ixora**](https://ixora-docs.mintlify.app/home/installation). Start a local ixora instance and sign the CLI in.
- [**Quickstart**](https://ixora-docs.mintlify.app/home/quickstart). Choose a model, add an IBM i connection and run your first agent.
