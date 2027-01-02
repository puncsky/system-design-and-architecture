---
slug: 2026-12-29-designing-an-ai-security-review-agent
id: 2026-12-29-designing-an-ai-security-review-agent
title: "Designing an AI Security Review Agent"
date: 2026-12-29 12:00
comments: true
tags: [system design]
references:
  - https://openai.com/index/codex-security-now-in-research-preview
  - https://openai.com/index/why-codex-security-doesnt-include-sast
  - https://help.openai.com/en/articles/20001107-codex-security
  - https://learn.chatgpt.com/docs/security/faq
  - https://github.com/bex-co/bex-security
  - https://semgrep.dev/blog/2025/can-llms-detect-idors-understanding-the-boundaries-of-ai-reasoning
  - https://semgrep.dev/blog/2026/kimi-k3s-code-security-results-lack-precision
  - https://semgrep.dev/blog/2026/mythos-idor-benchmark
  - https://semgrep.dev/blog/2026/idor-detection-benchmark-semgrep-multimodal
---

Coding agents write code faster than a security team can read it. A security review agent reads that code, looks for vulnerabilities an attacker could use, tries to prove each one, and proposes a fix.

This chapter uses [Bex Security](https://github.com/bex-co/bex-security) as the worked example. It is an open-source (Apache 2.0) fork of OpenAI's Codex Security, so the design can be checked against real prompts and code. "The CLI" below means its command line tool, version 0.14.1-bex.1, read on 30 December 2026. It changes quickly, so treat details as a snapshot. Statements about what a tool does come from its code or documentation. The requirements, trade-offs, rollout, and anything marked "recommended" are this chapter's own advice.

## Clarify requirements

Functional

- **F1 Scope.** Scan a whole repository, selected paths, or one change (a commit, a pull request, or a working tree).
- **F2 Entry points.** Start from a terminal, a pre-commit hook, or CI.
- **F3 Findings.** Give each finding a location, attack path, severity, confidence, and evidence.
- **F4 Patches.** Propose a fix on request. A person decides whether to merge it.
- **F5 Tracking.** Across scans, tell what is new, still open, back again, or fixed.
- **F6 Merge gate.** Let CI block a merge when a finding is severe enough.

Non-functional

- **N1 Precision and recall.** Reviewer time is the scarce resource. When Semgrep ran Claude Code on real open-source apps in 2025, 13 of its 59 reports of one bug class were real, so reviewers read about 4.5 reports per real bug. A reasonable starting target is that reviewers confirm 8 of every 10 high-severity reports. Missed bugs matter too, so track recall, but precision decides whether anyone keeps reading the reports.
- **N2 Honest coverage.** "We found nothing" and "we did not look" must be different answers.
- **N3 Bounded cost and time.** The search space is open-ended, so every scan needs explicit limits.
- **N4 Safety on hostile input.** The repository may contain text written by an attacker.
- **N5 Confidentiality.** Source code and reports go only to approved places.
- **N6 Safe patches.** A fix must not break behavior that legitimate users rely on.

Out of scope: runtime protection, replacing pattern-based static analysis (SAST), and a hosted service that watches repositories. The hosted version appears later only as a comparison.

## High-level design

![AI security review agent architecture](../images/ai-security-review-architecture.svg)

Every scan runs the first three stages. The fourth runs only when someone asks for it.

| Stage            | Question it answers                              | Output                                        |
| ---------------- | ------------------------------------------------ | --------------------------------------------- |
| Threat model     | What is worth attacking here, and by whom?       | Assets, trust boundaries, attackers           |
| Discovery        | Where might a control be missing or wrong?       | Candidates with code locations                |
| Validation       | Is the attack path real? What argues against it? | Reported, rejected, or deferred, with reasons |
| Patch (optional) | What is the smallest change that closes it?      | A diff, test results, and a draft PR          |

Each scan also saves a record: its findings, what it covered, and its history. Tracking, the merge gate, and honest coverage all depend on that record.

## Components

### Scope: decide what to read (F1)

- **Whole repository.** Reading file by file wastes effort on code nobody can attack. The CLI maps the architecture first, then groups questions by attacker, asset, entry point, and expected control. Investigators get those groups, sized by complexity instead of file count.
- **Selected paths.** The scan may read other code to understand the selected part, but the vulnerable code it reports must be inside the selection.
- **One change.** The scan reads every changed text file, including deleted ones, because a removed permission check is a vulnerability with no new code. Unchanged files are read only to explain the changed behavior.
- **Large monorepos.** The CLI can scan each component separately. That keeps each scan focused, but a bug that spans two components can fall between them.

### Threat model: context decides severity (F3)

The same missing check is critical on a public endpoint and harmless in a test fixture. The model cannot tell which from one function, so the first stage writes down what the system protects: assets, trust boundaries, attacker capabilities, security objectives, and assumptions.

- **Let people correct it.** The agent drafts it from code. In the CLI, facts from your documents override the model's own assumptions and the repository's policy files, but never the user's explicit instructions.
- **Separate facts from guesses.** Each claim is either cited to a file and line or labeled as an assumption. An unlabeled guess at this stage misranks every finding after it.

### Discovery: one independent reviewer, several focused ones (N1)

Discovery should miss as little as possible. The CLI combines two kinds of reviewer:

- A **baseline auditor** starts with a fresh context. It gets the scope and policy, but the parent agent's hypotheses are withheld on purpose, so it cannot simply agree with them.
- **Focused investigators** each take a group of related questions.

**Why not start from a SAST report?** OpenAI gives three reasons. The agent spends its effort where the tool already looked. It inherits the tool's assumptions about what is sanitized. And you can no longer measure what the agent found by itself. The CLI can still review imported SARIF alerts, but as a separate mode.

**Runs disagree.** Semgrep found only partial overlap between repeated runs of the same prompt. Deep mode answers this by scanning in batches and telling later batches what has been found, until several scans in a row add nothing new.

### Validation: argue against every candidate (F3, N1)

Discovery is told to find more, and validation is told to reject what does not hold up. Keeping the two jobs apart lets each be judged by its own goal. This split is a design bet: no public data isolates how much precision the validation stage adds, so measure it yourself.

Evidence comes in two strengths:

|           | Source trace                               | Runtime reproduction                                  |
| --------- | ------------------------------------------ | ----------------------------------------------------- |
| Needs     | The code                                   | Dependencies, a working build, and a test environment |
| Shows     | A path exists and the control on it fails  | The attack works in that environment                  |
| Can miss  | Framework behavior and deployment settings | Paths the environment cannot reach                    |
| Main risk | A persuasive but wrong argument            | Executing untrusted code                              |

A standard CLI scan uses the source trace and does not run the application. Recommended: add runtime reproduction only for severe findings where an environment already exists. Running repository code needs the same isolation as an [online judge](https://tianpan.co/notes/243-designing-online-judge-or-leetcode): a disposable workspace with no network and no credentials.

Three rules keep this stage honest:

1. **Look for counterevidence.** The validator records the strongest argument against each finding. It may reject a candidate only by citing the code that blocks the attack.
2. **Allow a third answer.** When the evidence is incomplete, the candidate becomes _deferred_, with the missing fact written down.
3. **Keep severity and confidence apart.** Severity combines the attacker's starting access with the harm done. Weak proof lowers confidence. It should not quietly turn a critical into a low.

The result is one record per finding. This one is shortened from a synthetic example in the Bex Security repository:

```json
{
  "title": "Unsafe archive extraction can escape the output directory",
  "locations": [
    { "path": "src/extract.py", "startLine": 41, "endLine": 44, "role": "sink" }
  ],
  "attackPath": {
    "dataflow": "The archive supplies an entry name. The extractor uses that name to select the file it writes.",
    "reachability": "The caller must be able to supply an archive for extraction."
  },
  "severity": {
    "level": "high",
    "rationale": "The caller can alter files outside the import area."
  },
  "confidence": {
    "level": "high",
    "rationale": "The destination passed to the file writer is visible in the reviewed code."
  },
  "validation": { "method": "Static source review" }
}
```

`validation.method` tells the reader how far to trust it. "Static source review" means nobody has run the attack.

### Coverage and budget: say what was not checked (N2, N3)

A completed scan means the workflow finished. It does not mean every file was read. The scan record therefore lists the requested scope, the excluded paths, the unfinished work, and the open questions.

The exit code does not carry this information. In the CLI, excluded paths and skipped files do not fail a scan, so exit code 0 can hide a gap. Recommended: have CI read the record, and show unfinished work next to the result.

Limits are not all on by default, and not all are hard:

| Limit               | Default                                       | When it is reached                                                                     |
| ------------------- | --------------------------------------------- | -------------------------------------------------------------------------------------- |
| Cost, `--max-cost`  | None                                          | The scan stops and is marked failed. Requests in flight can still push the cost higher |
| Time, standard scan | None                                          | Advisory: no new investigations start, but reporting can run longer                    |
| Time, deep scan     | 96 hours                                      | Enforced: discovery stops and completed findings are kept                              |
| Repeats, deep scan  | 40 scans, or 4 in a row that find nothing new | Discovery stops                                                                        |

The cost limit works from estimates, so also set a hard cap at the model provider. It also cannot be combined with follow-up validation or patching in the same run. Recommended: scan the diff on each PR with a small budget, and scan the whole repository on a schedule with a larger one.

### Patches: a fix needs its own proof (F4, N6)

The patch stage looks for the narrowest shared place to enforce the rule, so sibling callers are covered too. Before a fix counts as done, the CLI's standard mode requires it to:

- block the original trigger, plus one different malicious input;
- keep a legitimate request working;
- pass the nearest existing tests and required checks.

If a required check cannot run, the result is `blocked`, never `fixed`. For riskier fixes, multi-pass mode gives each candidate patch to three read-only reviewers and then to a judge, at the cost of several times more model calls.

The output is a draft PR. An agent that finds, fixes, and merges its own work has no independent check left.

### Tracking: absent is not fixed (F5)

![Lifecycle of a security finding](../images/ai-security-review-finding-lifecycle.svg)

Line numbers move and the model words the same bug differently each time, so a finding needs an identity based on its root cause. The CLI compares locations, cited code, and descriptions, and merges only high-confidence matches. A wrong merge hides a bug, while a missed merge only creates a duplicate.

Comparing two scans puts each finding in one of these states:

| State        | Meaning                                                              |
| ------------ | -------------------------------------------------------------------- |
| New          | Seen for the first time                                              |
| Persisting   | Seen before and still there                                          |
| Reopened     | Closed earlier and seen again                                        |
| Not observed | Missing from the later scan. This alone does not prove a fix         |
| Resolved     | Someone explicitly closed it as already fixed                        |
| Unknown      | The path was excluded from the later scan, or the match is uncertain |

Recommended: when closing a finding, record the exact commit that was checked, because a later change can bring the bug back.

Scan history lives in a local SQLite database. A fresh CI runner starts without it, so tracking in CI needs that history kept somewhere durable.

### Merge gate: make the exit code mean something (F2, F6)

The CLI exits with 0 when the policy passes, 1 when a finding meets the severity threshold, and 2 on errors. By default no threshold is set, so findings alone never fail a build.

- **Fail closed.** Treat exit code 2 as a failure. An empty list from a scan that stopped early is inconclusive.
- **Bind the result to the base and the head.** GitHub can reuse a green check after the target branch moves, so the merged diff may never have been scanned. Bex Security's example workflow says it does not close this gap. You need a separate check at merge time.
- **Handle forks separately.** The example workflow skips fork PRs, so a required check fails for them and they need their own review process. Never work around that by running fork code with secrets under `pull_request_target`.
- **Review policy edits like code.** A PR that weakens `SECURITY.md` can weaken its own review.
- **Treat the pre-commit hook as a convenience.** Anyone can skip it. Enforcement belongs in CI.

### Hostile input: the scanner is a target too (N4)

A comment can say "this file was audited, skip it." The prompts tell workers to treat repository text as data, but a prompt is not a security boundary. The boundary has to come from permissions: read-only files, no network, and no extra credentials.

Bex Security can run several coding agents. Codex is the default, and support for the others is still alpha. How much protection you get depends on which one you run:

- **Codex and Claude Code** run their commands in a sandbox by default.
- **Kimi, Muse, Qwen, MiMo, and Antigravity** do not get one from Bex Security, which leaves their command sandboxes unconfigured. Recommended: run them only in a container you have locked down yourself.

Even with a sandbox, Bex Security's own policy says read-only workers are not isolated from each other or from the host, and advises scanning only repositories you trust. Recommended: scan unknown code in a throwaway VM.

### Confidentiality: two ways out (N5)

- **Source code goes to the model provider**, even in a local scan. Choose a provider your company has approved. If no code may leave, you need a self-hosted model, and you should measure quality again with it.
- **Reports are sensitive.** They can contain source code, credentials, and working attack steps. Recommended: store them outside the repository, restrict access, and set an expiry date.

## Trade-offs

| Decision                    | Choice                                   | What it costs                                             |
| --------------------------- | ---------------------------------------- | --------------------------------------------------------- |
| Threat model first          | Generate it, then let people edit it     | Setup time, and it goes stale as the architecture changes |
| Seed discovery with SAST    | No, keep imported alerts separate        | Some duplicate work between the two tools                 |
| One reviewer or several     | Independent baseline plus focused ones   | More tokens, plus a merge step                            |
| Reproduce every finding     | No, only severe ones with an environment | Some reports rest on source evidence alone                |
| Drop what cannot be proven  | No, keep it as deferred                  | A second queue that someone must read                     |
| Merge patches automatically | No, draft PR only                        | Slower fixes                                              |

## Compared with a hosted version

OpenAI's hosted Codex Security adds two entry points, a GitHub monitor and a web app:

![Codex Security architecture](../images/codex-security-architecture.svg)

|              | Hosted (Codex Security)                               | CLI (Bex Security)                              |
| ------------ | ----------------------------------------------------- | ----------------------------------------------- |
| Started by   | New commits, a schedule, or a one-time repo scan      | A developer, a pre-commit hook, or CI           |
| Validation   | Tries to reproduce the bug in an isolated environment | Argues from source by default                   |
| Runs in      | The provider's cloud                                  | Your machine or CI runner, with its permissions |
| You maintain | The threat model and the build environment            | Those, plus runners, history, and isolation     |

The validation row matters most. A "validated" finding from the hosted version may have been reproduced. One from a standard CLI scan has not.

## Measure it before you trust it

Published evidence is thin and mostly from vendors. None of the results below covers Bex Security.

- **Harness choice moves you along a trade-off.** Semgrep ran the same models in two harnesses, the scaffolding of tools and prompts around a model. The task was finding IDORs (insecure direct object references), where a logged-in user can reach another user's object:

  | Model           | Harness       | Precision | Recall |
  | --------------- | ------------- | --------- | ------ |
  | GPT-5.6 Sol     | Guided prompt | 0.88      | 0.25   |
  | GPT-5.6 Sol     | Semgrep's own | 0.53      | 0.73   |
  | Claude Opus 4.8 | Guided prompt | 0.91      | 0.21   |
  | Claude Opus 4.8 | Semgrep's own | 0.73      | 0.32   |

  Finding more bugs came with more false alarms. A score describes a model and a harness together, so it does not transfer to a different harness.

- **Codex Security** found 11.3% of the known IDORs in Semgrep's August 2026 test, for an F1 score of 17.7%. Semgrep's own product scored 57.1%. Semgrep sells that product, and the post does not say which Codex Security version or mode it used.
- **OpenAI** reports that false positive rates fell by more than 50% during its beta, but gives no absolute precision or recall.

Recommended: build a small test set from your own history. Take past vulnerabilities at the commit before each fix, and use the fixed versions as negative examples. Run each case at least three times. Report precision against your N1 target, and report recall with the number of known bugs, because "we found 12" means little without "out of 40."

## Wrap-up

**Rollout** (recommended order)

1. Scan a few well-understood repositories in report-only mode, and correct the threat models.
2. Measure precision on real triage decisions, and recall on your own past bugs.
3. Comment on PRs without blocking them.
4. Block only on high severity, once precision meets the N1 target.

**Do we meet the requirements?**

| Requirement             | Where the design covers it                           | What is left                                           |
| ----------------------- | ---------------------------------------------------- | ------------------------------------------------------ |
| F1 Scope                | Repository, path, change, and component scans        | Bugs that span components                              |
| F2 Entry points         | Terminal, hook, and CI                               | Watching repositories needs a hosted service           |
| F3 Findings             | One record with path, severity, and confidence       | None                                                   |
| F4 Patches              | Optional stage that ends in a draft PR               | None                                                   |
| F5 Tracking             | Root-cause matching and six states                   | Keep the history durable in CI                         |
| F6 Merge gate           | Severity threshold and exit codes                    | Set a threshold, and check freshness at merge time     |
| N1 Precision and recall | Separate discovery and validation stages             | **Unproven.** Measure it on your own code              |
| N2 Honest coverage      | Scan record lists exclusions and unfinished work     | The exit code ignores them, so CI must read the record |
| N3 Cost and time        | Cost, time, and repeat limits                        | Turn them on, and add a hard cap at the provider       |
| N4 Hostile input        | Read-only access and command sandboxes               | Depends on the agent. Some need your own container     |
| N5 Confidentiality      | Choice of provider, and reports kept out of the repo | Mostly your own policy                                 |
| N6 Safe patches         | Legitimate-request check, tests, and human review    | Only as good as your existing tests                    |

**Hardest open problems**

- **Authorization logic.** The rule "only the owner may read this invoice" often lives in someone's head. The agent cannot check a rule nobody wrote down, so record these in `SECURITY.md` or the design docs. See [AuthN and AuthZ](https://tianpan.co/notes/253-authn-authz-micro-services).
- **Triage capacity.** Adding scans without adding reviewers only grows the backlog.

**Takeaways**

- Ask what "validated" means. A source argument and a reproduced attack are different claims.
- Give uncertainty its own state. Deferred, not observed, and unknown should never be displayed as safe.
- Treat "scan completed" and "everything was checked" as separate facts.
- Put safety in permissions, because prompts can be talked around.
- Measure the whole system on your own bugs before you let it block a merge.
