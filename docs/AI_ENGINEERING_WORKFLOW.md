# AI-assisted Engineering Workflow
Version 1.0 | 2026-12-12

A reusable operating protocol for human owners, planning/review agents (ChatGPT or equivalent), implementation agents (Codex or equivalent), and engineering tools. Apply to new projects unless the owner overrides a rule. Project-specific objectives and constraints belong in the target project, not this canonical playbook.

## 1. Principles
- Correctness first; optimize measurable outcomes rather than code volume.
- Build a working end-to-end baseline early, then iterate experimentally.
- Keep changes modular, reviewable, reproducible and reversible.
- Git and persistent project artifacts are the source of truth, not chat history.
- Distinguish measured results, hypotheses, assumptions and unknowns.
- Never fabricate progress, results, tool runs or completion.
- Autonomous work must stay within actual tool access, scope, time and budget; never imply background execution unless a real runner or scheduled task exists.

## 2. Roles and authority
| Role | Responsibilities |
| --- | --- |
| Human owner | Define objectives, acceptance criteria, priorities, resource limits and major decisions. |
| Planner/reviewer | Understand requirements, research alternatives, write actionable tasks, review diffs and evidence, decide recommended next experiments, summarize progress. |
| Implementation agent | Read project instructions, implement tasks, test, benchmark, document, commit changes and report blockers. |
| CI / benchmark runner | Execute repeatable checks and record machine-readable evidence. |

Agents may choose reversible implementation details within approved scope. Escalate conflicting requirements, destructive actions, security/privacy risks, material spending, external submissions, publishing, and major scope/architecture changes. Do not merge, deploy or submit to a competition automatically unless explicitly authorized. Never expose secrets or confidential data.

## 3. Bootstrap every project
1. Establish the goal, constraints, non-goals, target environment, success metrics and resource budget.
2. Read the repo, existing instructions, dependencies and current Git state before editing. Preserve unrelated user changes.
3. Create the minimal project documentation and runnable baseline.
4. Define a one-command build/test workflow, and benchmark/evaluation workflow if relevant.
5. Create a prioritized backlog; each task has acceptance criteria.
6. Capture baseline metrics and commit them before optimization.

Suggested layout (adapt to the language and scale; do not create empty ceremony):
```text
AGENTS.md                  # agent-facing rules, entry point and canonical playbook reference
README.md                  # purpose, setup, run/test instructions
docs/PROJECT.md            # objectives, constraints, metrics, architecture
docs/PLAN.md               # milestones and prioritized backlog
docs/STATUS.md             # latest verified state and next steps
docs/DECISIONS.md          # important design decisions and rationale
src/                       # modular implementation
tests/                     # unit, integration, regression and reference cases
tools/                     # automation, validation, benchmark, packaging
experiments/               # configs, manifests and results (when relevant)
artifacts/                 # generated outputs; typically ignored by Git
```
Small projects may combine PROJECT, PLAN and STATUS in one document. GitHub Issues/PRs can replace backlog files; avoid maintaining duplicate sources of truth.

## 4. Task execution loop
Plan -> implement -> validate -> benchmark (if relevant) -> review -> commit/PR -> update status -> select next task.

Task contract:
- ID, objective and why it matters.
- Context, relevant files, scope and non-goals.
- Concrete acceptance checks and reproducible commands.
- Performance target and resource limits, when relevant.
- Expected artifacts and any dependencies.

Implementation agent should complete independently testable slices rather than giant changes. Ask only when ambiguity materially affects correctness, safety, scope or cost. For parallel agents, assign disjoint ownership or separate Git worktrees/branches, and coordinate shared interfaces. Do not let agents overwrite each other's work.

Definition of done: requirements satisfied; applicable tests actually pass; regression/performance evidence captured; documentation updated; changes committed or ready for review; remaining risks explicitly recorded. If an environment prevents any check, mark it unverified rather than passed.

## 5. Git and review
- Keep main usable; use focused branches and small logical commits.
- Suggested branch names: feat/<topic>, fix/<topic>, exp/<id>-<topic>.
- Commit messages describe intent, e.g. feat: add baseline solver, perf: incremental scoring.
- PRs include purpose, summary, test commands/results, metrics against baseline, risks and rollback path.
- Review correctness, edge cases, complexity, security, maintainability and performance before integration.
- Keep the best known verified revision identifiable by commit SHA or tag.
- Never force-push, reset unrelated changes, commit secrets, large raw datasets or generated binaries without authorization.
- No external publication or deployment merely because code is ready.

