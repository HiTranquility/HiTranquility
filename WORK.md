# How I work, with evidence

[← Profile](README.md) · [Résumé (PDF)](CV.pdf)

## Principles

1. **Reproduce the failure before fixing it.** A concurrency bug gets a test that loses stock first; the fix is done
   when that same test passes, three runs in a row.
2. **Every number has a source and a re-run command.** If a figure cannot be measured again, it does not go on this
   page, or it is labelled as an estimate.
3. **Write the decision down when it is made.** Choices with alternatives become ADRs in the same session, with the
   options that lost and why.
4. **Cheapest level first.** Read before running, run headless before opening an app, ask before touching the
   network or money.
5. **The one who writes is not the one who checks.** One agent implements, a second reviews against project rules
   before commit. I added this after three bugs passed build and tests.

## The workflow I use with AI agents

```mermaid
flowchart LR
    R["Request<br/>REQ: verbatim + 'done means'"] --> G{"Gate<br/>2–4 options, cost level"}
    G -->|human picks| B["Build in slices<br/>schema & UI gates"]
    B --> Q["Quality gate<br/>tests · measured numbers"]
    Q --> V["Independent review<br/>second agent"]
    V --> P["Report<br/>what ran · evidence · not done"]
    P -. decision .-> A[("ADR")]
    classDef calm fill:#D9E2EE,stroke:#8E9BB5,color:#2C2F4F
    classDef pick fill:#588EC5,stroke:#2C2F4F,color:#FFFFFF
    class R,B,Q,V,P,A calm
    class G pick
```

The agent runs at full speed. The human keeps the decisions, and the blue step is where they are made.

## Evidence

| Claim | How it was measured | Limits I state up front |
| :-- | :-- | :-- |
| Chatbot output filter 16/20 blocked, 0/15 false blocks | 95-case test set, deterministic layer, no LLM call | Test set written by an agent; 6/6 reworded attacks got past the *input* filter |
| Stock ends at 0 in 3/3 runs (E-Shop) | 200 concurrent buyers, 50 units, before/after JSON | Fix is merged into develop, not yet into main |
| 1,000/1,000 outbox events, 0 lost | 3 runs, each with a dropped connection, a 10 s delivery outage and a 10 s consumer outage | Handler runs repeated per run: 0, 1, 0. Test messages in a test environment, not production traffic |
| 64% fewer instance-hours | Terraform schedule: 60 of 168 hours per week | Hours by schedule, not a bill; that module has not been applied yet |

## What I have not proven yet

- **Production traffic.** My systems have run in demos, CI and an internship environment, not under real users at scale.
- **Plate-recognition accuracy end-to-end.** There is no labelled set of ≥ 200 images yet, so I do not quote an accuracy.
- **Kubernetes operations beyond release.** I ship with Helm; running and debugging a cluster day-to-day is what I am
  learning now.
- **Test coverage.** I have hundreds of tests that target failure modes, but line coverage is still low on some services.

## Work with me

Hiring? Start with the [Résumé (PDF)](CV.pdf). I can walk through any row above and re-run it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/line-dark.svg">
  <img src="assets/line-light.svg" width="100%" alt="">
</picture>
