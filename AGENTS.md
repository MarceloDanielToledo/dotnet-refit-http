# AI Agent Context - dotnet-http-communication-skill

## Repository Purpose
This repository defines a reusable **Agent Skill** (`skills.sh` standard) for creating .NET HTTP clients.
It is NOT a .NET project itself, but a collection of instructions (Markdown) that teach other agents how to write .NET code.

## Key Instructions for Agents
1.  **Do NOT write C# code directly here** unless it's inside a Markdown code block within `skills/`.
2.  **Follow the `skills.sh` format**:
    - `SKILL.md` must have YAML frontmatter.
    - Instructions must be "Prompt-First" (telling the agent what to do).
3.  **Reference Architecture**:
    - We advocate for **Refit** (Interfaces).
    - We advocate for **Microsoft.Extensions.Http.Resilience** (Polly).
    - We advocate for **Records** (DTOs).

## Folder Structure
- `skills/refit/`: The main skill definition.
