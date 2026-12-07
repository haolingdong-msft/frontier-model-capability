# How to tackle complex, long-running tasks with GitHub Copilot

*A practical three-step workflow: propose 2 to 3 design options first, run isolated experiments before committing to one, and then update your production design doc and code.*

Have you ever given GitHub Copilot a big, multi-hour task, only to come back later and find it stuck in a loop, burning through tokens, or claiming "done!" while quietly breaking existing behavior?

For small, self-contained edits, a single prompt works great. For hard tasks (such as making a system 5× faster without hurting accuracy, or changing core logic with tricky edge cases), asking one agent to figure out the design, edit dozens of files, and test everything in a single open-ended run rarely works. Copilot locks onto the first idea it thinks of, and one bad early guess snowballs into hours of wasted work.

### The 3-step workflow

Instead of betting hours of compute on the first idea an agent comes up with, let **Copilot Fusion** handle model selection for you and focus on three engineering practices:

| Phase | Step | Core practice |
| --- | --- | --- |
| **Step 1 · Design** | **1. Propose 2–3 designs** | Work closely with Copilot Fusion High to shape and review 2 to 3 options before writing code. |
| **Step 2 · Experiment** | **2. Experiment in parallel** | Run candidates in isolated Git worktrees on Copilot Fusion Standard, watched by a central session. |
| **Step 3 · Production** | **3. Update design.md & ship** | Pick the winning design from the data, update your production `design.md`, and land clean code. |

---

## Step 1: Design first, and propose 2–3 options

When Copilot jumps straight into coding, it commits immediately to its first guess, even if that approach misses the real bottleneck, adds unnecessary complexity, or breaks subtle edge cases. **Design requires human judgment.** Even the strongest model does not know your system's real constraints or acceptable trade-offs unless you stay in the loop, so spend dedicated time working with Copilot to diagnose the bottleneck, set clear quality bars, and shape the candidate designs before any code is written.

