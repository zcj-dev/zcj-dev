<div align="center">

# Zhiwei · `zcj-dev`

**Building AI agent workflows, MCP tool servers, and self-hosted automation pipelines.**

I wire LLM agents into real machines — orchestrators, MCP bridges, scheduled pipelines —
and keep them running unattended.

</div>

---

## Now

- **Local model API + workflow engine + MCP server** — one zero-dependency Node package that turns an
  OpenAI-compatible endpoint into a scheduled, tool-calling agent runtime.
- **Control plane over a relay** — drive a home PC from a mobile browser through a VPS, with a task
  queue, Bearer auth and self-healing supervisors on both ends.
- **Fetch → structure → schedule** — web content distilled into typed JSON by a free-tier LLM,
  running daily on GitHub Actions.

## Selected work

| Repository | What it does | Stack |
| --- | --- | --- |
| [dsh-open-source](https://github.com/zcj-dev/dsh-open-source) | Local OpenAI-compatible API + JSON workflow engine + stdio MCP server | Node.js · MCP |
| [control-station](https://github.com/zcj-dev/control-station) | VPS-relayed control plane: task queue, auth, crash recovery across two machines | Python · nginx |
| [free-api-scraper](https://github.com/zcj-dev/free-api-scraper) | Web fetch → LLM structured extraction, cron-scheduled | Python · Actions |
| [z-eryuan](https://github.com/zcj-dev/z-eryuan) | Local-first desktop chat client for any OpenAI-compatible endpoint | Electron |

## Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-tool_server-6E56CF?style=flat-square)

## Working principles

- **Everything runs unattended.** If a pipeline cannot survive a restart without me, it is not done.
- **Secrets never enter a repository.** Templates carry placeholders only; history is scanned before
  anything goes public.
- **Small, boring, observable.** A shell script with logs beats a framework with no visibility.

## Contact

- Mail: `jzc181068@gmail.com`
- Issues and PRs welcome.
