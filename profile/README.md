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

ixora is a fully functioning agent runtime for IBM i. You can build an agent, deploy it, run it against an IBM i system, manage it, and integrate it into exisiting workloads and applications. The agents do their work on IBM i through SQL. ixora is built on [Agno AgentOS](https://docs.agno.com/agent-os/introduction).

ixora is also an experiment. The project asks one question: what does it take to build an agent runtime for the IBM i system, and what can that runtime look like? ixora is one attempt at an answer.

To answer the question, the project works through the full agent lifecycle on a real system:

- How an agent is defined, built and changed.
- Which identity an agent has on IBM i, and how it authenticates.
- What an agent is permitted to do, and which guardrails apply to it.
- How agents are deployed, run, observed and managed for more than one user.

### What to expect

ixora works end to end, but it is not a finished product. These are the known limits:

- **The product surface is rough.** The commands, the configuration and the user interface work. They can be much simpler and more consistent than they are today.
- **Many features are not hardened.** This applies most to defining what an agent even is, for ixora agents are "declarative config" 
- **The scope is wide.** ixora has many features, because the project explores many ideas. Not all of the features are necessary, and some of them can be removed.

## How it works

ixora is a self-hosted agent runtime. You deploy it in your own cloud or on-prem, and it connects to your IBM i.

### The agent API is the center

ixora is built around [Agno AgentOS](https://docs.agno.com/agent-os/introduction), which gives agents an HTTP API on FastAPI. Every operation on the platform is a call to this API: you create an agent, run it, read its sessions and traces, and schedule it through the API. This is the main design decision of the project. Each of the other parts is a client of the API.

### The parts

- **Runtime.** A set of containers: the agent API, a web UI, and a Postgres database. The agents run in the agent API, and they reach IBM i over [Mapepire](https://mapepire-ibmi.github.io/).
- **CLI.** The `ixora` CLI is the main surface of the platform. It is a client of the agent API, and it does every task: it manages IBM i connections, builds and manages agents, inspects sessions and traces, and sets up schedules.
- **Agent skills.** Skills teach a code assistant how to use the CLI, so that the code assistant can build agents and operate the platform.

```mermaid
flowchart LR
    coding["Code assistant<br/>with agent skills"]

    subgraph clients["Clients"]
        cli["ixora CLI"]
        mcp["MCP clients"]
        apps["Your apps"]
    end

    subgraph runtime["Ixora runtime"]
        api["Agent API"]
        agents["Agents and teams"]
        db[("Postgres<br/>Sessions, traces, memory, knowledge")]
        ui["Web UI<br/>Chat in the browser"]
    end

    ibmi["IBM i<br/>SQL and CL commands"]

    coding --> cli
    cli --> api
    mcp --> api
    apps --> api
    api --> agents
    api --> db
    api --- ui
    agents -- Mapepire --> ibmi
```

### Driven by code assistants

A code assistant can run a CLI. Because the CLI does every task on the platform, a code assistant can do every task too: it can set up a connection, write and apply an agent, run it, read the trace, and correct the agent. ixora is designed for this. It is a self-hosted agent platform that a person can operate, and that a code assistant can operate for that person.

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

## Background

_Where the project came from: the first text-to-SQL agents over Mapepire, then IBM i Services as a typed SQL interface to the system, then ixora as the runtime around agents that use SQL._

## Links

_Docs, quickstart and repositories. To decide: most repositories are private today._
