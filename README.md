<div align="center">

# Zhiwei · `zcj-dev`

**Building AI agent runtimes, MCP tool servers, and self-hosted automation pipelines.**

I wire LLM agents into real machines — orchestrators, MCP bridges, scheduled pipelines — and keep them running unattended.

</div>

---

<div align="center">

<!-- 个人徽章 -->
![License](https://img.shields.io/badge/license-MIT-blue.svg?style=for-the-badge)
![Last commit](https://img.shields.io/github/last-commit/zcj-dev/zcj-dev?style=for-the-badge&label=last%20commit)
![Repo size](https://img.shields.io/github/repo-size/zcj-dev/zcj-dev?style=for-the-badge&label=repo%20size)
![Open issues](https://img.shields.io/github/issues/zcj-dev/zcj-dev?style=for-the-badge&label=issues)
![Open PRs](https://img.shields.io/github/issues-pr/zcj-dev/zcj-dev?style=for-the-badge&label=PRs)

</div>

---

## 👋 Who I am

I'm **Zhiwei** (`zcj-dev`), an AI automation practitioner based in Wuzhou, operating a lightweight B2B AI workflow & integration business through a Guangzhou storefront entity. I build **AI agent runtimes, MCP tool servers, and self-hosted automation pipelines** that run unattended on real machines.

> **Core belief:** if a pipeline cannot survive a restart without me, it is not done.

---

## 🔥 Currently building

| Area | What | Stack |
|------|------|-------|
| **AI agent runtimes** | Hand-written ReAct / Plan-and-Execute / Reflexion loops with three-tier memory, tool registries and auditable traces. | Python · no framework · CPU-capable |
| **MCP tool servers** | Local model APIs and stdio MCP servers that turn any OpenAI-compatible endpoint into a tool-calling agent behind a single zero-dependency Node package. | Node.js · MCP |
| **Control plane over a relay** | Drive a home PC from a mobile browser through a VPS, with a task queue, Bearer auth and self-healing supervisors on both ends. | Python · nginx |
| **Fetch → structure → schedule** | Web content distilled into typed JSON by a free-tier LLM, running daily on GitHub Actions. | Python · GitHub Actions |
| **Edge delivery packs** | Read-only device check, acceptance evidence with SHA-256 forgery verification, so "can it run locally?" and "did it really call the tool?" have answers. | PowerShell · Python |

---

## 🛠️ Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=for-the-badge&logo=electron&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![MCP](https://img.shields.io/badge/MCP_tool_server-6E56CF?style=for-the-badge)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)

---

## 📦 Selected work

| Repository | What it does | Stack | Tests |
|---|---|---|---:|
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
Every repository above is public, ships a tagged release, and inherits community health files from [`zcj-dev/.github`](https://github.com/zcj-dev/.github) (contributing, security policy, issue/PR templates). Sample data in the delivery packs is sanitized — no real client names, hosts or paths.

---

## 🧱 Working principles

- **Everything runs unattended.** If a pipeline cannot survive a restart without me, it is not done.
- **Secrets never enter a repository.** Templates carry placeholders only; history is scanned before anything goes public.
- **Small, boring, observable.** A shell script with logs beats a framework with no visibility.
- **Tests before badges.** Every repo runs an offline suite in CI; no network, no API key.

---

## 🤝 Contributing

Bug reports, feature requests and pull requests are welcome. Please read [**CONTRIBUTING.md**](./CONTRIBUTING.md) for the contribution workflow, code style and naming conventions.

This project follows the [**Contributor Covenant Code of Conduct**](./CODE_OF_CONDUCT.md). By participating, you agree to uphold it.

---

## 📬 Contact

- Mail: `jzc181068@gmail.com`
- Issues and PRs: [github.com/zcj-dev/zcj-dev](https://github.com/zcj-dev/zcj-dev)

---

## 📄 License

This project is licensed under the [MIT License](./LICENSE).

</div>
