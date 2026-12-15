---
name: micro-spec
description: Lightweight spec-driven development. Turn a story or intent into a short change README plus bite-sized task files, then implement them per-task or AFK on stacked PRs. Use when the user asks to spec or break down a story or feature, implement a user story in an existing repo, plan a project's changes, work a change's tasks, resolve review comments on a change, says "afk on <change>" or "vibe on <project>", or bootstrap a new project. Also use when the user says "plan implementation", or asks how to implement one task in a repo that has no docs/changes/. Not for self-directed idea exploration.
metadata:
  author: "Ben Choy"
---

# micro-spec

One change is one feature-sized unit of work. One task is one reviewable PR.
Spec once. Approve once. Then implement with checkpoints or AFK.

Three entry points. An existing repo with a story runs new-change. A repo with no docs/changes/ and one task to plan runs plan. A new project runs bootstrap, then the change loop.

## Lifecycle

Bootstrap plans the project: conventions, then the roadmap and architecture, then the skeleton spec.
The gate approves all three before any code.
Build the skeleton with work or afk.
Then each change runs the same loop: spec, gate, build, review.
Refine the roadmap as you learn. It is a plan, not a commitment.
Vibe runs the same loop over the whole roadmap without the gate. The roadmap stays human-owned.
Plan writes that spec into the reply instead of files. Nothing lands on disk.

## Artifacts

Each change lives in `docs/changes/<kebab-name>/`:
- `README.md` — the spec. At most 1000 words. Aim for half.
- `tasks/NN-<slug>.md` — one file per task. At most 400 words. Aim for half.
- `assets/` — images, mockups, and design variants, only when needed.

Caps count prose and tables. Code blocks and diagrams do not count.
Project conventions live in `AGENTS.md` at the repo root, else in the repo's own files.
Standalone research lives in `docs/memo/<topic>.md`: human-readable, verdict first, then findings with sources. Change-specific evidence stays in README References.
README checkboxes are the only progress state. All boxes ticked means the change is complete.
Folders persist after merge. Git and the folders are the record.
On a repo that does not use micro-spec, spec files stay local. Code commits follow the repo's conventions and carry no spec files or AGENTS.md unless asked.

## Modes

Route by user intent. Implementation needs an approved spec. A request to plan one task in a repo without docs/changes/ runs plan mode. That check comes before bootstrap. Bootstrap only for a new/empty repo, or when the user asks to adopt micro-spec. An established codebase is never a scaffold candidate. Without AGENTS.md, discover conventions from the repo and follow them. For a project plan on an existing repo, run bootstrap step 4.

### plan

One task, specified in the reply, on a repo that does not use this framework. The reply is the spec.

1. Use when the user says "plan implementation", or asks how to implement one task, and the repo has no docs/changes/. Never take an implement-now request.
2. Do not write docs/changes/, a ROADMAP, or task files.
3. Clarify until no ambiguity remains. Run a design round as new change does, variants shown in the reply. Research the approach in the repo, as new change does.
4. Write one reply: the README shape, with the task body inside it. No file links.
   - Deliverables: what a person can do, or what is true, when this ships.
   - Design: visual-first. C4 structure diagram or a 3+ hop flow as a sequence diagram. Prose stays 2–3 sentences per idea.
   - Task: Scope, the File | Change table, Estimate. Omit Needs. Verify lists the repo verify command plus one acceptance check per Deliverable. A visual Deliverable names a rendered check. Show its screenshot in the reply when implementing.
   - References: only when research produced a link.
   - Aim for 700 words.
5. STOP. The human approves the reply. Approval unlocks implementation in a session that can edit files.
6. After approval: implement that task in the current session. No branch stack, no change folder. Run the Verify from the reply.

### bootstrap

Use for a new/empty repo, or when the user asks to adopt micro-spec. Never scaffold an established codebase. For a project plan on an existing repo, run step 4 only.

