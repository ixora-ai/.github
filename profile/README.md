<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ixora-ai/assets/main/ixora-wordmark-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ixora-ai/assets/main/ixora-wordmark-light.svg">
    <img src="https://raw.githubusercontent.com/ixora-ai/assets/main/ixora-wordmark-light.svg" alt="ixora" width="320">
  </picture>
</p>

<p align="center"><strong>A multi-agent runtime for IBM i</strong></p>

> [!WARNING]
> **Experimental project. Not for production use.**
>
> ixora is an experimental open source project. It is an attempt to build an agent runtime for the IBM i system.
>
> - ixora is not designed for production use, and it is not intended for production use.
> - Use ixora to experiment with agentic concepts and to explore them. These concepts include the agent lifecycle, agent identity, authentication, permissions and guardrails.
> - The software is provided "as is", use it at your own risk.
> - The design, the interfaces and the behavior can change at any time, without notice.

<!-- Outline only. Each section has a note on what it covers. The text comes from the "Ixora Org Readme" doc. -->

## What ixora is

ixora is a fully functioning agent runtime for IBM i. You can build an agent, deploy it, run it against an IBM i system, and manage it. The agents do their work on IBM i through SQL. ixora is built on [Agno AgentOS](https://docs.agno.com/agent-os/introduction).

ixora is also an experiment. The project asks one question: what does it take to build an agent runtime for the IBM i system, and what can that runtime look like? ixora is one attempt at an answer.

To answer the question, the project works through the full agent lifecycle on a real system:

- How an agent is defined, built and changed.
- Which identity an agent has on IBM i, and how it authenticates.
- What an agent is permitted to do, and which guardrails apply to it.
- How agents are deployed, run, observed and managed for more than one user.

### What to expect

ixora works end to end, but it is not a finished product. These are the known limits:

- **The product surface is rough.** The commands, the configuration and the user interface work. They can be much simpler and more consistent than they are today.
- **Many features are not hardened.** This applies most to how agents are built and to how more than one user is managed.
- **The scope is wide.** ixora has many features, because the project explores many ideas. Not all of the features are necessary, and some of them can be removed.

## Background

_Where the project came from: the first text-to-SQL agents over Mapepire, then IBM i Services as a typed SQL interface to the system, then ixora as the runtime around agents that use SQL._

## How it works

_The three parts: the runtime (agent API, web UI, Postgres), the `ixora` CLI, and the agent skills. One diagram._

## Declarative data agents: the agent manifest

_An agent is a YAML manifest. What a manifest declares: instructions, model, IBM i tools, skills, knowledge and learning. One manifest example and the `ixora agents apply` command._

### Profiles

_A profile is a named slot for the IBM i user profile an agent runs as. The manifest declares the slots, and you bind a stored connection to each one._

### External MCP servers

_An agent can use tools from external MCP servers. The manifest names the server and the tools._

## Interfaces

_How people and software reach the agents: the AgentOS API, the MCP endpoint, and Slack (status to confirm). One diagram and two API examples._

## Future directions

_Product direction. Empty in the doc._

## Links

_Docs, quickstart and repositories. To decide: most repositories are private today._
