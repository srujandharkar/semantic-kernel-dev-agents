# Semantic Kernel Developer Agents

**Status:** Planned August 2026

A multi-agent system where specialized .NET agents collaborate on
developer tasks. Built on Microsoft Semantic Kernel and the
Microsoft Agent Framework.

## The Idea
Decompose developer tasks across specialist agents:
- Code Reviewer: reads a PR, flags style, correctness, design issues
- Security Analyzer: checks for vulnerabilities (SQL injection, secrets)
- Test Writer: drafts unit tests for changed code
- Orchestrator: routes work between agents, synthesizes final report

## Tech Stack
- .NET 8
- Microsoft Semantic Kernel
- Microsoft Agent Framework
- Azure OpenAI (GPT-4o)
- Function calling for Git operations

## Why Semantic Kernel (not LangChain)
Most AI engineers today are Python/LangChain. Very few do production
agent work on .NET. This project explores that under-served niche.

## Progress
- [ ] Agent role definitions
- [ ] Orchestrator logic with routing
- [ ] Tool/function integration
- [ ] Streaming output pipeline
- [ ] Cost and latency telemetry
- [ ] Demo UI

---
Part of my senior engineering GenAI portfolio.