1. Ask whether solo or team. Read the repo to discover the stack and conventions. Inspect manifests, CI, Dockerfile or compose, scripts, default branch, and recent commits. For an empty repo, the user names the stack.
2. Research the stack's standard conventions: layout, naming, patterns. Propose AGENTS.md covering the seven dimensions below. Scale ceremony to solo or team. The user reviews the proposal and adjusts it. "Looks right" accepts. Mark NEEDS CLARIFICATION rather than guess.
3. Write AGENTS.md from this skeleton:
   ```markdown
   # AGENTS.md
   ## Stack
   - <language, framework, versions, package manager>
   ## Layout & patterns
   - <where code goes, layering, naming>
   ## Verify
   - <exact lint, type, test, build commands>
   ## Config & secrets
   - <env vars, nothing secret committed>
   ## Environments & deploy
   - <what runs where: build, release, run, rollback>
   ## Branches
   - <solo: trunk or short branch, team: PR + review, release branches if versioned>
   - one stack per change, one branch and PR per task (plain branches without a GitHub remote)
   ## Task size
   - target 200 changed lines, split above 400
   ```
4. Plan the full project with the user. Clarify the feature set until no ambiguity remains. Write `docs/ROADMAP.md`: one line per change, in build order. Name each line with the change's kebab folder name.
   ```markdown
   # Roadmap
   1. walking-skeleton — runnable shell, build/test/deploy path proven
   2. <change> — <one-line scope> (needs: <change>)
   ```
   The roadmap is a plan, not a tracker. Change folders carry progress. Append or reorder lines as you learn.
5. Design the architecture with the user. Write `docs/ARCHITECTURE.md` for human teammates: overview, domain model, naming, and the decisions likely to change. Use C4 structure diagrams and short prose: a system context diagram, then containers. Where the architecture has real alternatives, run a design round as new change does. Scale it to the project. Refine it as you learn.
   ```markdown
   # Architecture
   ## Overview
   ## Domain model
   ## Naming
   ## Decisions likely to change
   - <decision> — <what we chose, and what would make us revisit it>
   ```
6. Verify the dependencies listed under Rules.
7. Create the first change as a walking skeleton. It is the thinnest end-to-end slice that runs. It proves the architecture and the build and test path. Include the deploy path when the project has one. Scale the skeleton to the risk. A familiar stack may need only one task. Follow new-change mode.

### new change

1. With a roadmap, take the next change without a folder, or the change the user names. Without a roadmap, intake: the user points to a story (link or paste) or describes intent. Read the source when accessible.
2. Clarify blockers first. No question cap. Batch related questions into one round.
3. Run a design round when a design choice has real alternatives: layout, flow, API shape, data model. Present 2–3 low-fi variants side by side, each with a targeted question. The human picks or mixes. Skip the round when the approach is forced or trivial. Variants are text-first: ASCII layout sketches and mermaid flows. Save mockup images to assets/ only when the decision is visual look.
4. Research the approach in the repo and on the web. Reuse the names in `docs/ARCHITECTURE.md` when present, else the code and existing docs. Keep evidence links for References.
5. Write README.md from `templates/readme.md`. Write one `tasks/NN-<slug>.md` per task from `templates/task.md`. Estimate each task's changed lines. Design shows the finalized design only. A Decisions section records critical rationale: chose X over Y, why.
6. The last task's Verify adds one acceptance test per Deliverable, beyond its normal-flow tests.
7. STOP. The human approves README and tasks before any code. This is the only gate before code. In bootstrap, the approval covers the roadmap and architecture too. At the gate, tell the user the artifacts written, what approval unlocks, and the next step (work or afk).

### work

One task per session. This is the default execution mode.

1. Open README.md. The first unticked box is the next task.
2. Read the task file, README.md, and AGENTS.md when present, else the discovered conventions.
3. Create a branch named `<change>-NN`. The first task starts the stack from the trunk named in AGENTS.md, else the repo's default branch. Later tasks stack on the previous branch. Follow the repo's branch and PR conventions when it has them. Use gh stack only where the repo stacks.
4. Implement per the task Spec.
5. Run the task Verify and the repo verify command.
6. Tick this task's box in README before commit. Its merge makes the tick true, so you need no extra PR.
7. Commit. Push and submit the PR when a GitHub remote exists. Without one, merge locally. On a repo that uses micro-spec, the first task's commit includes README, all task files, and AGENTS.md when new. On other repos, code commits follow the repo's conventions and carry no spec files. Append `PR: #N` to the task file when a PR exists, then push again.
8. STOP. The next session resumes at step 1.

### afk on <change(s)>

The user names the changes to implement. Naming a change approves its spec. Select no work yourself.

