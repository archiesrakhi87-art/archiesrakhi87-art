# Archna Kumari

I build AI agents that connect to real business systems, with guardrails, human approval and tests.

AI Automation & GenAI Developer · ex-Kronos/UKG consultant · Dell Boomi certified · Chennai, open to remote, available immediately.

- **Portfolio:** https://archna-kumari-portfolio.vercel.app (ask AskArchna about my work, by text or voice)
- **LinkedIn:** https://www.linkedin.com/in/archna-kumari-414724288

## Flagship projects

| Project | What it is | Result |
|---|---|---|
| [PunchPilot](https://github.com/archiesrakhi87-art/punchpilot) · [live demo](https://punchpilot.streamlit.app) · [case study](https://archna-kumari-portfolio.vercel.app/punchpilot.html) | Workforce AI agent: my own MCP server, a LangGraph agent, guardrails, manager approval, Jira, Docker and CI | Finds all 120 planted timesheet errors with 0 false flags; 40/40 Jira verdicts with 0 writes before approval; 51/59 red-team attacks caught |
| [AskArchna](https://github.com/archiesrakhi87-art/askarchna) | RAG chat and voice assistant, live on my portfolio | hit@4 0.97, MRR 0.84 on 32 labelled questions, measured in CI |
| [DocQA](https://github.com/archiesrakhi87-art/DocQA) | Citation-checked RAG with an evaluation harness | BM25 recall@10 0.750; hybrid search did not beat it, and the README says so |

## More work

- [SpendZen](https://github.com/archiesrakhi87-art/spend-zen-control-629c8732): subscription spend manager, built with Lovable
- [UrbanrisePro](https://github.com/archiesrakhi87-art/Urbanrise-Pro): hyperlocal services marketplace for Tamil Nadu (in progress)
- [Portfolio site](https://github.com/archiesrakhi87-art/archna-kumari-portfolio)

## Being honest about what's measured

PunchPilot's red-team set has 59 attacks and 22 normal requests. With the live guard models on Groq (one run on 29 Dec 2026), it catches 51 of the 59 attacks and wrongly blocks 1 of the 22 normal requests. The fixed checks alone catch 33. The 8 misses are calm, made-up claims with no override words, and the [live red-team report](https://github.com/archiesrakhi87-art/punchpilot/blob/main/docs/redteam/live-2026-12-29.md) lists every case, misses included.
