# WebShell Detection Dataset

> [!IMPORTANT]
> **December 2026 · This repository is no longer maintained.** The dataset remains available for reproducing earlier research.

## Why I’m retiring this benchmark

I consider the entire collection of web shells outdated for evaluating frontier LLMs. I expect models such as Astra to detect nearly every malicious sample here. This is a qualitative assessment. The repository contains no formal evaluation of Astra.

**Can the same models catch new AI-generated web shell variants while keeping false positives low on legitimate code?** A high score on this collection of public samples tells us little about that.

Two recent incident reports illustrate why this matters.

- **June 2026 · [ReliaQuest](https://reliaquest.com/campaigns/how-threat-actors-use-ai/how-ai-is-used)** found signs of AI-assisted authorship in web shells recovered from real intrusions, including one targeting SAP NetWeaver.
- **November 2026 · [Palo Alto Networks Unit 42](https://unit42.paloaltonetworks.com/autonomous-ai-agent-threat-campaigns/)** observed an AI agent deploy five different web shell variants in 26 minutes during a single intrusion. Whether the agent also wrote them is unknown.

## Dataset

This dataset contains web shells from public repositories and benign code from popular open-source web applications. Samples are organized by language: [PHP](./php/), [JSP](./jsp/), and [ASP](./asp/).

The malicious samples can still be harmful. Treat them as untrusted code and keep them off live servers.
