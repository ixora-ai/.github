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
> - ixora is not designed for production use, and it is not intended for production use. Do not use it to run production workloads, and do not connect it to a production system.
> - Use ixora to experiment with agentic concepts and to explore them. These concepts include the agent lifecycle, agent identity, authentication, permissions and guardrails.
> - The software is provided "as is", without warranty of any kind. You use it at your own risk.
> - The design, the interfaces and the behavior can change at any time, without notice.

<!-- Outline only. Each section has a note on what it covers. The text comes from the "Ixora Org Readme" doc. -->

## Intro

_What ixora is, in two or three sentences: an open source agent runtime for IBM i (Db2 for i), built on Agno AgentOS._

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
