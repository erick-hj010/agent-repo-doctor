<div align="center">

# Agent Repo Doctor

![Version](https://img.shields.io/badge/version-0.4.0-blue)

**A repository repair workflow for Muse: evidence based review, owner approved fixes, tests, local verification, and push checks.**

It starts with a read only inventory and a proposed plan. Approval covers only the explicitly listed scope; writes, external sharing, semantic or data decisions, local commits, and pushes each require approval at their respective gates in the skill. Unresolved items do not block independent, approved read only work. Built for personal agent workflows that need a repository maintenance process others can inspect.

</div>

## Closed loop

```text
Inventory and baseline
    ↓
Evidence based review → repair plan → owner approval
                                  ↓
Parallel tasks → implementation → independent second path review
                                  ↓
Regression tests → local verification → results and progress log
                                  ↓
Owner authorized push → verify remote branch and commit ID → report
```

Each finding links to evidence. Work that was not run, is blocked, or cannot be confirmed is marked “unverified.” Rate limits are recorded and task dispatch is adjusted; before switching channels, recheck authorization, data scope, queue, and current working tree.

## How it differs from a typical code review

| Typical code review | Agent Repo Doctor |
| --- | --- |
| Primarily identifies code issues | Starts from repository baseline and evidence, then tracks disposition and reporting |
| Review comments are the main deliverable | Maps findings to fixes, regression tests, and local verification evidence |
| The same path may inspect its changes | Requires an independent second path to review the patch and original finding |
| Test status may be summarized as passing | Records command, exit code, and environment; skipped or blocked work stays unverified or not passed |
| Push verification is usually out of scope | Pushes only with owner authorization, then checks the remote target and commit ID |

## Security and approval boundaries

- Initial inventory is read only. Before edits, present scope, paths, risks, verification steps, and data categories for any external channel, then wait for owner approval.
- Deleting data, changing retention or privacy semantics, breaking compatibility, and pushing directly to a protected or default branch require explicit approval for that decision.
- Do not send material to external channels by default. After separate per-use approval, send only the minimum material necessary for the task that has been independently verified as publicly accessible without authentication and free of sensitive content. Never send private or public-status-unknown code, even if sanitized, shortened, or authorized. Credentials, personal information, production data, raw logs, and local handoff bundles must not be sent.
- Do not read or echo credential contents. Check only necessary properties such as file permissions; a permission requirement in these instructions is not evidence that an environment meets it.
- This package consists of Markdown instructions and templates, with no executable code, scripts, install hooks, or bundled binaries. This does not establish that downstream tools or target repositories are safe.

## Install (placeholder command)

Replace `<owner>` with the actual publisher. This command is a format example; its source and availability are unverified.

```sh
npx skills add <owner>/agent-repo-doctor
```

## Package contents

- `SKILL.md`: entry routes, review plan, owner approval, parallel work, patch review, verification, and push workflow.
- `references/`: review checklist, delegation and channel handoff, and verification and push checklist.
- `examples/`: fictional, sanitized workflow and channel handoff records; they do not claim real test results.
- `SECURITY.md`, `CHANGELOG.md`, `LICENSE`: security boundaries, change history, and license information.

## Verification status

This skill package provides process guidance; it does not claim runtime, repair effectiveness, security, or performance validation on a real repository. Verify each target repository locally against its actual changes. If the remote cannot be read, mark push status “unverified.” Package numbers are identified by context as workflow defaults, experience based suggestions, fictional examples, or sourced local measurements. Record the source for values used in real tasks; they are not performance guarantees.

## Translation note

This English version is a non-normative reference. The Chinese README is normative for security boundaries. Key boundary: send nothing by default; each external transfer requires separate approval and may contain only the verified public, non-sensitive minimum necessary material. Private or uncertain-status code is never sent, including when sanitized or authorized. See [the normative Chinese security section](README.md#安全与授权边界).
