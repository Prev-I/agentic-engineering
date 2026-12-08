# pstack

## What problem does it solve?

A process-skill plugin gives an agent discipline, but it leaves the agent to decide which process fits the task in front of it. The same feature request, bug report or refactoring can be handled with very different depth, and an agent that picks the wrong depth either over-engineers a one-line fix or under-investigates a bug whose cause is unknown.

pstack is a skill stack built around routing by task shape. Its Claude Code port installs one session-start hook that tells the agent to send any task that touches more than one file, involves a design choice, or has an unknown cause to a single router skill. The router picks one playbook for the task and follows it, linking to short principle skills at the point where each one applies.

## What role can it play?

pstack can replace a process-skill plugin such as Superpowers as the **workflow layer** of an agent setup:

- **Router**: one entry point that classifies the task and selects a playbook — feature, bug fix, investigation, refactoring, performance issue, multi-phase plan, prototype, shipping, opening a pull request, pausing and resuming work, and others.
- **Principles**: about twenty-five small skills such as "fix root causes", "prove it works" and "subtract before you add", read on demand rather than loaded up front.
- **Review**: an adversarial multi-model review, a deep diff audit split into correctness and maintainability passes, and a reviewer dedicated to removing comments that restate code.
- **Verification**: a skill that generates a project-local verification skill, so agents drive the application the way a user does instead of trusting unit tests alone.
- **Per-role model sheet**: a Markdown file that maps roles — feature work, bug fixing, judgment, review panels — to model families and reasoning effort, kept per user or committed per project.

It does not replace the **role layer**: agent definitions with fixed models, tools and permissions, and the rules that decide which role receives which work.

## Important boundaries

- **One router per session.** pstack and Superpowers both inject a mandate at session start, and pstack's mandate states that other mandates still apply. With both enabled, two routers compete for the same task. A project enables one of them.
- **Model choice moves into the sheet.** The router dispatches each delegate with an explicit model taken from the sheet, and its delegate agent defines no model of its own. Where models are pinned in agent definitions, the sheet becomes a second source of routing truth.
- **Delegates expect full tool access.** The router avoids subagent types that strip tools, so read-only review and search roles are not used inside its runs. An independent review by a separate role has to be dispatched after the run, not within it.
- **The setup skill writes instruction files.** It writes the sheet and appends an include line to the project's `CLAUDE.md`. A repository that keeps `CLAUDE.md` as a one-line import needs the sheet written by hand and included from a local, untracked file.
- **Two escalation ladders.** pstack sends work that keeps failing to its strongest-judgment model, while a role layer usually has its own escalation adviser with a structured request. Running both lets the same failure reach two expensive models by two routes, so one of them owns escalation and the other stays inside its panels.
- **A parent-model entry needs an unpinned delegate.** An `inherit-parent` or `auto` value in the sheet omits the model on the call, and the delegate agent's own definition then decides. Where the role layer pins that agent, the role runs on the pinned model rather than the parent's, so such values only mean what they say when the delegate defines no model.
- **Panel order is a routing choice.** Each panel seat runs one model per invocation, so listing the most expensive family in a panel spends it on every run. The cross-judge is the first pool entry from a family other than the parent's, which makes the order of that list decide who judges.
- **No requirements interview.** pstack can restate goals, sharpen a prompt and reframe a problem in expert vocabulary, but nothing in it interviews the human, round by round, about decisions that are still open.

### Filling the interview gap with single skills

Matt Pocock's skill collection ships as one plugin bundle, but its skills are plain folders and the self-contained ones can be copied individually. Four of them close the interview gap without overlapping pstack:

- **grilling**: maps open decisions as a tree and asks, in each round, every question whose prerequisites are settled, each with a recommended answer. It looks facts up itself through subagents and leaves only decisions to the human.
- **grill-me**: a manual entry point to grilling.
- **domain-modeling**: writes a glossary and decision records as terms and trade-offs settle.
- **grill-with-docs**: a manual entry point that runs both.

The rest of the collection stays out for three reasons. Skills named like pstack skills — test-driven development, teaching, prototyping — make routing ambiguous. Skills that depend on the collection's one-time setup write into the agent instructions and expect an issue tracker with triage labels. A git guardrail hook blocks the destructive git commands that pstack's worktree-cleanup playbook relies on.

## What did we learn?

- **Two routers do not compose.** A session-start mandate is a claim on every task. Running a second one alongside the first produces competing instructions, not a combined workflow, so the choice of workflow layer is per project.
- **A plugin's model sheet is a routing change.** Installing pstack changes which model runs feature work and review panels. Under evidence-based routing (ADR-0006) that change needs the same comparative evaluation as any other routing change, and a pilot on one project is that evaluation.
- **Skill collections combine at the skill level.** Copying single self-contained skills avoids duplicate and colliding names. A skill that calls siblings by name or depends on a setup skill does not travel alone.
- **A plugin update is a routing change only when its routing surface changes.** Diffing the parts that choose models — the sheet grammar, panel defaults, delegate agent definitions and the session hook — before updating shows whether the update needs a new evaluation or only a version bump.
- **Project-local enablement makes the pilot cheap.** Enabling the new layer and disabling the old one in a single project's local settings leaves every other project unchanged, and rollback is one settings change.

<!-- Pilot outcome pending: the pilot has not run yet. Record what the comparison with Superpowers showed once it has. -->
