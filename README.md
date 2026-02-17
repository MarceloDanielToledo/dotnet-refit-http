# .NET HTTP Communication Skill

A reusable Agent Skill for creating robust HTTP clients in .NET using **Refit**, **Polly**, and **Records**.

## Features
- **Refit Integration**: Defines HTTP clients as clean interfaces.
- **Resilience**: Implements standard resilience patterns (Retry, Circuit Breaker) via `Microsoft.Extensions.Http.Resilience`.
- **Modern C#**: Enforces `records` for immutable DTOs and best practices.

## Installation

Prerequisite: [Install skills CLI](https://github.com/instruction-sh/skills)

```bash
# Add this repository as a skill source
npx skills add https://github.com/MarceloDanielToledo/dotnet-refit-http
```

## Usage

When asking your AI agent to implement an external API client, use the prompt:

> "Create a client for the External User API using the **dotnet-refit-http** skill."

The agent will follow the patterns defined in `skills/refit/SKILL.md`.

## Content
- [Refit & Resilience Skill](skills/refit/SKILL.md)
