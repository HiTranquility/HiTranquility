# How I work — with evidence

[← Profile](README.md) · [Résumé (PDF)](CV.pdf)

## Principles

1. **Reproduce the failure before fixing it.** A concurrency bug gets a test that loses stock first; the fix is done
   when that same test passes, three runs in a row.
2. **Every number has a source and a re-run command.** If a figure cannot be measured again, it does not go on this
   page — or it is labelled as an estimate.
3. **Write the decision down when it is made.** Choices with alternatives become ADRs in the same session, with the
   options that lost and why.
4. **Cheapest level first.** Read before running, run headless before opening an app, ask before touching the
   network or money. This became the cost levels L0–L3 in Outrigger.
5. **The one who writes is not the one who checks.** One agent implements, a second reviews against project rules
   before commit — added after three bugs passed build and tests.

## The workflow I use with AI agents

```mermaid
flowchart LR
    R["Request<br/>REQ: verbatim + 'done means'"] --> G{"Gate<br/>2–4 options, cost level"}
    G -->|human picks| B["Build in slices<br/>schema & UI gates"]
    B --> Q["Quality gate<br/>tests · measured numbers"]
    Q --> V["Independent review<br/>second agent"]
    V --> P["Report<br/>what ran · evidence · not done"]
    P -. decision .-> A[("ADR")]
    subgraph Guard["Outrigger guard (always on)"]
      direction TB
      X["destructive actions blocked"] --- Y["approvals bound to exact input"] --- Z["restorable trash · records"]
    end
```

This is what [Outrigger](https://github.com/HiTranquility/outrigger-agent) enforces: the agent runs at full speed
with every permission, and the human keeps the decisions. The same method, packaged per domain, is Outrigger Pro.

## Evidence

| Claim | How it was measured | Limits I state up front |
| :-- | :-- | :-- |
| ONNX detector 1.7–1.9× faster (IPLMS) | 3 benchmark runs after removing a fake benchmark that slept 12 ms; raw JSON per run | Model only, CPU. Inside the real `detect_plate` step the gain is unstable (0.54–1.58×); the full pipeline is dominated by OCR; the Docker image does not enable ONNX yet |
| Chatbot output filter 16/20 blocked, 0/15 false blocks | 95-case test set, deterministic layer, no LLM call | Test set written by an agent; 6/6 reworded attacks got past the *input* filter |
| Stock ends at 0 in 3/3 runs (E-Shop) | 200 concurrent buyers, 50 units, before/after JSON | Fix lives on a bug branch not yet merged |
| 1,000/1,000 outbox events, 0 duplicates | Consumer killed mid-run, 3 runs | Test environment, not production traffic |
| 64% fewer instance-hours | Terraform schedule: 60 of 168 hours per week | Hours by schedule, not a bill; that module has not been applied yet |
| Outrigger guard | Unit tests plus built-in self-test rule cases, run on Windows | Enforced on Claude Code and Antigravity only; Codex and Cursor read the rules but have no hook yet |

## What I have not proven yet

- **Production traffic.** My systems have run in demos, CI and an internship environment, not under real users at scale.
- **Plate-recognition accuracy end-to-end.** There is no labelled set of ≥ 200 images yet, so I do not quote an accuracy.
- **Kubernetes operations beyond release.** I ship with Helm; running and debugging a cluster day-to-day is what I am
  learning now.
- **Test coverage.** I have hundreds of tests that target failure modes, but line coverage is still low on some services.

## Work with me

- Hiring: start with the [Résumé (PDF)](CV.pdf); I can walk through any row above and re-run it.
- Outrigger Pro packs or a workflow built for your own process:
  [open an inquiry](https://github.com/HiTranquility/outrigger-agent/issues/new?template=pro-pack-inquiry.yml).
