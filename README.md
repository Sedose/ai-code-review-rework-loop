# A Finding Is Not a Command

Why a fully automatic AI code review and pull request rework loop might be the wrong direction

**Phase 1 — Seed reasoning and open questions**

This document is an ongoing investigation based on my practical experience with AI-assisted software development. It explores what happens when we connect an AI code review agent and a pull request rework agent into a fully automatic review–rework loop.

My own observations and reasoning are the starting point. I use AI to help develop these ideas and look for external evidence in engineering publications, official documentation from companies such as Anthropic, Google and OpenAI, and academic studies. These sources help us support, question and refine the initial reasoning.

For now, the investigation follows my perspective rather than attempting to cover every possible perspective on AI-assisted code review. The classifications and conclusions are subject to revision as we find new evidence.

## Table of contents

1. [Problem statement](#1-problem-statement)
2. [Classification of code review findings](#2-classification-of-code-review-findings)
3. [The developer workflow today](#3-the-developer-workflow-today)
4. [Evidence, context and escalation](#4-evidence-context-and-escalation)
5. [The human-governed review–rework loop](#5-the-human-governed-reviewrework-loop)
6. [What changes in a fully automatic loop?](#6-what-changes-in-a-fully-automatic-loop)
7. [Open investigation branches](#7-open-investigation-branches)
8. [Working thesis](#8-working-thesis)
9. [External evidence and references](#9-external-evidence-and-references)
10. [Glossary](#10-glossary)

## 1. Problem statement

Suppose we already have two AI agents:

- A code review agent that reviews a pull request, finds potential issues and reports them as pull request comments.
- A pull request rework agent that receives findings, makes changes to the code and pushes commits.

It does not matter which AI models, frameworks or services we use to build these agents.

Now suppose we connect the two agents so that they work together automatically. The review agent reports findings, the rework agent fixes them, and the review agent reviews the updated code again. The loop continues until it meets a stopping condition, such as reaching a configured iteration limit ([E01 — Anthropic](#e01-review-iteration-cap), [E08 — Google ADK](#e08-google-adk-fix-loop-iteration-limit), [E09 — academic study](#e09-academic-study-code-repair-iteration-limit)) or completing a review with no findings.

```mermaid
flowchart TD
    PR[Pull request] --> Review[AI code review agent]
    Review --> Exit{Exit condition met?}
    Exit -->|Yes| Stop([Stop])
    Exit -->|No| Findings[Unclassified review findings]
    Findings -->|Direct input without human classification| Rework[AI pull request rework agent]
    Rework -->|Push commits| PR
```

Both agents are useful on their own. The question is: what problems can arise when we pass findings directly from the review agent to the rework agent without first asking a human to classify them?

## 2. Classification of code review findings

The first three classifications we identified (fix now, fix later and false positive) come from practical experience with AI-assisted code review. We added a fourth (will not fix) after looking at how [GitHub Code Scanning](https://docs.github.com/en/code-security/how-tos/manage-security-alerts/manage-code-scanning-alerts/triage-alerts-in-pull-requests) handles real issues that do not need to be fixed.

For this investigation, we use four categories to decide what to do about a reported issue:

| Classification | Meaning | Action |
| --- | --- | --- |
| True positive — fix now | The issue is real and should be fixed as part of the current work item. | Fix it in the current pull request. |
| True positive — fix later | The issue is real, but fixing it is outside the scope of the current work item. | Address it in a separate work item. Use an existing work item or create a new one if needed. |
| True positive — will not fix | The issue is real, but we decide not to fix it. For example, the affected component is scheduled to be removed. | Accept the issue without planning a fix. |
| False positive — do not fix | The reported issue is not real in this context. For example, the scenario described by the reviewer cannot occur. | Dismiss the finding. |

An AI reviewer can report a false positive because it has incomplete, outdated or irrelevant information, or because it misunderstands the information it has. Even when the reported issue is real, it does not necessarily need to be fixed in the current pull request.

When an AI code review agent reports a finding, it is reporting a potential issue. We need to determine whether the issue is real and, if it is, whether we should fix it now, fix it later or leave it unfixed.

**A finding is not a command. It requires classification before action.**

Sometimes we do not have enough information to make that decision. In that case, we collect more evidence or ask someone who can help us make the decision. Until then, the finding remains unclassified. This is a temporary state, not an additional classification.

Other tools and studies distinguish between valid issues deferred for later and false positives ([E10 — SonarQube](#e10-sonarqube-deferred-fixes)). They also describe duplicate findings, issues outside the scope of the current change, intentional design decisions, accepted trade-offs and issues that have already been fixed ([E11 — CodeRabbit study](#e11-coderabbit-developer-feedback), [E12 — multi-agent study](#e12-developer-responses-across-ai-review-agents)). Findings can also be grouped by severity or type ([E13 — Qodo](#e13-qodo-finding-attributes)), and reviewers can distinguish optional suggestions from actionable issues ([E14 — Google](#e14-google-optional-review-suggestions), [E15 — OpenAI](#e15-openai-actionable-review-findings)).

These distinctions are useful, but we are not trying to classify every review comment or cover the entire lifecycle of a finding. For example, a duplicate finding may describe a real issue but does not require a separate fix. An optional improvement may not be a defect at all. Our four categories focus on the decision about whether to fix a reported issue. We leave the more detailed classifications for future investigation.

## 3. The developer workflow today

As a developer, I implement a work item, run the services locally, execute API tests using tools such as Bruno or Postman, and debug the application when necessary. In a complex flow, inspecting runtime behavior and variable values can provide confidence about how the implementation actually behaves.

These activities may be performed manually or with agent assistance. An agent could also help capture runtime evidence by instrumenting or debugging a particular execution path.

After implementation, or in parallel with validation, I run an AI code review. The reviewer may receive runtime evidence and retrieve source code, API specifications, internal documentation and documentation for external systems.

The reviewer produces findings or reports none. I investigate and classify the findings before deciding which ones to pass to the rework agent. After approved changes are implemented, I may review the resulting source code again and repeat the process as appropriate.

The number of iterations is a decision driven by the work, not necessarily a fixed constant.

## 4. Evidence, context and escalation

The information available to a reviewer may include:

- Source code and the changes introduced by the pull request.
- Runtime evidence, execution traces, logs, API responses and test results.
- API specifications and internal or external documentation.
- Work item descriptions, acceptance criteria and related work items.
- Business requirements and previous engineering decisions.

Documentation can be stale. For example, a third-party API may behave differently in practice from what its documentation describes. Runtime observations can expose such discrepancies, although they do not by themselves prove that all execution paths behave identically or that the observed behavior is intended.

Some context also resides with people rather than in systems accessible to an agent.

For many findings, a developer can establish the appropriate disposition independently. For others, the specification, code, runtime evidence and available context are insufficient to determine what the system should do or what belongs in the current work item.

The developer may need to escalate to a team lead, technical lead, architect, business analyst or other engineer. In some cases, the decision may ultimately require input from the client.

The problem can therefore involve both missing evidence and unresolved decisions about intended behavior or scope.

## 5. The human-governed review–rework loop

The existing workflow is already partially automated:

1. The code review agent examines the current pull request and publishes findings.
2. The developer investigates and classifies those findings using the available evidence, business context and scope.
3. Unclear findings are escalated to the appropriate people.
4. Only findings classified as fix now are passed to the rework agent. Findings classified as fix later, will not fix or false positive do not trigger changes in the current pull request.
5. The rework agent implements approved changes and updates the source code.
6. The updated code can be reviewed again, with the new findings undergoing the same classification process.

The human currently performs two distinguishable responsibilities:

- **Orchestration:** coordinating agents, transferring approved findings, initiating subsequent reviews and deciding when to stop.
- **Classification and decision authority:** determining whether a finding is valid, belongs in scope and should lead to a change, or escalating that decision.

The human is not necessarily implementing every fix. The central responsibility is governing which changes the agents are allowed to make.

## 6. What changes in a fully automatic loop?

In the proposed fully automatic workflow:

1. The reviewer publishes findings.
2. The rework agent consumes those findings and modifies the source code.
3. The reviewer examines the modified code, and the loop repeats.

If there is no reliable classification and authorization step between review and rework, an unclassified finding becomes an action.

A false positive can trigger an unnecessary or incorrect change. A true positive that belongs to a separate work item can expand the scope of the current pull request. The rework agent may also fix a real issue that we have deliberately decided not to fix. Changes based on an incorrect interpretation of intended behavior can introduce business functionality regressions. Repeated iterations may compound unnecessary changes and generate additional review work.

A more capable model, richer context and additional runtime evidence may help, but the concern is not limited to model accuracy. A valid finding and a justified change within the current scope are different things.

A loop that stops after a fixed number of iterations or when no more findings are reported does not, by that fact alone, establish that its changes were justified.

If classification or scope is unclear, my initial position is that the loop should stop and ask for a decision rather than automatically modify the code.

## 7. Open investigation branches

The following questions derive from the seed reasoning. They are not established conclusions and have not yet been evaluated against research literature.

### 7.1. Can a dedicated finding classification agent replace human classification?

Rather than connecting the reviewer directly to the rework agent, could a dedicated classification agent evaluate findings?

Consider an agent with broad access to source code, runtime evidence, logs, relevant data, documentation and work item context. Investigate whether it could reliably determine validity and scope, recognize contradictory or insufficient evidence, and escalate unresolved cases.

Access to sensitive runtime or production data would itself require investigation of authorization, minimization, security and retention constraints. Zero data retention is one possible consideration, not a substitute for those controls.

Distinguish evidence retrieval from the authority to resolve ambiguity or make a business decision that has not yet been made.

### 7.2. Can orchestration be automated independently of classification?

The human's role as orchestrator is not necessarily inseparable from the role of classifier.

Could an automated orchestrator manage review and rework iterations, present findings for human decisions, forward only approved findings, track deferred findings, accepted issues and false positives and pause when escalation is required?

Should orchestration be automated, and under what conditions? This is distinct from whether classification itself can be automated.

### 7.3. What is the incremental benefit of automated orchestration?

If the loop still requires human classification on each iteration, what benefit does automating the loop provide beyond the already automated review and rework capabilities?

Compare the existing human-governed workflow with automated orchestration that retains human decision authority. Possible dimensions of comparison include developer effort, cognitive load, elapsed time, context switching, quality of decisions and the cost of unnecessary changes.

The answer should not be assumed in either direction. Automation might reduce coordination overhead, or the remaining classification work and added orchestration complexity might limit its value.

### 7.4. Under what conditions could a fully autonomous loop be justified?

Investigate when a finding can be classified and acted upon without additional human involvement, how scope and authority can be represented, and when the system must abstain or escalate.

Iteration limits, convergence, stopping conditions and verification of changes are related but separate design questions. They will be investigated without treating them as substitutes for classification.

## 8. Working thesis

The problem with a fully automatic review–rework loop is not simply that an AI reviewer may make mistakes. It is that directly coupling the two agents can turn a potential issue into a source code modification without first establishing the validity, scope and authorization of that change.

We can automate review and the implementation of approved fixes without necessarily automating the decisions that connect them.

Whether classification can be delegated, whether orchestration should be automated, and whether the resulting loop delivers measurable incremental value remain open questions.

## 9. External evidence and references

Each evidence block has a stable identifier, a source link and a verbatim excerpt, with optional context and interpretation. Sources include engineering reports, technical tutorials and published academic research.

### E01 Review iteration cap

**Source:** [How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/) — Addy Osmani, Morgan Westlee Lunt and Qing Wang — October 15, 2026.

**Original passage:** [How we make the reviewer better](https://claude.dev/blog/solving-code-review-at-anthropic/#:~:text=A%20round%20cap.%20After%20three%20rounds%2C%20the%20reviewer%20asks%20the%20author%20to%20step%20back%20and%20reconsider%20the%20approach.)

> A round cap. After three rounds, the reviewer asks the author to step back and reconsider the approach.

### E02 Automated finding validation

**Source:** [How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/) — Addy Osmani, Morgan Westlee Lunt and Qing Wang — October 15, 2026.

**Original passage:** [Layer by layer — AI review on every pull request](https://claude.dev/blog/solving-code-review-at-anthropic/#:~:text=votes%20on%20each%20finding)

> votes on each finding

**Context:** Independent agents verify reported defects before publication. The system identifies issues that predate the PR and requires each posted finding to be fixed or closed with an explanation.

**Relevance to our investigation:** Sections 2 and 7.1: an existing implementation of automated validity screening. It does not establish that a verified defect belongs in the current work item; the article's severity labels are not equivalent to our four classifications.

### E03 Human authority and risk

**Source:** [How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/) — Addy Osmani, Morgan Westlee Lunt and Qing Wang — October 15, 2026.

**Original passage:** [Where humans stay in the loop](https://claude.dev/blog/solving-code-review-at-anthropic/#:~:text=taste%20and%20scope)

> taste and scope

**Context:** The team retains human control over direction, risky code and architecture. Approval requirements vary with risk; certain low-risk changes can proceed after automated checks without human approval.

**Relevance to our investigation:** Sections 4, 5 and 7.4: evidence for risk-sensitive delegation and retained decision authority. It also challenges any assumption that every individual finding necessarily requires manual classification.

### E04 Runtime verification

**Source:** [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/) — Addy Osmani — November 16, 2026.

**Original passage:** [Verification means running the change](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/#:~:text=run%20the%20service%20locally)

> run the service locally

**Context:** The article recommends exercising real applications alongside end-to-end, property-based and differential testing.

**Relevance to our investigation:** Sections 3, 4 and 7.1: a classification agent can gather execution evidence. Observed behavior alone does not establish intended behavior or the scope of a justified change.

### E05 Verification escalation after three rounds

**Source:** [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/) — Addy Osmani — November 16, 2026.

**Original passage:** [Failing tests require human attention](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/#:~:text=after%20three%20rounds%2C%20Claude%20stops%20and%20brings%20in%20a%20human)

> after three rounds, Claude stops and brings in a human

**Context:** The threshold applies when an automated check continues to fail despite repair attempts.

**Relevance to our investigation:** Sections 6 and 7.4: an actual stop-and-escalate policy, distinct from E01's reconsideration threshold. This is a test-repair loop, not evidence that the code review–rework loop has the same exit condition.

### E06 Independent verification rules

**Source:** [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/) — Addy Osmani — November 16, 2026.

**Original passage:** [Changes can't modify their own checks](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/#:~:text=modify%20their%20own%20checks)

> modify their own checks

**Context:** Review criteria are read from a protected branch rather than the proposed changes. The team evaluates raw findings, verified findings and final review results separately.

**Relevance to our investigation:** Sections 6 and 7.1: independent criteria and stage-level evaluation can improve the reliability of automated classification and verification, without resolving scope by themselves.

### E07 Validity versus importance

**Source:** [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/) — Addy Osmani — November 16, 2026.

**Original passage:** [Test your checks on what actually matters](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/#:~:text=a%20must-fix%2C%20a%20should-fix%2C%20or%20a%20nit)

> a must-fix, a should-fix, or a nit

**Context:** The author distinguishes whether an issue is valid from the priority of addressing it, and describes the separate treatment of pre-existing defects.

**Relevance to our investigation:** Sections 2 and 7.1: directly relevant to the distinction between a genuine finding and a justified action. Importance and work-item scope are related but different; this is not a validation of our exact four-way classification.

### E08 Google ADK fix loop iteration limit

**Source:** [Building a Production AI Code Review Assistant with Google ADK](https://codelabs.developers.google.com/adk-code-reviewer-assistant/instructions?hl=en) — Google Codelabs (technical tutorial).

**Original passage:** [Module 6 — Max Iterations Exit](https://codelabs.developers.google.com/adk-code-reviewer-assistant/instructions?hl=en#:~:text=After%203%20complete%20iterations%2C%20loop%20exits%20regardless%20of%20escalate)

> After 3 complete iterations, loop exits regardless of escalate

### E09 Academic study code repair iteration limit

**Source:** [Helping LLMs improve code generation using feedback from testing and static analysis](https://link.springer.com/article/10.1007/s44163-026-01009-5) — Greta Dolcetti, Vincenzo Arceri, Eleonora Iotti, Sergio Maffeis, Agostino Cortesi and Enea Zaffanella, *Discover Artificial Intelligence*, March 5, 2026 (research article).

**Original passage:** [Section 5.2 — Safety](https://link.springer.com/article/10.1007/s44163-026-01009-5#:~:text=the%20regeneration%20phase%20for%20fixing%20the%20vulnerabilities%20is%20iterative%20and%20can%20be%20repeated%20for%20a%20maximum%20of%206%20iterations)

> the regeneration phase for fixing the vulnerabilities is iterative and can be repeated for a maximum of 6 iterations

### E10 SonarQube deferred fixes

**Source:** [SonarQube Server 2026.1 — Introduction to issues](https://docs.sonarsource.com/sonarqube-server/2026.1/user-guide/issues/introduction) — Sonar documentation.

**Original passage:** [Issue status](https://docs.sonarsource.com/sonarqube-server/2026.1/user-guide/issues/introduction#:~:text=You%20can%20accept%20an%20issue%20to%20fix%20it%20later)

> You can accept an issue to fix it later

### E11 CodeRabbit developer feedback

**Source:** [Is Agentic Code Review Helpful? Mining Developers' Feedback to CodeRabbit Reviews in the Wild](https://arxiv.org/abs/2607.03316) — Hong Yi Lin, Mingzhao Liang, Patanamon Thongtanunam and Kla Tantithamthavorn — July 3, 2026 (arXiv preprint).

**Original passage:** [Abstract — rejection reasons](https://arxiv.org/abs/2607.03316#:~:text=false%20positives%2C%20redundant%2C%20or%20out%20of%20scope%2C%20as%20well%20as%20misalignment%20with%20developer%20intent%20and%20coding%20practices)

> false positives, redundant, or out of scope, as well as misalignment with developer intent and coding practices

### E12 Developer responses across AI review agents

**Source:** [“Go Home Copilot, You're Drunk”: Understanding Developer Responses to Agent-Generated Code Review Comments](https://arxiv.org/abs/2607.21997) — Shamse Tasnim Cynthia, Ratnadira Widyasari, Banani Roy, Ting Zhang and David Lo — July 24, 2026 (arXiv preprint).

**Original passage:** [Abstract — discussion patterns](https://arxiv.org/abs/2607.21997#:~:text=ten%20discussion%20patterns%20explaining%20why%20comments%20remain%20unresolved)

> ten discussion patterns explaining why comments remain unresolved

### E13 Qodo finding attributes

**Source:** [Tune what your reviewers see first: Qodo Advanced Configurations](https://www.qodo.ai/blog/tune-what-your-reviewers-see-first-qodo-advanced-configurations/) — Qodo (product documentation article).

**Original passage:** [What you can configure](https://www.qodo.ai/blog/tune-what-your-reviewers-see-first-qodo-advanced-configurations/#:~:text=severity%2C%20the%20type%20of%20issue%2C%20its%20category%2C%20or%20how%20relevant%20it%20is%20to%20this%20particular%20change)

> severity, the type of issue, its category, or how relevant it is to this particular change

### E14 Google optional review suggestions

**Source:** [What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for) — Google Engineering Practices.

**Original passage:** [Style](https://google.github.io/eng-practices/review/reviewer/looking-for#:~:text=a%20nitpick%20that%20you%20think%20would%20improve%20the%20code%20but%20isn%E2%80%99t%20mandatory)

> a nitpick that you think would improve the code but isn’t mandatory

### E15 OpenAI actionable review findings

**Source:** [Build Code Review with the Codex SDK](https://developers.openai.com/cookbook/examples/codex/build_code_review_with_codex_sdk) — OpenAI Cookbook (technical tutorial).

**Original passage:** [Code review prompt](https://developers.openai.com/cookbook/examples/codex/build_code_review_with_codex_sdk#:~:text=Flag%20only%20actionable%20issues%20introduced%20by%20the%20pull%20request.)

> Flag only actionable issues introduced by the pull request.

These sources motivate further investigation of classification, convergence, escalation and the measurable value of automation. They do not settle the working thesis.

## 10. Glossary

### Work item

A work item is a piece of work that needs to be completed. It describes what needs to be done and includes acceptance criteria that define when the work is considered complete. It may be tracked as a Jira ticket, a GitHub issue or an equivalent entry in another issue tracker.

Throughout this document, we use the term **work item**.

---

Phase 1 consolidates the original reasoning. Subsequent phases will investigate evidence and counterarguments, revise the thesis where warranted, and prepare a publication. The original seed reasoning contains no external research or private project examples; Section 9 records external engineering evidence separately.
