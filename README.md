

<p align="center">
  <img src="assets/mindscout-logo.png" alt="MindScout Logo" width="200">
</p>

<h1 align="center">MindScout</h1>


### Intelligent AI-powered Search & Research Agent

*Find information. Discover knowledge.*

![Python](https://img.shields.io/badge/Python-3.13-blue)
![Telegram](https://img.shields.io/badge/Telegram-MCP-26A5E4)
![OpenAI](https://img.shields.io/badge/OpenAI-Integration-412991)
![OAuth](https://img.shields.io/badge/OAuth-2.0-green)
![Status](https://img.shields.io/badge/Status-Active_Development-orange)

## About

MindScout is a personal AI-powered search and research
agent designed to discover, retrieve, and analyze
information from Telegram using natural-language queries.

The project combines large language models, the Model
Context Protocol (MCP), and intelligent search algorithms
to deliver relevant, evidence-based results.

MindScout is currently being developed as a private,
single-user, non-commercial research project.

## Key Features

- Natural-language search queries
- Autonomous discovery of relevant Telegram sources
- Multi-step intelligent search
- Semantic relevance verification
- Duplicate detection
- Evidence-based results with original message links
- Secure OAuth authentication
- Self-hosted deployment
- Read-only Telegram MCP integration

## Architecture

```mermaid
flowchart TD
    A[Telegram Bot] --> B[Python Search Agent]
    B --> C[OpenAI LLM]
    B --> D[Telegram MCP]
    D --> E[Telegram Sources]
    B --> F[Semantic Verification]
    F --> G[Verified Search Results]
    G --> A
```

## Technology Stack

| Component | Technology |
|---|---|
| Programming language | Python |
| Infrastructure | Debian Linux / VPS |
| AI integration | OpenAI Responses API |
| Telegram integration | Telegram Bot API |
| Tool integration | Model Context Protocol |
| Authentication | OAuth 2.0 |
| Service management | systemd |
| Planned source index | SQLite / FTS5 |

## ChatGPT Integration

A separate local Windows prototype has successfully
demonstrated:

- Sign in with ChatGPT
- OAuth authentication with PKCE
- Encrypted credential storage
- Model discovery
- GPT-6.2 Sol inference
- OAuth token refresh
- End-to-end function calling

Integration of ChatGPT plan usage into the self-hosted
Telegram agent is subject to applicable OpenAI
requirements and approval.

## Development Status

- [x] Telegram MCP integration
- [x] Multi-step AI search engine
- [x] Semantic relevance verification
- [x] Self-hosted bot deployment
- [x] Telegram OAuth recovery
- [x] Local ChatGPT OAuth prototype
- [x] GPT-6.2 Sol inference test
- [x] Function calling validation
- [ ] Improved production diagnostics
- [ ] LLM provider abstraction
- [ ] Self-hosted ChatGPT plan integration
- [ ] Local Telegram source indexing
- [ ] Incremental index synchronization
- [ ] Token and resource optimization
- [ ] Advanced research capabilities

## Privacy and Security

The application is designed for personal use.

Access to the deployed search agent is restricted
to its authorized owner. Telegram MCP operations
are read-only.

Authentication credentials, private messages,
server configuration, and personal data are not
published in this repository.

Relevant message excerpts may be processed by the
configured AI provider to perform search and
semantic relevance verification.

## Author

**Konstantin Simonov**

IT Engineer | AI Agents | Intelligent Automation |
Unified Communications

GitHub: https://github.com/konstsimonov

## Availability

MindScout is currently under active development.

This repository contains public project documentation.
The application source code is not currently published.

MindScout is an independent project and is not
affiliated with OpenAI or Telegram.
