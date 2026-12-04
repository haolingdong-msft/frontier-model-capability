# How to tackle complex, long-running tasks with GitHub Copilot

*A practical three-step workflow: propose 2 to 3 design options first, run isolated experiments before committing to one, and then update your production design doc and code.*

Have you ever given GitHub Copilot a big, multi-hour task, only to come back later and find it stuck in a loop, burning through tokens, or claiming "done!" while quietly breaking existing behavior?

For small, self-contained edits, a single prompt works great. For hard tasks (such as making a system 5× faster without hurting accuracy, or changing core logic with tricky edge cases), asking one agent to figure out the design, edit dozens of files, and test everything in a single open-ended run rarely works. Copilot locks onto the first idea it thinks of, and one bad early guess snowballs into hours of wasted work.

### The 3-step workflow

Instead of betting hours of compute on the first idea an agent comes up with, let **Copilot Fusion** handle model selection for you and focus on three engineering practices:

| Phase | Step | Core practice |
| --- | --- | --- |
| **Step 1 · Design** | **1. Propose 2–3 designs** | Use `Copilot Fusion (Max)` with human review to find root causes and map out 2 to 3 options. |
| **Step 2 · Experiment** | **2. Experiment in parallel** | Run candidates in isolated Git worktrees on `Copilot Fusion (High)`, watched by a central session. |
| **Step 3 · Production** | **3. Update design.md & ship** | Pick the winning design from the data, update your production `design.md`, and land clean code. |

---

## Step 1: Design first, and propose 2–3 options

When Copilot jumps straight into coding, it commits immediately to its first guess, even if that approach misses the real bottleneck, adds unnecessary complexity, or breaks subtle edge cases. Even the best model routing cannot rescue a vague one-shot prompt without clear boundaries, so start with an interactive design session and keep **yourself in the loop**.

You don't need to guess which standalone model family to pick here: select **Copilot Fusion (Max)** so Copilot handles routing automatically while giving you peak reasoning depth. On official [GitHub Copilot Benchmarks · Terminal-Bench 4.0](https://benchmarks.github.com/), **Copilot Fusion (Max)** ranks **#1 overall at 68.5% ($7.27/task)**:

- **Beats Claude Opus 5.5 (Max) and costs 1.8× less:** 68.5% vs. 60.6% accuracy, at $7.27 vs. $13.40/task.
- **Beats Claude Fable 5.2 (Max) and costs 4.5× less:** 68.5% vs. 55.5% accuracy, at $7.27 vs. $32.67/task.
- **Beats Claude Sonnet 5.5 (Max) and Opus 5.5 (xHigh) at a lower price:** 68.5% vs. 62.1% accuracy, at $7.27 vs. $8.94 and $7.64/task.

