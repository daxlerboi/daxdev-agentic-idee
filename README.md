# DaxDev — Agentic IDE

DaxDev is an AI-assisted development workspace designed to bring coding projects, model conversations, tools, and reviewable agent workflows into one place.

## Project goals

- Work with coding projects and their files in a single workspace.
- Use configurable AI model providers for coding assistance.
- Connect external tools through MCP (Model Context Protocol).
- Give the agent access to enabled tools so it can assist with multi-step development tasks.
- Keep proposed changes reviewable before accepting them.
- Support project context and conversation memory to make work across a project more coherent.

## Intended capabilities

- **Project workspace:** organize projects and work with project files.
- **AI conversations:** select a model/provider for a conversation and use it for development assistance.
- **Agent and tool integration:** manage MCP connections and enabled server tools.
- **Change review:** inspect proposed edits before applying them.
- **Project context:** retain useful project and conversation context.

Actual functionality depends on the current application build, configured model providers, and connected MCP servers.

## Configuration

Keep credentials and private configuration out of Git.

1. Copy `.env.example` to `.env` in your local development environment.
2. Fill in the values required by the application and the services you choose to connect.
3. Never commit your real `.env` file, API keys, OAuth secrets, access tokens, or other credentials.

The exact environment variables depend on the current application setup; check the source code and provider documentation before adding values.

## Development status

DaxDev is an actively evolving project. Features, setup instructions, and architecture may change as development continues. This README describes the project direction and should be updated alongside the implementation.

## Security

- Do not commit secrets or real environment files.
- Use least-privilege credentials for external services.
- Review agent-proposed changes before applying them.
- Only connect MCP servers and tools you trust.

## License

No license has been specified yet. All rights are reserved by default unless a license is added to this repository.