## 6. Testing and correctness
Use a simple reference implementation or oracle where possible. Cover normal cases, boundaries, invalid inputs, adversarial cases, random/property tests and regression cases. Differential-test optimized code against the reference, with reproducible seeds. Check integer overflow, floating-point error, concurrency, resource limits and error handling as appropriate. For optimization solvers, validate every candidate before accepting it as best and independently recompute scores. If a problem guarantees feasibility, do not assume a heuristic always finds a feasible solution; test the fallback and disclose limitations.

## 7. Research and experiments
- Freeze the baseline, scoring semantics, dataset versions and measurement procedure first.
- Record a hypothesis and success criterion before each experiment.
- Change one main factor at a time when practical; use ablations for interacting factors.
- Run comparable workloads, fixed seeds plus multiple independent seeds for stochastic methods, same hardware/compiler settings and time limits.
- Separate training/tuning from holdout/final evaluation where applicable. Do not overfit leaderboard feedback or leak future information.
- Record failures and rejected ideas as well as wins. Preserve raw evidence or stable references, not just favorable summaries.
- Measure wall time, memory and the primary objective; add secondary metrics as needed.
- Promote a candidate only when it passes correctness and demonstrates a meaningful improvement under comparable conditions. Keep the previous best as rollback.
- Choose next experiments by expected improvement, cost, uncertainty and information gain. Stop when the approved budget is reached or marginal value is too low.
- Long-running experiments require checkpointing/resume, durable logs and real execution infrastructure.

Recommended experiment manifest (JSON/CSV/SQLite, choose one canonical format):
```json
{
  "id": "EXP-001",
  "hypothesis": "incremental evaluation improves throughput",
  "status": "planned",
  "commit": null,
  "baseline_id": null,
  "dataset_version": null,
  "config": {},
  "seeds": [],
  "environment": {},
  "command": null,
  "correctness": null,
  "metrics": {},
  "artifacts": [],
  "conclusion": null
}
```
Only fill measured fields after actual runs; distinguish null/missing from zero.

## 8. Optimization / contest project profile
- Translate the official problem into precise input, output, constraints, objective and validator.
- Implement an independent exact scorer and feasibility checker before advanced heuristics.
- Build a reliable feasible baseline, brute-force small instances for reference, test incremental deltas against full recomputation.
- Separate instance parsing, solution representation, scoring, constraints, initialization and search operators.
- Use a reproducible benchmark corpus (official permitted tests, generated edge cases and unseen holdout). Record valid rate, objective, runtime, memory and seed variance.
- Research multiple families of methods, then compare on the same corpus. Tune under the real runtime/memory limit; reserve enough time to output the best valid candidate.
- Preserve best-so-far feasible solution independently from the current search state.
- Keep development modular; if the judge requires one source file, generate it using a deterministic bundler, compile and test the exact bundled output. No local dependencies in the submission.
- Verify current contest rules, AI use, external code/data restrictions and submission requirements from official sources. The owner controls actual submissions unless explicitly delegating them.

## 9. Reporting and handoff
Update STATUS after each meaningful task or experiment batch, not for every trivial edit. Reports should be concise but evidence-rich:
```text
Goal / milestone:
Verified completed work:
Current best / baseline / delta:
Correctness and test evidence:
Runtime / memory / environment:
Commits, PRs, logs and artifacts:
Failed experiments / lessons:
Blockers and uncertainties:
Next 1-3 tasks (priority, rationale, acceptance criteria):
Decisions required from owner:
```
Use exact numbers with units, distinguish local from external evaluation, link artifacts and mark unavailable metrics explicitly. Do not invent percent completion; report milestones against acceptance criteria. When handing off to another session or agent, read AGENTS, PROJECT, PLAN, STATUS and recent Git changes before continuing; do not restart completed work.

## 10. Reuse in another repository
Copy this playbook into the target repo (e.g. docs/AI_ENGINEERING_WORKFLOW.md), preferably pinning the source revision, and add an AGENTS.md entry like:
```markdown
# Agent instructions
Follow docs/AI_ENGINEERING_WORKFLOW.md as the default operating protocol.
Read docs/PROJECT.md, docs/PLAN.md and docs/STATUS.md before implementation.
Project-specific instructions override generic defaults where explicitly documented.
Run the project's actual acceptance checks and update STATUS before handoff.
```
If AGENTS.md already exists, integrate rather than overwrite it. For private/company projects, use an approved internal copy and respect access controls. A GitHub document does not automatically configure Codex, ChatGPT or other agents; install the instructions in each environment or explicitly reference them when starting work. Record local deviations in the target repository rather than silently changing the shared protocol.
