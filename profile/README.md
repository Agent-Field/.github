<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="stack-dark.png">
  <img src="stack-light.png" alt="The AgentField stack: WorkAF, CodeAF and AgentField, with GovernAF for enterprise governance and provenance, on your model, in your infrastructure." width="100%">
</picture>

[Website](https://agentfield.ai/?utm_source=github&utm_medium=org_profile&utm_campaign=org_readme) · [Docs](https://agentfield.ai/docs?utm_source=github&utm_medium=org_profile&utm_campaign=org_readme) · [Discord](https://agentfield.ai/discord?utm_source=github&utm_medium=org_profile&utm_campaign=org_readme) · [Book a briefing](https://agentfield.ai/enterprise?utm_source=github&utm_medium=org_profile&utm_campaign=org_readme)

</div>

---

## The suite

| | For | What it does | Get it |
|---|---|---|---|
| **[WorkAF](https://agentfield.ai/workaf?utm_source=github&utm_medium=org_profile&utm_campaign=org_readme)** | Every employee | A workspace where people and their agents write docs, build decks and sheets, and hand off whole goals. | [Download for Mac](https://agentfield.ai/downloads/workaf?utm_source=github&utm_medium=org_profile&utm_campaign=org_readme) |
| **[CodeAF](https://agentfield.ai/github/codeaf?source=org-readme&utm_source=github&utm_medium=org_profile&utm_campaign=org_readme)** | Engineering | A software factory. Issues go in, agents plan, build, test and review, and your engineers approve what ships. | [Agent-Field/CodeAF](https://agentfield.ai/github/codeaf?source=org-readme&utm_source=github&utm_medium=org_profile&utm_campaign=org_readme) |
| **[AgentField](https://agentfield.ai/github?source=org-readme&utm_source=github&utm_medium=org_profile&utm_campaign=org_readme)** | Operations | Write a digital worker as plain Python, Go or TypeScript. It runs as an API, with its own identity and a signed record of every call. | [Agent-Field/agentfield](https://agentfield.ai/github?source=org-readme&utm_source=github&utm_medium=org_profile&utm_campaign=org_readme) |
| **[GovernAF](https://agentfield.ai/governaf?utm_source=github&utm_medium=org_profile&utm_campaign=org_readme)** | Security and IT | Enterprise governance and provenance across the other three: who each agent is, what it may do, and a signed record of what it did. | [Book a briefing](https://agentfield.ai/enterprise?utm_source=github&utm_medium=org_profile&utm_campaign=org_readme) |

All four run on the open model you choose, in your own cloud or data centre. Nothing leaves it.

Forked and run in production at JPMorgan, ServiceNow, SAP and NIH.

## How it fits together

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="architecture-dark.png">
  <img src="architecture-light.png" alt="Employees use WorkAF, developers use CodeAF, and your systems call AgentField workers as APIs. GovernAF checks every call on its way to your model. Everything runs in your cloud or data centre; outside model providers are used only where your policy allows." width="100%">
</picture>

Employees work in WorkAF, developers hand issues to CodeAF, and your systems call AgentField workers as APIs. WorkAF hands recurring work to those workers. GovernAF checks every call on its way to your model, and a person decides wherever your rules say so.

## Built on AgentField

Digital workers you can fork and run today. Apache 2.0.

**Engineering**
- [SWE-AF](https://agentfield.ai/github/swe-af?source=org-readme&utm_source=github&utm_medium=org_profile&utm_campaign=org_readme): a fleet of agents that plans, codes, tests and ships production pull requests.
- [pr-af](https://agentfield.ai/github/pr-af?source=org-readme&utm_source=github&utm_medium=org_profile&utm_campaign=org_readme): the #1 open-source code reviewer on Code-Review-Bench.
- [sec-af](https://agentfield.ai/github/sec-af?source=org-readme&utm_source=github&utm_medium=org_profile&utm_campaign=org_readme): a security auditor that proves exploitability with traces and evidence.
- [cloudsecurity-af](https://agentfield.ai/github/cloudsecurity?source=org-readme&utm_source=github&utm_medium=org_profile&utm_campaign=org_readme): attack-path analysis from infrastructure code alone.

**Research and content**
- [af-deep-research](https://agentfield.ai/github/deepresearch?source=org-readme&utm_source=github&utm_medium=org_profile&utm_campaign=org_readme): a research backend that fans out, recurses and corrects itself.
- [preprint-af](https://github.com/Agent-Field/preprint-af): turns a research folder into a submission-ready LaTeX paper.
- [reels-af](https://agentfield.ai/github/reels-af?source=org-readme&utm_source=github&utm_medium=org_profile&utm_campaign=org_readme) and [video-essay-af](https://github.com/Agent-Field/video-essay-af): short videos and video essays from one prompt.

**Data**
- [ragpack-af](https://github.com/Agent-Field/ragpack-af): messy files into a cited knowledge graph.
- [af-reactive-atlas-mongodb](https://agentfield.ai/github/mongodb?source=org-readme&utm_source=github&utm_medium=org_profile&utm_campaign=org_readme): adds an AI layer to any MongoDB collection as documents arrive.
- [roboscribe-af](https://agentfield.ai/github/roboscribe?source=org-readme&utm_source=github&utm_medium=org_profile&utm_campaign=org_readme): annotates LeRobot datasets with a swarm of agents.

## Building blocks

- [plandb](https://agentfield.ai/github/plandb?source=org-readme&utm_source=github&utm_medium=org_profile&utm_campaign=org_readme): the issue tracker your coding agents call directly.
- [furrow](https://github.com/Agent-Field/furrow): copy-on-write forks of a workspace, so coding agents run in parallel without merge conflicts.
- [harness-benchmarks](https://github.com/Agent-Field/harness-benchmarks): CodeAF on public coding-agent benchmarks, scored like the published leaderboards.

## Learn

- [factory-workshop](https://github.com/Agent-Field/factory-workshop): build a software factory on your laptop, one station at a time.
- [harness-orchestration-alphasignal](https://github.com/Agent-Field/harness-orchestration-alphasignal): seven notebooks from one agent call to a system that writes its own execution graph.
- [agentic-resource-discovery-lab](https://agentfield.ai/github/ard-lab?source=org-readme&utm_source=github&utm_medium=org_profile&utm_campaign=org_readme): a hands-on tutorial for the Agentic Resource Discovery protocol.
