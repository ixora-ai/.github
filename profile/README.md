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
  <b>A multi-agent runtime for databases</b>
</p>

<div align="center">
  <a href="https://ixora-docs.mintlify.app/home/what-is-ixora">Read Docs</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ixora-ai/ixora">ixora</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ixora-ai/ixora-cli">ixora CLI</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ixora-ai/ixora-dash">Dash demo</a>
</div>

> [!WARNING]
> **Experimental project. Not for production use.**
>
> ixora is an experimental open source project for exploring agentic concepts on IBM i. It is provided "as is", and its design, interfaces and behavior can change at any time, without notice.

## See it run: Dash

[**ixora-dash**](https://github.com/ixora-ai/ixora-dash) is the demo to start with. It is [Agno's Dash](https://github.com/agno-agi/dash), a data team that learns as it works, rebuilt as files that you apply to an ixora instance with the `ixora` CLI. An Analyst agent answers questions about a sample company with SQL, and an Engineer agent builds the views that make recurring questions faster. A leader routes each question to one of them.

One script sets it up on a local instance, and then you ask questions:

```bash
scripts/setup.sh
ixora teams run dash 'What is our current MRR, and how does it split by plan?'
```

The demo shows most of what an ixora agent is made of:

- **Agents and a team as manifests.** Each agent is a YAML file with its instructions, sources and tools, and the team is a third file that names its members.
- **Two databases as sources.** The company's data is in Postgres, and the team's context is in MongoDB, where a text index gives word search without an embedding model.
- **Approval for writes.** A person approves each SQL statement the Engineer runs and each query the Analyst saves.
- **Learning.** A saved query is found by the next question like it.

Everything runs locally in containers. The only call that leaves the machine goes to the model.

## What ixora is

ixora is a fully functioning, self-hosted agent runtime for IBM i. You build an agent, deploy it, run it against an IBM i system, manage it, and integrate it into existing workloads and applications. The agents do their work on IBM i through SQL. ixora is built on [Agno AgentOS](https://docs.agno.com/agent-os/introduction).

ixora is also an experiment. The project asks one question: what does it take to build an agent runtime for the IBM i system, and what can that runtime look like? ixora is one attempt at an answer.

## Start here
- [**Install ixora**](https://ixora-docs.mintlify.app/home/installation): Start a local ixora instance and sign the CLI in.
- [**Quickstart**](https://ixora-docs.mintlify.app/home/quickstart): Choose a model, add an IBM i connection and run your first agent.
