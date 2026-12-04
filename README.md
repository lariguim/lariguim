<div align="center">

# Larissa Teodoro

**Data and AI engineer.** I build agent systems that can prove they work.

[![X](https://img.shields.io/badge/X-@larigteodoro-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/larigteodoro)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-larissateodoro1-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/larissateodoro1/)
[![Email](https://img.shields.io/badge/email-larissa.gteodoro@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:larissa.gteodoro@gmail.com)
[![Agent Eval Kit](https://img.shields.io/badge/open%20source-agent--eval--kit-1f6feb?style=flat-square&logo=github&logoColor=white)](https://github.com/lariguim/agent-eval-kit)

</div>

---

Most AI agents ship on a demo. A prompt that handles three questions in a notebook, a stakeholder who claps, a
launch. Then the fourth question arrives in production and nobody knows how many of the last hundred tasks the
agent actually got right.

I work on the part that comes before the demo: the data foundation, the evaluation, and the cost model that make an
agent defensible. My path runs from BI to data engineering to GTM engineering to LLMOps, which is why I start with
the semantic layer instead of the prompt.

## Results, with the number attached

Every figure below came from a run I executed and recorded. Where the sample is small, I say so.

| What I measured | Result | Caveat |
|---|---|---|
| Agent accuracy with and without a written policy | **0% → 20%** accuracy, **45% → 15%** silent errors | 20 cases, one model, one day |
| Rubric with an output contract vs. free-form instruction for grading | More precise, more stable at p95, **6% cheaper** | Two configurations, single run each |
| Cost per agent delivery, after context and cache engineering | **97% cache hit**, **US$ 0.051** per delivery | 7-day window, 808 calls |
| Recurring job that was burning money | **US$ 9.71/month**, down from a projected **US$ 90–135** | Projection derives from a ledger without cache data |
| My own hypothesis about harness cost | **−6.7%**, hypothesis refuted and published anyway | Negative result kept in the research log |
| Test coverage of the operating repo | **124 automated tests** | Includes contracts, cost guards and data invariants |

The second row is the one I care about. Verifying an agent with a second model, under a written rubric with a
schema-bound output, beat free-form judging on precision, on p95 stability and on price. Same job, better result,
less money. That is the shape of every improvement worth keeping.

## What I build

**Data platforms that agents can trust.** Medallion architecture, governed semantic layer, and metrics modeled once
and reused everywhere. Pipelines built with dbt and Spark across e-commerce, telecom and mobility, including the
SaaS health metrics that connect a number to a decision: MRR, ARR, NRR, GRR, ARPA, LTV, CAC.

**Agents in production, with the plumbing that makes them stay.** Multi-agent orchestration with explicit roles,
handoff protocol and escalation rules. Context exposed through MCP so the agent reads a governed definition instead
of guessing. Event, state and memory separated so a restart does not erase the work.

**Evaluation as engineering, not as a vibe check.** Labeled case sets, holdout split before tuning, silent-error
rate, cost per successful task, and a CI gate that fails the build when accuracy drops. I wrote the harness, the 60
labeled cases across six error classes, and the report generator, and published it under MIT.

**Cost control as a design constraint.** Token accounting per task, cache-preserving prompt structure, script-first
pipelines that only send the delta to a model. An agent that cannot be afforded is an agent that will be turned off.

## Open source

**[agent-eval-kit](https://github.com/lariguim/agent-eval-kit)** — measure what an LLM agent actually does: accuracy,
silent errors and cost per successful task, with a holdout you did not tune on. Python standard library only, 60
labeled cases, four adapters, CI workflow, two-hour runbook. MIT.

Also public: [cubitaGPT](https://github.com/lariguim/cubitaGPT), a document question-answering app.

## How I work

1. **Define the number before writing the prompt.** If I cannot say what success looks like in a metric, I am not
   ready to build.
2. **Split the holdout first.** Tuning on the only cases you can see is how teams convince themselves an agent
   improved when it did not.
3. **Write the failure down.** Refuted hypotheses go into the research log with the same care as wins. The −6.7%
   result above exists because I kept the measurement.
4. **Leave it cheaper than you found it.** Cost per task is part of the spec, not an afterthought.

## Currently

Building agent systems with evaluation and cost discipline baked in. Running applied experiments on agent
architecture, and writing about what the measurements actually show, in English on
[X](https://x.com/larigteodoro) and in Portuguese for Brazilian teams.

Open to conversations about AI engineering, agent architecture and data platforms:
[larissa.gteodoro@gmail.com](mailto:larissa.gteodoro@gmail.com).

<div align="center">
<sub>Campinas, Brazil · UTC−3 · Portuguese native, Spanish fluent, English intermediate</sub>
</div>
