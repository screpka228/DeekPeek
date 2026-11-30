# DeekPeek — Project Instructions

## Project identity

DeekPeek is an experimental AI coding platform with a proprietary programming language called CATACBAS.

## Core architecture

- ai/ — AI orchestration and model providers.
- catacbas/ — language implementation.
- translator/ — Python to CATACBAS translation.
- api/ — REST API and backend.
- tests/ — automated tests.
- docs/ — specifications and architecture.

## Development rules

- Read existing code before modifying it.
- Never overwrite another developer's work.
- Use feature branches.
- Never commit secrets or API keys.
- Write tests for new functionality.
- Keep modules independent.
- Document public interfaces.
- Do not silently change CATACBAS syntax.
- Use pull requests for merging into main.
- Never merge untested code.

## Collaboration

Developer A owns CATACBAS, translation and AI generation logic.

Developer B owns backend, API, authentication and provider integrations.

Both developers must coordinate changes to shared interfaces.

## Quality

A feature is not complete until its tests pass and its behavior is documented.
