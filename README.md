# Harness Benchmark

### Measuring the layer around the model

Two coding agents can use the same model and return different results. The harness decides how context is assembled, which tools the model can call, how failures are handled, and when a session ends.

Harness Benchmark is an independent research project to measure those differences under controlled conditions. The first comparison will cover Claude Code, Codex, Pi and OpenCode wherever their documented interfaces support a comparable configuration.

**Status:** research design. The runner, adapters and benchmark corpus have not been implemented. No measurements or rankings have been published.

## The question

For a fixed model, task and execution budget, how much does the choice of harness change the probability of completing the task correctly, the time required and the resources consumed?

The intended comparison has two tracks:

- Controlled: the same model revision, task, initial state, resource limits and equivalent permitted tool capabilities. Record any setting a harness does not expose. Exclude unmatched configurations from this track.
- Native: each harness uses its documented ordinary configuration. This measures the complete workflow, including differences in defaults, memory and tools. Report these results separately.

A model family name is insufficient evidence of an identical backend. If exact model identity or effective settings cannot be established, the run belongs in the native track or an explicitly unmatched group.

## Benchmark design

Each task starts in a fresh disposable workspace with a fixed repository snapshot or a synthetic fixture, a written goal and an independent acceptance test. The initial corpus will include focused bug fixes, test additions, repository navigation, multi-step edits and recovery from controlled tool failures.

Record the harness and model identifiers, effective settings, task revision, available tools, environment, time and resource budgets, run index and observable outcome. Reset the workspace between trials. Randomize harness order within each matched block, alternate execution order, and repeat tasks to measure variation. Keep development tasks separate from the frozen evaluation set.

No live customer data, account writes, real credentials or access to personal repositories. Use only documented harness interfaces and isolated fixtures. Permission requests and tool errors are recorded; the runner must retain rather than bypass them.

## Metrics

For harness $h$, task $i$ and repetition $r$, define

$$
Y_{hir}=\begin{cases}
1 & \text{if all acceptance checks pass},\\
0 & \text{if the attempted run fails}.
\end{cases}
$$

Timeouts, crashes, exhausted budgets and failed checks remain failed attempts. Cases where the experiment could not start use a separate availability status. Publish their count alongside the attempted-run denominator. Also report completion over all scheduled, compatible runs, counting unavailable starts as unsuccessful, to reveal availability differences.

The mean task success rate gives each eligible task equal weight, regardless of how many repetitions it contains:

$$
\hat p_h=\frac{1}{|I|}\sum_{i\in I}\frac{1}{R_i}\sum_{r=1}^{R_i}Y_{hir}.
$$

Here $I$ is the shared task set and $R_i$ is the number of matched attempted repetitions for task $i$. Pairwise comparisons use the same eligible blocks for both harnesses. For harnesses $a$ and $b$, the paired success difference is

$$
\hat\Delta_{ab}=\frac{1}{|I|}\sum_{i\in I}\frac{1}{R_i}
\sum_{r=1}^{R_i}(Y_{air}-Y_{bir}).
$$

Publish the sample sizes and a 95% interval obtained by resampling task blocks while preserving matched repetitions. If the number of independent tasks is too small for a useful interval, report the paired observations and state that limitation.

| Measure | Definition |
|---|---|
| Success | All task-specific acceptance tests pass within the budget |
| Time | Wall-clock duration from start to termination; median and p95 |
| Tokens | Reported input, output and cached-token counts when available |
| Cost | Attributable observed charge, or a separately labeled estimate using dated provider rates |
| Tool use | Observable calls, errors, retries and repeated actions |
| Failure | Failed checks, timeouts, crashes, limits, permission blocks and unavailable starts |

Show latency and consumption for all attempted runs, with successful-run summaries separately labeled. Timeouts retain their observed duration and timeout status; do not treat them as successfully completed tasks.

Subscription access may not expose a per-run charge. Unknown usage or prices remain unavailable, not zero. Estimated cost, measured charges and subscription expenditure must not be pooled as if identical. Token counts inherit each provider's accounting conventions.

There is no weighted overall score. A harness can trade additional execution time or tokens for a higher task success rate. Report that tradeoff.

## Planned implementation

The benchmark runner is planned in [Blood](https://github.com/anomalyco/blood). Its approach to declaring dependencies such as clocks and filesystems will let the runner use controlled test services. Per-harness adapters will translate documented execution interfaces into a shared run record; acceptance checks and statistics will remain independent of those adapters.

Blood is pre-alpha, with breaking changes expected before 1.0. Pin a tested toolchain once the runner is implemented, record its version in each experiment and validate upgrades before changing the benchmark baseline. See the upstream [release notes](https://github.com/anomalyco/blood/releases) and [language documentation](https://github.com/anomalyco/blood/blob/dev/docs/README.md).

```text
Versioned task corpus + experiment manifest
                    |
             Experiment runner
                    |
    Claude Code / Codex / Pi / OpenCode adapters
                    |
          Isolated execution workspace
                    |
         Acceptance tests + run evidence
                    |
          Paired analysis + raw results
```

The first implementation will use a sequential runner. Parallel execution can be added after the sequential reference produces consistent results, with resource contention controlled in the experiment design.

## Development milestones

1. Freeze the task schema, acceptance checks, run record and experiment protocol.
2. Implement an offline fixture runner with deterministic test adapters.
3. Add real harness adapters individually and verify cleanup, timeouts and failure accounting.
4. Establish a repeated-run pilot, then freeze the evaluation corpus and comparison rules.
5. Publish versioned results, paired differences, uncertainty intervals, raw result records and a reproducibility manifest.

Results will identify exact tested versions and configurations, task coverage, excluded cases and failed attempts. A result describes the chosen corpus and experimental conditions, not a universal ranking of coding agents.
