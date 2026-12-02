<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=190&color=0:0f2027,50:203a43,100:2c5364&text=Tranquility&fontColor=e0f2f1&fontSize=56&fontAlignY=36&desc=Backend%20and%20cloud%20engineer%20-%20guardrails%20for%20AI%20coding%20agents&descSize=16&descAlignY=58" alt="Tranquility" width="100%"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=17&duration=3200&pause=900&color=4DB6AC&center=true&vCenter=true&width=620&lines=Correct+under+load%3A+stock%2C+orders%2C+payments;Cloud+as+code%3A+AWS+%2B+Terraform+%2B+CI%2FCD;Agents+at+full+speed%2C+humans+keep+the+decisions;Every+number+comes+with+a+re-run+command" alt="typing intro"/>
</p>

<p align="center">
  <a href="CV.md"><img src="https://img.shields.io/badge/CV-read-2c5364?style=for-the-badge&logo=readdotcv&logoColor=white" alt="CV"/></a>
  <a href="WORK.md"><img src="https://img.shields.io/badge/How_I_work-with_evidence-203a43?style=for-the-badge&logo=checkmarx&logoColor=white" alt="How I work"/></a>
  <a href="https://github.com/HiTranquility/outrigger-agent"><img src="https://img.shields.io/badge/Outrigger-open_source-0f2027?style=for-the-badge&logo=github&logoColor=white" alt="Outrigger"/></a>
</p>

<p align="center"><sub>Ho Chi Minh City, Vietnam · open to backend / cloud roles · contact through GitHub</sub></p>

---

## ✦ What I build

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>⚖️ Correct under load</h3>
      Stock, orders and payments that stay right with 200 buyers racing for 50 units — conditional updates, outbox
      events, idempotent retries. Each fix starts with a test that reproduces the failure.
    </td>
    <td width="33%" valign="top">
      <h3>☁️ Cloud as code</h3>
      AWS with Terraform — VPC, ECS, RDS, load balancer — and pipelines that deploy on merge, with a preview
      environment per pull request gated by Playwright and Lighthouse.
    </td>
    <td width="33%" valign="top">
      <h3>🛡️ Safe AI agents</h3>
      A guard that lets coding agents run with full permissions without wrecking the project: destructive commands
      blocked, scripts read before they run, approvals bound to the exact input.
    </td>
  </tr>
</table>

## ⛵ Featured — Outrigger

> *An outrigger keeps a fast, narrow canoe from capsizing. This one does the same for an AI agent in bypass mode.*

<table>
  <tr>
    <td valign="top" width="58%">

**[Outrigger](https://github.com/HiTranquility/outrigger-agent)** is a fail-closed hook that judges every tool call
an agent makes:

- 🧱 blocks recursive deletes, force pushes, registry edits, download-into-shell, secret files
- 🔍 reads `.sh` / `.ps1` / Python / Node scripts **before** they run
- 🔏 approvals are bound to the exact input by SHA-256 and given only from your own terminal
- ♻️ "delete" goes to a restorable trash with a manifest

<sub>Python, standard library only · Claude Code & Antigravity · Windows, WSL2, Linux, macOS · Apache-2.0</sub>

</td>
<td valign="top" width="42%">

**Outrigger Pro** — paid domain workflows the agent follows step by step, tested on real runs:

| Pack | Example |
| :-- | :-- |
| 📐 AutoCAD | batch drawing via `accoreconsole`, reuse existing blocks first |
| 📊 MATLAB | scripted analysis & reports |
| 🎓 Capstone | requirements → defence |
| 🖥️ Desktop GUI | app automation |

Student · Standard · Enterprise · or built for your process →
[ask here](https://github.com/HiTranquility/outrigger-agent/issues/new?template=pro-pack-inquiry.yml)

</td>
  </tr>
</table>

## 📏 By the numbers

| | Result | Project |
| :--: | :-- | :-- |
| 🧮 | **0 units left in 3/3 runs** — 200 concurrent buyers, 50 units, after fixing a lost update | E-Shop |
| 📨 | **1,000/1,000 events, 0 duplicates** — consumer killed mid-run, outbox pattern | E-Shop |
| ⚡ | **1.7–1.9× faster** plate detector on ONNX Runtime (model only, CPU) | IPLMS |
| 🧯 | **16/20 unsafe chatbot answers blocked, 0/15 false blocks** | IPLMS |
| 💸 | **64% fewer instance-hours** — Spot previews only on weekday office hours | E-Shop |

<sub>Every row has a source and a re-run command, plus the limits I state up front → <a href="WORK.md#evidence">WORK.md</a></sub>

## 🗂️ Other work

| Project | What | Code |
| :-- | :-- | :-- |
| **IPLMS** — smart parking (capstone, team lead) | 6 services on shared gRPC contracts · plate recognition incl. two-line plates · Flutter app · Helm releases | on request |
| **E-Shop** — e-commerce & affiliate on AWS | .NET · Terraform · ECS · RDS · outbox · per-PR preview environments | on request |
| [E-commerce backend](https://github.com/HiTranquility/EcomWebsite-Backend) · [frontend](https://github.com/HiTranquility/EcomWebsite-Frontend) | earlier public version of the same platform | public |

## 🧰 Toolbox

<p>
  <img src="https://img.shields.io/badge/C%23-.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/TypeScript-NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/Python-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/gRPC-244c5a?style=flat-square&logo=google&logoColor=white"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white"/>
  <img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white"/>
  <img src="https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white"/>
  <br/>
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white"/>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=FF9900"/>
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white"/>
  <img src="https://img.shields.io/badge/Codex-412991?style=flat-square&logo=openai&logoColor=white"/>
</p>

## 🧭 How I work

```text
 request ──▶ options & cost ──▶ build in slices ──▶ measure ──▶ second-agent review ──▶ report
   (verbatim)   (human picks)     (schema/UI gates)   (re-runnable)  (rules, not taste)    (+ what is NOT done)
```

Reproduce the failure before fixing it · write the decision down when it is made · the one who writes is not the one
who checks. Full version, with what I have **not** proven yet → [WORK.md](WORK.md).

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=110&section=footer&color=0:2c5364,50:203a43,100:0f2027" width="100%"/>
</p>
