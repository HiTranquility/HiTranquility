# Tranquility (HiTranquility)

Backend engineer · Ho Chi Minh City, Vietnam · [github.com/HiTranquility](https://github.com/HiTranquility)
<br/><sub>Contact through GitHub. A PDF CV with phone and email is available on request.</sub>

## Summary

Backend engineer (B.Eng., HCMUTE, Oct 2026) working mainly in .NET and NestJS. Builds APIs that keep stock, orders
and payments correct, with safe retries and reliable events, and runs them on AWS with Terraform. Writes down why each
technical choice was made, and backs every number with a test that can be re-run ([evidence](WORK.md#evidence)).

## Experience

**Amazon Web Services Vietnam — Cloud Engineering Intern** · Mar 2026 – Jul 2026
<br/>Workforce Bootcamp: First Cloud AI Journey (FCAJ)
- Tech lead of a 2-person team that took E-Shop from localhost to AWS: API in Docker on EC2, React build on a private
  S3 bucket behind CloudFront.
- Built the CI/CD pipeline with CodePipeline, CodeBuild and CodeDeploy, so a merge to main deploys automatically.
- Moved every secret out of the code into Secrets Manager, read by EC2 through an IAM role; planned to run at about
  $0.45/month on Free Tier.
- Wrote 3 technical blog posts, including how to fix single-page-app 404 errors on CloudFront.

## Projects

**Outrigger — guard for AI coding agents** · Nov 2026 – present · [public repo](https://github.com/HiTranquility/outrigger-agent)
<br/><sub>Python (stdlib only) · Claude Code & Antigravity hooks · Windows, WSL2, Linux, macOS</sub>
- Fail-closed hook that judges every tool call of an agent running with full permissions: recursive deletes, force
  pushes, registry changes, download-into-shell, secret files. Scripts (`.sh`, `.ps1`, Python, Node) are read before
  they run.
- Approvals are bound to the exact input by SHA-256 and can only be given from the user's own terminal; "delete"
  is a restorable trash with a manifest.
- Open core: the guard is free (Apache-2.0); paid domain packs (AutoCAD, MATLAB, capstone, desktop GUI) were tested on
  real runs, e.g. AutoCAD 2025 batch drawing through `accoreconsole`.

**RelayCrew — VS Code extension for a team of AI agents** · 2026 · [public repo](https://github.com/HiTranquility/RelayCrew) · v1.1.0
<br/><sub>TypeScript · VS Code API</sub>
- Assign your own Codex, Claude or Gemini accounts to roles (develop, plan, review, manage), watch handoffs live, pause,
  answer agent questions and set usage limits.

**IPLMS — Smart parking management system (capstone)** · Sep 2026 – present · team lead, team of 2 · code on request
<br/><sub>NestJS · FastAPI · gRPC · ONNX Runtime · React · Flutter · PostgreSQL · pgvector · ClickHouse · Helm</sub>
- Split the system into 6 services (API, AI, web, mobile, analytics, deployment) that share one set of gRPC contracts.
- Plate recognition including two-line plates; after replacing a benchmark that faked ONNX timings, measured the
  detector 1.7–1.9× faster on ONNX Runtime (model only, CPU).
- Chatbot answers are checked and can never change bookings or payments; the output filter blocked 16/20 unsafe
  answers with 0/15 false blocks (95-case test set, deterministic layer).
- Release by version tag with Helm; 10 GitHub Actions workflows for tests, secret scanning and deployment.

**E-Shop — E-commerce and affiliate platform on AWS** · Nov 2024 – Oct 2026 · solo · code on request
<br/><sub>.NET · React · Redis · RabbitMQ · Terraform · ECS · RDS · ALB · GitHub Actions · Playwright</sub>
- Wrote Terraform for the AWS setup (VPC, load balancer, ECS, RDS, ECR); preview hosts are scheduled on Spot only
  07:00–19:00 on weekdays — 64% fewer instance-hours than always-on, by schedule.
- A concurrency test (200 buyers, 50 units) exposed a lost-update bug; after a conditional `UPDATE` fix, stock ends at
  0 in 3 of 3 runs.
- Outbox table instead of Debezium: with the consumer killed mid-run, 1,000/1,000 events arrived, 0 duplicates.
- Each pull request gets its own preview environment; its CI check fails if Playwright tests fail or Lighthouse
  performance drops below 90.

## Leadership

**Tech Lead, Online Academy** (course project) · Oct 2025 – Dec 2025
- Led a team of 6 (3 backend, 1 frontend, 1 tester): wrote the requirements document, split tasks and reviewed code.

**Human–AI development workflow** · Sep 2026 – present
- Wrote one shared playbook (15 task guides) for working with Claude and Codex, reused across 5 of my repositories.
- After 3 bugs got past build and tests, added a separate reviewer: one agent writes the code, another checks it
  against project rules before commit.

## Education

**HCMC University of Technology and Engineering** (formerly HCMC University of Technology and Education) · Oct 2022 – Oct 2026
<br/>B.Eng. in Information Technology (Software Engineering) · GPA 3.31/4.00
<br/>English-taught program, Faculty of Advanced Education (formerly Faculty of International Education)

## Certifications & awards

- AWS Academy Cloud Developing — Jan 2024
- AWS Cloud Foundations — May 2024
- Software Development with Scrum — Jun 2025
- Programming Languages and Machine Learning award, Faculty of International Education, HCMUTE — 2022–2023

## Skills

**Languages:** C#, TypeScript, Python, SQL
<br/>**Backend & AI:** .NET, NestJS, FastAPI, gRPC, PostgreSQL, Redis, RabbitMQ, ONNX Runtime
<br/>**Frontend & mobile:** React, Flutter
<br/>**Cloud & DevOps:** AWS (ECS, RDS, ALB, ECR, S3, CloudFront), Terraform, Docker, Helm, GitHub Actions
<br/>**Ways of working:** Scrum, code review, ADRs, AI coding agents (Claude Code, Codex)
<br/>**Spoken:** Vietnamese (native), English (IELTS 6.5)