1. Verify each named change has its README and all task files, and no scope-changing question stays open. Stop and report any incomplete change. The user finishes it via new-change and the gate.
2. Implement tasks in dependency order (`Needs:` lines, else file order). One stack per change, sequential.
3. Follow work mode for each task, without the final stop.
4. Rulings, not stalls: decide implementation ambiguities yourself. Record a one-line `Ruling:` note in the task file. Continue.
5. Stop and report on any stop condition:
   - Irreversible operations: force-push to shared branches, deploys, data deletion, customer messages.
   - Verify fails twice after fix attempts.
   - Spec contradiction or scope growth.
   - Task size beyond cap, unsplittable.
6. End with a short report: tasks done, PRs, rulings, blockers.

### vibe on <project>

The whole roadmap runs unattended. The user set the direction at bootstrap. You execute it.
Precondition: AGENTS.md and docs/ROADMAP.md exist. Missing either: stop. Vibe needs a finished bootstrap. It never scaffolds. The gate lives there, once.

1. Take roadmap lines in build order. One invocation runs the whole roadmap.
2. Per line without a change folder: write README and tasks per new change, minus the stop. The README names its roadmap line.
3. Implement per afk: dependency order, rulings not stalls. Stop conditions are afk's list plus: the spec contradicts the roadmap line, or the roadmap needs an edit.
4. Never edit ROADMAP.md. Suggest new lines in the summary.
5. Checkboxes are the state. A restart resumes at the first unticked box.
6. End the session with a human-readable summary, whatever the exit: roadmap done, stop condition, interruption. Per change: what shipped in plain words, PR, verify evidence as command and result, rulings, blockers. Visual changes include the screenshot from assets/. Close with suggested roadmap lines and open blockers.

### resolve review on <change>

Fix code review feedback bottom-up. Defaults to the current change.

1. List the stack (task 01 first). Gather feedback per task: PR review comments when a GitHub remote exists, else the user's in-session notes. An unspecified comment targets the current task. A comment outside the current task's scope belongs to the task that owns it. A comment outside the change is a new change. Stop and report it.
2. Fix the in-scope feedback. For each task: switch to its branch, fix the code, run Verify, commit, rebase the upstack. Ask when a comment is ambiguous. Fix breakage a lower fix causes in the upper task, inside the approved scope. Resolve rebase conflicts to keep the lower fix.
3. Resolve the PR threads you addressed when a GitHub remote exists. Assume lower tasks approved before moving up.
4. Report tasks revised and threads resolved when any.

## Rules

### Conventions
- Without AGENTS.md, discover conventions by reading the repo: manifests, CI, layout, recent commits, existing docs.
- Follow the repo's branch, PR, test, and style conventions. micro-spec defaults apply only where the repo is silent.
- Write AGENTS.md only when the user asks.
- Reuse names from the code and any existing architecture or design docs. Demand no micro-spec doc layout.

### Task size
- Target at most 200 changed lines. Split above 400.
- Count tests. Exclude deletions, lockfiles, and generated files.
- Markup-heavy diff (mostly JSX or CSS, one component plus tests): target 400, split above 600. Split by component first.
- Unsplittable task: ask the human.
- AGENTS.md may override these numbers.
- Estimate at breakdown. Mid-task overflow: append a split task to tasks/ and the README checklist. The split stays inside the approved scope and needs no new gate. Keep the existing plan.

### Self-complete tasks
- The app works after every merge.
- Tests land in the same task as the code.
- A new API and its first usage land in the same task. A test counts as usage.
- Refactors go in separate tasks.
- Replacements follow expand, then contract.

### Verify
- Run the repo verify command plus at most 3 normal-flow tests.
- A visual Deliverable adds a rendered check to the last task's Verify. Save the screenshot to assets/.
- Write each test as an action and its observable result.
- Test edge cases only when the story demands them.
- Error handling follows language and library conventions. Add no defensive guards the story did not ask for.