![Terminal-Bench 4.0: task accuracy vs. average cost](https://haolingdong-msft.github.io/frontier-model-capability/terminal-bench-4-cost.svg)

*Benchmark source: [GitHub Copilot Benchmarks · Terminal-Bench 4.0 (benchmarks.github.com)](https://benchmarks.github.com/). **How this guides our workflow:** You don't have to shop between individual models. Use **Copilot Fusion (Max)** (circled **M**, 68.5% at $7.27/task) for **Step 1 design**, where it beats standalone `Max` models at **1.8× to 4.5× lower cost** (while avoiding the sharp drop of `Fusion Standard` at 16.7%). Once your plan files are written, switch to **Copilot Fusion (High)** (circled **H**, 54.5% at $1.77/task, **4× cheaper** than `Fusion Max` and **2.2× cheaper** than **Opus 5.5 High** at the same accuracy) for **Steps 2 and 3**.*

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

> **Takeaway:** Don't let an agent bet a 10-hour run on its first guess. Use `Copilot Fusion (Max)` with human review to map out 2 to 3 candidate designs and save clear plan files before writing code.

---

## Step 2: Experiment on different designs before committing to one

Even a great-sounding design is still an educated guess until it meets real inputs. An idea that looks promising on paper might save only 10% latency while adding tangled code, whereas a much simpler change cuts runtime by 80%. Instead of betting everything on one big rewrite, test your candidate plans first:

1. **Isolate each option in its own Git worktree:** Finish Step 1 in your design chat, then launch each candidate plan (`plan-a.md`, `plan-b.md`) in a **fresh sub-session** with its own Git worktree. Separate worktrees keep experiments from colliding and preserve [Copilot's prompt caching](https://github.blog/ai-and-ml/github-copilot/getting-more-from-each-token-how-copilot-improves-context-handling-and-model-routing/).
2. **Measure every option against the same baseline:** Run every experiment against the exact same benchmark inputs and quality checks, and record speed, token cost, and accuracy side by side. Any shortcut that boosts speed by hurting output quality fails the test.
3. **Switch Fusion tier from Max to High:** Because each plan file already defines the file scope and test commands, you don't need `Max`-tier reasoning here. Switching to **Copilot Fusion (High)** ($1.77 vs. $7.27/task) cuts per-task cost by **4×** while matching **Opus 5.5 High** accuracy at **2.2× lower cost**.
4. **Monitor sub-sessions to stop dead-end loops:** When running multiple experiments in parallel, use one **central session** to check their progress periodically. If a sub-session gets stuck repeating errors without making progress, stop it early instead of burning tokens all night.

```text
Implement the experiment described in plan-a.md inside this worktree.

Follow the file scope and quality guardrails in plan-a.md strictly:
1. Run the baseline and post-change benchmark on the same test cases.
2. Record runtime, token/compute cost, quality check results, and any blockers in experiment-results.md.
3. If the approach hits a blocker or fails quality checks, report why rather than weakening the checks. Do not modify docs/design.md or merge to main.
```

> **Takeaway:** Test candidate designs in isolated Git worktrees using `Copilot Fusion (High)`, supervise them with a central session to stop stalled runs early, and let measured numbers pick the winner.

---

## Step 3: Choose the winner, then update your production design doc and code

Once your experiments finish, choosing a direction is straightforward because you have real numbers side by side: speed, token cost, code complexity, and quality pass rates. (If none of the candidates hits the bar, use what you learned to refine Step 1 rather than forcing a flawed change into `main`.) Staying on **Copilot Fusion (High)**, bring the winning design into production in two deliberate steps:

- **Step 3.1 · Update `docs/design.md` first:** Record the winning architecture, the guardrails that must hold, and brief benchmark numbers showing why this option beat the alternatives. Keeping `docs/design.md` current gives both teammates and future Copilot sessions durable context so nobody re-introduces a rejected approach later.
- **Step 3.2 · Harden and re-verify the code:** Prototypes often take small shortcuts to test an idea quickly. Cleanly apply the winning design to production code, remove temporary experiment scaffolding, cover edge cases, and re-run the full test and regression benchmark suite end to end.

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

- **Step 1 (Design & propose 3 options):** Using a strong reasoning model with human review, we spent **2.5 hours** (35.7M tokens) profiling the real bottlenecks, setting strict report-quality guardrails, and writing three candidate plans: **Plan A** (add caching to the preparation phase), **Plan B** (minimize model input size from ~1.6 MB to ~300 KB and assemble final reports deterministically), and **Plan C** (run tasks in parallel using subagents).
- **Step 2 (Experiment before committing):** Before logging off, I launched three isolated sub-sessions in clean Git worktrees using **Copilot Fusion (High)**, supervised by a central session to stop any stalled loops early. Testing all three candidates on the same 12 benchmark PRs made the winner clear: **Plan B** delivered the best results, saving both tokens and compute effort while hitting the <5-minute goal with **12/12 reports passing quality checks**.
- **Step 3 (Update production `design.md` and code):** With clear benchmark proof in hand, we updated the production `docs/design.md` to document the compact-input architecture and coverage guardrails, landed the cleaned-up Plan B implementation in production, and verified all 12 benchmark cases end to end.

Overall, this workflow cut both **token usage** and **compute effort** by over 75%, while hitting the speed goal with zero quality regressions:

| Metric | Impact | Details |
| --- | --- | --- |
| **Total 2-day Copilot tokens** | **-77% Tokens** | 449.3M -> 105.0M tokens |
| **Overnight compute cost** | **-76% Compute** | 26,331 -> 6,279 AIU |
| **Skill runtime** | **22m 40s -> ~4m** | ~80% faster, 12/12 reports passing |

---

## Putting it into practice

1. **Propose 2–3 designs** -> 2. **Experiment in parallel** -> 3. **Update design.md & ship**

Next time you face a complex, multi-hour task, you don't need to agonize over which model family to pick: let **Copilot Fusion** handle the routing (`Max` for design, `High` for execution) and focus on how you structure the work. Propose 2 to 3 design options with you in the loop (Step 1), test those candidates in isolated worktrees with a central session watching for loops (Step 2), and lock the proven winner into `docs/design.md` and clean production code (Step 3).

> The secret to long-running tasks isn't finding one magic prompt. It's exploring options, testing them with real experiments before you commit, and turning the proven winner into documented production code.
