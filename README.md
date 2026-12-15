<div align="center">

# Zhiwei · `zcj-dev`

**Building AI agent runtimes, MCP tool servers, and self-hosted automation pipelines.**

I wire LLM agents into real machines — orchestrators, MCP bridges, scheduled pipelines —
and keep them running unattended.

</div>

---

## Now

- **AI agent runtimes** — hand-written ReAct / Plan-and-Execute / Reflexion loops with three-tier memory,
  tool registries and auditable traces. Python, no framework, CPU-capable.
- **MCP tool servers** — local model APIs and stdio MCP servers that turn any OpenAI-compatible endpoint
  into a tool-calling agent behind a single zero-dependency Node package.
- **Control plane over a relay** — drive a home PC from a mobile browser through a VPS, with a task
  queue, Bearer auth and self-healing supervisors on both ends.
- **Fetch → structure → schedule** — web content distilled into typed JSON by a free-tier LLM,
  running daily on GitHub Actions.
- **Edge delivery packs** — read-only device check, acceptance evidence with SHA-256 forgery
  verification, so "can it run locally?" and "did it really call the tool?" have answers.

## Selected work

| Repository | What it does | Stack | Tests |
| --- | --- | --- | --- |
| [dsh-open-source](https://github.com/zcj-dev/dsh-open-source) | Local OpenAI-compatible API + JSON workflow engine + stdio MCP server | Node.js · MCP | 16 |
| [control-station](https://github.com/zcj-dev/control-station) | VPS-relayed control plane: task queue, auth, crash recovery across two machines | Python · nginx | 6 |
| [free-api-scraper](https://github.com/zcj-dev/free-api-scraper) | Web fetch → LLM structured extraction, cron-scheduled | Python · Actions | 4 |
| [z-eryuan](https://github.com/zcj-dev/z-eryuan) | Local-first desktop chat client for any OpenAI-compatible endpoint | Electron | 16 |
| [alita](https://github.com/zcj-dev/alita) | z-eryuan agent runtime: ReAct, three-tier memory, planning, RAG — hand-written | Python | 31 |
| [sentra](https://github.com/zcj-dev/sentra) | Edge agent runtime with adaptive sidecar: timeouts, format fixes, audit trail | Python | 17 |
| [sentra-pack-devicecheck](https://github.com/zcj-dev/sentra-pack-devicecheck) | Read-only device check: "can this PC run a local model?" in 5 minutes | PowerShell · Python | 4 |
| [sentra-pack-acceptance](https://github.com/zcj-dev/sentra-pack-acceptance) | Acceptance evidence: four-axis checks + SHA-256 forgery verification | Python | 6 |
| [agent-skills](https://github.com/zcj-dev/agent-skills) | Reusable SKILL.md SOPs for coding agents: scraping ops, root-cause debugging, refactor-test | Markdown · Skills | 10 |

Every repo with tests runs an **offline** suite in CI — no network, no API key, no Ollama.
Every repository above is public, ships a tagged release, and inherits community health files from
[`zcj-dev/.github`](https://github.com/zcj-dev/.github) (contributing, security policy, issue/PR templates).
Sample data in the delivery packs is sanitized — no real client names, hosts or paths.

## Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-tool_server-6E56CF?style=flat-square)

## Working principles

- **Everything runs unattended.** If a pipeline cannot survive a restart without me, it is not done.
- **Secrets never enter a repository.** Templates carry placeholders only; history is scanned before
  anything goes public.
- **Small, boring, observable.** A shell script with logs beats a framework with no visibility.
- **Tests before badges.** Every repo runs an offline suite in CI; no network, no API key.

## Contact

- Mail: `jzc181068@gmail.com`
- Issues and PRs welcome.