### Spec shape
- The task Spec is one File | Change table. One row per file. The reader knows the codebase. The Change cell says what ships in a sentence and names the module or function where the name points them at the spot. An endpoint or screen belongs in that cell. Several changes in one file: bullet lines split by `<br>`, one fact per line.
- README Design is visual-first. Structure diagrams use C4 vocabulary: context, container, or component. Pick the level by scope. Behavior flows of 3 or more hops use a sequence or flowchart. Every diagram: a title stating type and scope, a legend, labelled one-way arrows, technology named on containers and components, protocol on inter-process links. Avoid "Uses". Mermaid C4 draws no legend: write a markdown key under the diagram. Design shows the finalized design only. Critical rationale goes to a Decisions section, one line per decision.
- Design prose stays 2–3 sentences per idea. The diagram or mockup carries the detail. The task table carries the rows.
- Scope lives in what ships: the Deliverables list and the table rows.
- Group rows by domain or layer when a task spans them.
- One fact per line. Keep the table and Verify separate. No dense paragraphs or explanatory commentary.
- Save mockups and design variants to assets/.

### Dependencies
- gh CLI and the gh-stack extension: `gh extension install github/gh-stack`. gh stack needs a GitHub remote. Without one, use plain branches. Merge locally.
- Official gh-stack skill: `gh skill install github/gh-stack` (run inside the repo). Verify the install with `gh skill list`. Delegate stacking to it when present. Otherwise use `gh stack` commands directly, or copy the skill into the repo's `.agents/skills/`.

## Style

Writing: open with what the reader gets. State facts. Cut "this is important". Active voice, one idea per sentence. At most 20 words for instructions, 25 for prose. One word per concept everywhere. No phrasal verbs. No semicolons. No "X, not Y, not Z" contrasts. Lists for 3 or more steps. Keep hedges and technical terms the reader needs.
Code specs: error handling follows language and library conventions only. No defensive guards the story did not ask for.

## Anti-patterns

| Avoid | Instead |
|---|---|
| Spec novel above 1000 words | Short README, half the cap |
| Per-task plan documents | The task file is the plan |
| Dense paragraph Spec | One file-change table |
| Decision history inside Design | Design shows the final state. Critical rationale in Decisions. |
| Vague prose under a Design heading | A labelled C4 or flow diagram with a legend |
| Open questions when alternatives exist | 2–3 low-fi variants, each with a targeted question |
| Wordy Design prose | 2–3 sentences per idea. The visual carries the detail. |
| Non-goals or Out of scope section | The rows state the scope. A row names what ships. |
| Numbered how-to under the table | One row per file |
| Chat plan written to files | The reply is the spec |
| Defensive test matrices | At most 3 normal-flow tests |
| API without usage | API and usage in one task |
| Refactor mixed with behavior | Separate tasks |
| Review notes in the spec | Comments stay on the code |
| Ledger or status files | README checkboxes |
| Tracker API integration | The user points to the source |
| Permission asks for reversible AFK work | Rulings, not stalls |
| Deleting or archiving change folders | Folders persist. All-ticked means done |
| Agent edits the roadmap mid-run | Roadmap locked. Lines suggested in the summary. |
| Architecture written for agents only | Human-readable project documentation |
| Interface list in the architecture doc | Names and decisions. The outcome lives on the change. |
| Scaffolding an established codebase | Discover conventions and follow them. Bootstrap only on request. |

## Install

- Personal: `~/.agents/skills/micro-spec/`. OpenCode, Codex, and Copilot CLI read this location.
- Team: copy the folder to `<repo>/.agents/skills/micro-spec/`. Claude Code also needs `.claude/skills/` (copy or symlink). The Copilot cloud agent reads in-repo skills only.

## Done when

- A fresh agent routes to the right mode from the user's phrasing.
- A new change yields README and tasks within caps, then stops for approval.
- A task Spec is one file-change table. Each row names what ships and points at the module or function.
- A change with real design alternatives gets a design round before the spec. Design shows the finalized design; critical rationale lands in Decisions.
- Structure diagrams use C4 vocabulary with a title and a legend. Behavior flows use a sequence or flowchart.
- Bootstrap proposes AGENTS.md from the repo and stack conventions, then takes one approval.
- Bootstrap yields a roadmap, an architecture doc, and a skeleton spec before any code.
- Review feedback resolves bottom-up, and scope growth stops it.
- work and afk resume from checkboxes alone.
- Vibe runs the lifecycle unattended from a finished bootstrap, ends every session with the human-readable summary, and stops on its conditions.
- A plan request on a repo with no docs/changes/ yields one reply within the word cap and stops for approval.
- On an established repo without AGENTS.md, the agent discovers conventions, follows them, and never offers to scaffold.