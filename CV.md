<div align="center">

# Tranquility

**Backend & Cloud Engineer** · .NET · NestJS · AWS · Terraform
<br/>Ho Chi Minh City, Vietnam · [github.com/HiTranquility](https://github.com/HiTranquility)
<br/><sub>Contact through GitHub — a PDF CV with phone and email is available on request.</sub>

[Profile](README.md) · [How I work, with evidence](WORK.md)

</div>

---

### Summary

Backend engineer who makes the money paths of a system — stock, orders, payments — stay correct when many people hit
them at once, and ships them to AWS as code. I reproduce a failure in a test before I fix it, write each technical
choice down with the options that lost, and only quote numbers I can re-run
([evidence](WORK.md#evidence)). Lately: building the guardrails that let AI coding agents work at full speed without
breaking a project.

### Experience

**Cloud Engineering Intern — Amazon Web Services Vietnam** &nbsp;·&nbsp; *Mar 2026 – Jul 2026*
<br/><sub>Workforce Bootcamp: First Cloud AI Journey (FCAJ)</sub>

- **Took E-Shop from localhost to AWS** as tech lead of a 2-person team: API in Docker on EC2, React build in a
  private S3 bucket behind CloudFront.
- **Made every merge to main deploy itself** with CodePipeline, CodeBuild and CodeDeploy.
- **Removed every secret from the code** into Secrets Manager, read by EC2 through an IAM role; sized to run at about
  $0.45/month on Free Tier.
- Wrote 3 technical blog posts, including fixing single-page-app 404s on CloudFront.

### Projects

**Outrigger — guard for AI coding agents** &nbsp;·&nbsp; *Nov 2026 – present* &nbsp;·&nbsp; [public repo](https://github.com/HiTranquility/outrigger-agent)
<br/><sub>Python (standard library only) · Claude Code & Antigravity hooks · Windows, WSL2, Linux, macOS</sub>

- **Lets an agent run with full permissions safely**: a fail-closed hook judges every tool call and blocks recursive
  deletes, force pushes, registry changes, download-into-shell and secret files; scripts are read before they run.
- **Keeps the human in charge of risky steps**: approvals are bound to the exact input by SHA-256 and can only be
  given from the user's own terminal; "delete" goes to a restorable trash with a manifest.
- **Turned it into an open-core product**: the guard is free (Apache-2.0); paid domain packs (AutoCAD, MATLAB,
  capstone, desktop GUI) are tested on real runs — e.g. AutoCAD 2025 batch drawing through `accoreconsole` — and
  shipped as signed, per-buyer bundles.

**IPLMS — smart parking management (capstone)** &nbsp;·&nbsp; *Sep 2026 – present* &nbsp;·&nbsp; team lead, 2 people &nbsp;·&nbsp; code on request
<br/><sub>NestJS · FastAPI · gRPC · ONNX Runtime · React · Flutter · PostgreSQL · pgvector · ClickHouse · Helm</sub>

- **Designed 6 services** (API, AI, web, mobile, analytics, deployment) around one shared set of gRPC contracts.
- **Made plate detection 1.7–1.9× faster** on ONNX Runtime (model only, CPU) — measured only after replacing a
  benchmark that faked its timings; recognises two-line plates.
- **Kept the chatbot from touching bookings or payments**: its output filter blocked 16/20 unsafe answers with 0/15
  false blocks on a 95-case test set.
- Releases by version tag with Helm; 10 GitHub Actions workflows for tests, secret scanning and deployment.

**E-Shop — e-commerce & affiliate platform on AWS** &nbsp;·&nbsp; *Nov 2024 – Oct 2026* &nbsp;·&nbsp; solo &nbsp;·&nbsp; code on request
<br/><sub>.NET · React · Redis · RabbitMQ · Terraform · ECS · RDS · ALB · GitHub Actions · Playwright</sub>

- **Found and fixed a lost-update bug in stock**: a test with 200 concurrent buyers for 50 units exposed it; after a
  conditional `UPDATE`, stock ends at exactly 0 in 3 of 3 runs.
- **Delivered 1,000/1,000 events with 0 duplicates** with the consumer killed mid-run, using an outbox table instead
  of Debezium.
- **Wrote the AWS setup in Terraform** (VPC, load balancer, ECS, RDS, ECR); preview hosts run on Spot only on weekday
  office hours — 64% fewer instance-hours than always-on.
- **Gave every pull request its own preview environment**, failing CI if Playwright tests fail or Lighthouse
  performance drops below 90.

### Leadership

- **Tech lead, Online Academy** (course project, Oct – Dec 2025): led 6 people (3 backend, 1 frontend, 1 tester) —
  wrote the requirements, split the work, reviewed the code.
- **Human–AI development workflow** (Sep 2026 – present): one shared playbook of 15 task guides for Claude and Codex,
  reused across 5 repositories; after 3 bugs slipped past build and tests, added a second agent that reviews every
  change against project rules before commit.

### Education

**HCMC University of Technology and Engineering** &nbsp;·&nbsp; *Oct 2022 – Oct 2026*
<br/>B.Eng. in Information Technology (Software Engineering) · GPA 3.31/4.00 · English-taught program

### Certifications & awards

AWS Academy Cloud Developing (2024) · AWS Cloud Foundations (2024) · Software Development with Scrum (2025) ·
Programming Languages and Machine Learning award, Faculty of International Education (2022–2023)

### Skills

| | |
| :-- | :-- |
| **Languages** | C#, TypeScript, Python, SQL |
| **Backend & AI** | .NET, NestJS, FastAPI, gRPC, PostgreSQL, Redis, RabbitMQ, ONNX Runtime |
| **Frontend & mobile** | React, Flutter |
| **Cloud & DevOps** | AWS (ECS, RDS, ALB, ECR, S3, CloudFront), Terraform, Docker, Helm, GitHub Actions |
| **Ways of working** | Scrum, code review, ADRs, AI coding agents (Claude Code, Codex) |
| **Spoken** | Vietnamese (native), English (IELTS 6.5) |