**Start with Copilot Fusion High for this interactive design work.** Let Copilot handle model selection while you focus on steering the architecture, challenging assumptions, and reviewing the proposed options. The official [GitHub Copilot Benchmarks · Terminal-Bench 4.0](https://benchmarks.github.com/) show why High is a practical starting point, with Max available when you need peak accuracy:

- **Fusion High matches Claude Opus 5.5 (High) at less than half the cost:** Both resolved 54.5% of tasks, at $1.77 vs. $3.97 per task.
- **Fusion High resolves more tasks than Claude Sonnet 5.5 (High):** 54.5% vs. 37.6%, a 16.9 percentage-point lead.
- **Fusion Max outperforms every other model's Max setting:** It resolved 68.5% of tasks at $7.27 per task, while costing less than Claude Sonnet 5.5 Max ($8.94), Claude Opus 5.5 Max ($13.40), and Claude Fable 5.2 Max ($32.67).

![GitHub Copilot Benchmarks · Terminal-Bench 4.0: Resolution rate vs. cost](https://haolingdong-msft.github.io/frontier-model-capability/terminal-bench-4-official.png)

**How I use this:** Terminal-Bench measures task resolution, not design quality. I start with High for most design work and consider Max when an especially complex problem calls for deeper reasoning and the budget allows.

### 1.1 Ask for 2–3 distinct options and their trade-offs

Before touching any code, ask Copilot to diagnose the root cause, list the existing behavior that must not break, and propose 2 to 3 genuinely different approaches. Reviewing three options side by side lets **you** spot dead ends in minutes instead of discovering them 12 hours later.

```text
Before changing any production code, analyze the root causes of this problem, list the existing behavior and quality bars we must preserve, and propose 2 to 3 different design options.

For each option, explain:
1. How it works and the expected improvement.
2. Trade-offs, implementation complexity, and what could break.
3. How we can test it fairly in a small experiment.

Save the comparison to docs/approaches.md. Do not edit production code yet.
```

### 1.2 Turn each promising option into a clear experiment plan

Once you review `docs/approaches.md` and pick the 2 or 3 options worth testing, ask Copilot to write a short, self-contained plan file (`plan-a.md`, `plan-b.md`, etc.) for each one. Think of each plan file as the handoff checklist for Step 2: it spells out **what to build**, **which files are off-limits**, **what must not break**, and **how to measure the result**.

```text
For each selected option in docs/approaches.md, write a standalone plan file (plan-a.md, plan-b.md, etc.) covering:
1. Design: what to change and its input/output boundaries.
2. Scope: which files may be edited, and which files are off-limits.
3. Guardrails: existing behavior, quality checks, and edge cases that must hold.
4. Benchmark: the exact test commands and metrics to record.
```

> **Takeaway:** Don't hand design off to a one-shot prompt. Spend time working with Copilot (`Copilot Fusion High` or `Max`) to shape 2 to 3 candidate designs and save clear plan files before writing code.

---

## Step 2: Experiment on different designs before committing to one

Even a great-sounding design is still an educated guess until it meets real inputs. An idea that looks promising on paper might save only 10% latency while adding tangled code, whereas a much simpler change cuts runtime by 80%. Instead of betting everything on one big rewrite, test your candidate plans first:

### 2.1 Isolate each option in its own Git worktree

Finish Step 1 in your design chat, then launch each candidate plan (`plan-a.md`, `plan-b.md`) in a **fresh sub-session** on **Copilot Fusion Standard** with its own Git worktree. Separate worktrees keep experiments from colliding and preserve [Copilot's prompt caching](https://github.blog/ai-and-ml/github-copilot/getting-more-from-each-token-how-copilot-improves-context-handling-and-model-routing/).

### 2.2 Measure every option against the same baseline

Run every experiment against the exact same benchmark inputs and quality checks, and record speed, token cost, and accuracy side by side. Any shortcut that boosts speed by hurting output quality fails the test.

### 2.3 Monitor sub-sessions to stop dead-end loops

When running multiple experiments in parallel, use one **central session** to check their progress periodically. If a sub-session gets stuck repeating errors without making progress, stop it early instead of burning tokens all night.

```text
Implement the experiment described in plan-a.md inside this worktree.

Follow the file scope and quality guardrails in plan-a.md strictly:
1. Run the baseline and post-change benchmark on the same test cases.
2. Record runtime, token/compute cost, quality check results, and any blockers in experiment-results.md.
3. If the approach hits a blocker or fails quality checks, report why rather than weakening the checks. Do not modify docs/design.md or merge to main.
```

> **Takeaway:** Test candidate designs in isolated Git worktrees, supervise them with a central session to stop stalled runs early, and let the results pick the winner.

---

## Step 3: Choose the winner, then update your production design doc and code

Once your experiments finish, compare speed, token cost, code complexity, and quality pass rates side by side. If none of the candidates hits the bar, use what you learned to refine Step 1 rather than forcing a flawed change into `main`. Bring the winning design into production in two steps:

### 3.1 Update `docs/design.md` first

Record the winning architecture, the guardrails that must hold, and brief benchmark numbers showing why this option beat the alternatives. Keeping `docs/design.md` current gives both teammates and future Copilot sessions durable context so nobody re-introduces a rejected approach later.

### 3.2 Harden and re-verify the code

Prototypes often take small shortcuts to test an idea quickly. Cleanly apply the winning design to production code, remove temporary experiment scaffolding, and cover edge cases. Re-run the full test and regression benchmark suite end to end to confirm both the target improvement and existing behavior hold up.

```text
Based on the experiment results, we are adopting Plan B for production:
1. Update docs/design.md first with the chosen architecture, quality guardrails, and benchmark evidence showing why Plan B won.
2. Cleanly implement Plan B in the production codebase and remove any temporary experiment scaffolding.
3. Run the full test and regression benchmark suite, and report final metrics and pass rates.
```

> **Takeaway:** Experiments find what works; Step 3 makes it production-ready. Update `docs/design.md` first so the architecture and evidence stay documented, then land clean, fully verified production code.

---

## A real example: Speeding up a 22-minute skill without losing quality

Here is how these three steps worked on a real task: **speeding up an API assessment skill from 22 minutes to under 5 minutes** across a 40,000-line codebase, while **keeping report quality intact across all 12 benchmark cases**.

### Before · One Open-Ended Prompt Overnight

At first, I gave **GPT-6 Astra** a single open-ended prompt and let it run overnight:

> `"Help me improve the performance to meet 5 mins target, at the same time avoid reports quality regression by running benchmark."`

**What happened:** It ran for **12 hours** and burned **160.5M tokens (1,583 calls)**, yet **0 out of 12 cases** hit the 5-minute target and **0 out of 12 reports** met our quality bar because the agent cut corners on evidence checks to save time. I spent 2.5 hours the next morning reviewing the mess only to `git revert` the entire branch.

### After · Following the 3-Step Workflow

- **Step 1 (Design & propose 3 options):** Using **Copilot Fusion High** with human review, we spent **2.5 hours** (35.7M tokens) profiling the real bottlenecks, setting strict report-quality guardrails, and writing three candidate plans: **Plan A** (add caching to the preparation phase), **Plan B** (minimize model input size from ~1.6 MB to ~300 KB and assemble final reports deterministically), and **Plan C** (run tasks in parallel using subagents).
- **Step 2 (Experiment before committing):** Before logging off, I launched three isolated sub-sessions in clean Git worktrees using **Copilot Fusion Standard**, supervised by a central session to stop any stalled loops early. Testing all three candidates on the same 12 benchmark PRs made the winner clear: **Plan B** delivered the best results, saving both tokens and compute effort while hitting the <5-minute goal with **12/12 reports passing quality checks**.
- **Step 3 (Update production `design.md` and code):** With clear benchmark proof in hand, we updated the production `docs/design.md` to document the compact-input architecture and coverage guardrails, landed the cleaned-up Plan B implementation in production, and verified all 12 benchmark cases end to end.

Overall, this workflow cut both **token usage** and **compute effort** by over 75%, while hitting the speed goal with zero quality regressions:

| Metric | Impact | Details |
| --- | --- | --- |
| **Total 2-day Copilot tokens** | **-77% Tokens** | 449.3M → 105.0M tokens |
| **Overnight compute cost** | **-76% Compute** | 26,331 → 6,279 AIU |
| **Skill runtime** | **22m 40s → ~4m** | ~80% faster, 12/12 reports passing |

---

## Putting it into practice

| Step 1 · Design | | Step 2 · Experiment | | Step 3 · Production |
| :---: | :---: | :---: | :---: | :---: |
| **1. Propose 2–3 designs** | **→** | **2. Experiment in parallel** | **→** | **3. Update `design.md` & ship** |

Next time you face a complex, multi-hour task, let **Copilot Fusion** handle model selection and focus on how you structure the work. Spend time co-designing 2 to 3 options with Copilot while staying in the loop (Step 1), test them in isolated worktrees with a central session watching for stalled runs (Step 2), and update `docs/design.md` and the production code with the design that worked (Step 3).

> The secret to long-running tasks isn't finding one magic prompt. It's exploring options, testing them with real experiments before you commit, and turning the proven winner into documented production code.

---

## Acknowledgements

Special thanks to **Srikanta Nagaraja**, **Shiwei Zhang**, **Maoquan Wang**, **Rao Fu**, **Arthur Ma**, and **Janine Zhang** for reviewing and helping improve this blog post.
