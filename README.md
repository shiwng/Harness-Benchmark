<h1 align="center">Harness Benchmark</h1>

<p align="center"><strong>Measure the harness, not just the model.</strong></p>

How does changing the harness affect correctness, latency and resource consumption when the model and workload are held fixed?

**Status:** research design. Implementation and measurements are pending.

## 1. Planned architecture

```mermaid
graph TD
    C["Versioned task corpus"] --> M["Experiment manifest"]
    V["Harness / model / tool versions"] --> M
    B["Budgets + evaluation split"] --> M
    M --> R["Blood experiment runner"]
    R --> A["Normalized adapter"]
    A --> CC["Claude Code"]
    A --> CX["Codex"]
    A --> PI["Pi"]
    A --> OC["OpenCode"]
    CC --> W["Disposable workspace"]
    CX --> W
    PI --> W
    OC --> W
    R --> L["Clock / resource monitor"]
    W --> G["Independent grader"]
    L --> E["Run evidence"]
    G --> E
    E --> S["Paired statistical analysis"]
    S --> P["Versioned results"]
    E --> P
```

Planned language: [Blood](https://github.com/anomalyco/blood), with substitutable clock and filesystem services. Pre-alpha: pin and validate the toolchain against its [releases](https://github.com/anomalyco/blood/releases) and [docs](https://github.com/anomalyco/blood/blob/dev/docs/README.md).

## 2. Experimental design

```mermaid
graph TD
    D["Task corpus"] --> DEV["Development set"]
    D --> TEST["Frozen evaluation set"]
    TEST --> CASE["Task + snapshot + acceptance checks"]
    DEV --> PILOT["Pilot"]
    PILOT --> LOCK["Freeze protocol"]
    LOCK --> CASE
    CASE --> BLK["Matched task / repeat block"]
    BLK --> CTRL["Controlled configuration"]
    BLK --> NAT["Native configuration"]
    CTRL --> MATCH{"Verified comparable?"}
    MATCH -->|Yes| CRES["Controlled results"]
    MATCH -->|No| GAP["Unmatched record"]
    NAT --> NRES["Native results"]
```

Corpus: bug fixes, tests, navigation, multi-step edits and controlled recovery.

```math
\begin{aligned}
h &\in \mathcal H=\{\mathrm{ClaudeCode},\mathrm{Codex},\mathrm{Pi},\mathrm{OpenCode}\}\\
i &\in \mathcal I_{\mathrm{eval}}\\
r &\in \{1,\ldots,R_i\}\\
q &\in \{\mathrm{controlled},\mathrm{native}\}\\
b &=(i,r,q)
\end{aligned}
```

A controlled run has fixed task version, snapshot, model identity, exposed model settings, permitted capabilities, environment and budget:

```math
x_{hr}=(\mathrm{modelID},\mathrm{settings},\mathrm{tools},\mathrm{environment},\mathrm{budget}),
\qquad x_{ar}\equiv x_{br}\ \text{on documented controls}.
```

Unverified identity or controls exclude a pair from the controlled track. Native results measure the complete workflow.

Within repeat block $r$, randomly permute the harness order using a recorded scheduling seed $s_{ir}$:

```math
\pi_{ir}=\mathrm{Permute}(\mathcal H;s_{ir}),
\qquad
W_{hir}^{(0)}=\mathrm{Copy}(S_i).
```

$S_i$: frozen snapshot. Reset workspace and session each run; the scheduling seed controls order, not model randomness.

## 3. Adapter, execution and replay

```mermaid
graph TD
    M["Frozen manifest"] --> PRE["Preflight: version / compatibility"]
    PRE --> OK{"Can start?"}
    OK -->|No| NS["Unavailable start"]
    OK -->|Yes| ENV["Create bounded workspace"]
    ENV --> RUN["Start documented adapter"]
    RUN --> OBS["Record observable events"]
    OBS --> STOP{"Terminal condition?"}
    STOP -->|No| OBS
    STOP -->|Yes| TERM["Stop and collect evidence"]
    TERM --> CHECK["Independent acceptance checks"]
    CHECK --> RES["Classify outcome"]
    NS --> REC["Persist immutable run record"]
    RES --> REC
    REC --> CLEAN["Remove disposable workspace"]
    REC --> REPLAY["Inspect saved evidence"]
```

Planned normalized adapter contract:

```math
A_h(M_b,W_i^{(0)})
=
(\mathrm{status},\mathrm{events},\mathrm{artifactRefs},\mathrm{usage},t_0,t_1).
```

```math
\begin{aligned}
\mathrm{BlockID} &= \mathrm{Hash}(M_b,h,\mathrm{adapterVersion})\\
\mathrm{RecordDigest} &= \mathrm{Hash}(\mathrm{Canonical}(E_{hir}))
\end{aligned}
```

$E_{hir}$: saved run record (versions, unique trial ID, status, permitted tool events, usage, grading). Replay reads evidence; rerunning creates a new trial.

Synthetic or permitted disposable snapshots only. No private data, personal repositories, live account writes or fixture credentials. Record permission blocks; use documented interfaces.

## 4. Outcome and coverage

For a scheduled compatible run, define start and success indicators:

```math
A_{hir}=\mathbf 1\{\text{run started}\},\qquad
Y_{hir}=\mathbf 1\{\text{completed and every independent check passed within budget}\}.
```

```math
Y_{hir}=0
\quad\text{for unavailable starts, timeouts, crashes, exhausted budgets, failed checks or inconclusive grading.}
```

Keep reason codes distinct. End-to-end completion does not label unavailable code defective.

```mermaid
graph TD
    SCH["Scheduled compatible run"] --> START{"Started?"}
    START -->|No| U["Unavailable"]
    START -->|Yes| ATT["Attempted"]
    ATT --> PASS["Checks passed"]
    ATT --> FAIL["Checks failed"]
    ATT --> LIM["Timeout / crash / budget"]
    ATT --> INC["Permission / grader inconclusive"]
    PASS --> SUC["Y = 1"]
    FAIL --> UNS["Y = 0"]
    LIM --> UNS
    INC --> UNS
    U --> UNS
```

$R_i$: scheduled compatible repetitions. Launch coverage and completion:

```math
\hat a_h=\frac{1}{|\mathcal I|}\sum_{i\in\mathcal I}\frac{1}{R_i}\sum_{r=1}^{R_i} A_{hir},
\qquad
\hat p_h=\frac{1}{|\mathcal I|}\sum_{i\in\mathcal I}\frac{1}{R_i}\sum_{r=1}^{R_i}Y_{hir}.
```

Secondary: success conditional on start.

```math
\hat p_h^{\mathrm{started}}
=
\frac{1}{|\mathcal I_h^+|}
\sum_{i\in\mathcal I_h^+}
\frac{\sum_{r=1}^{R_i}Y_{hir}}{\sum_{r=1}^{R_i}A_{hir}},
\quad
\mathcal I_h^+=\left\{i\mid\sum_r A_{hir}>0\right\}.
```

Report task/repeat counts, exclusions, no-starts and inconclusive cases. Zero denominator: N/A.

## 5. Paired estimands and uncertainty

For harnesses $a,b$, use the same compatible task/repeat blocks $\mathcal B_i^{ab}$, including unavailable starts:

```math
d_i^{ab}=
\frac{1}{|\mathcal B_i^{ab}|}
\sum_{r\in\mathcal B_i^{ab}}(Y_{air}-Y_{bir}),
\qquad
\hat\Delta_{ab}=
\frac{1}{|\mathcal I_{ab}|}\sum_{i\in\mathcal I_{ab}} d_i^{ab}.
```

$\mathcal I_{ab}=\{i\mid|\mathcal B_i^{ab}|>0\}$. Equal task weights. For attempt-conditioned sensitivity, restrict to blocks started by both; disclose reduced counts.

Resample independent task blocks, preserving all matched repetitions. For $k=1,\ldots,K$:

```math
\begin{aligned}
(i_1^{*(k)},\ldots,i_n^{*(k)}) &\sim \mathrm{Bootstrap}(\mathcal I_{ab}),\\
\hat\Delta_{ab}^{*(k)} &=\frac{1}{n}\sum_{j=1}^{n}d_{i_j^{*(k)}}^{ab},\\
\mathrm{CI}_{95\%}&=
\left[Q_{0.025}(\hat\Delta^*),Q_{0.975}(\hat\Delta^*)\right].
\end{aligned}
```

$n=|\mathcal I_{ab}|$. Freeze seed and $K$; resample repository/fixture clusters if dependent. With too few clusters, report paired observations without an interval.

## 6. Latency, usage and cost

For started runs with valid timing records:

```math
T_{hir}=t_{\mathrm{terminal}}-t_{\mathrm{start}},
\qquad
L_h=(Q_{0.50}(\{T_{hir}\}),Q_{0.95}(\{T_{hir}\})).
```

Include timeout durations and statuses; show success-conditioned latency separately.

An observable usage vector retains provider accounting categories:

```math
U_{hir}=(u_{\mathrm{input}},u_{\mathrm{output}},u_{\mathrm{cached}},u_{\mathrm{reasoning}}),
\qquad
F_{hir}=(f_{\mathrm{calls}},f_{\mathrm{errors}},f_{\mathrm{retries}}).
```

Missing fields: null. Sum only disjoint documented billable categories.

Given disjoint billable counts $u_{hirj}$ and dated per-token rates $\rho_j$:

```math
\widehat C_{hir}=\sum_{j\in\mathcal J}\rho_j u_{hirj}.
```

Separate observed charges, estimates and subscriptions. Missing price/count: N/A.

$K_{hir}=1$ if cost is known for the stated cost type; otherwise $0$.

```math
\gamma_h=
\frac{\sum_{i,r} K_{hir}A_{hir}}{\sum_{i,r}A_{hir}},
\qquad
\bar C_h^{\mathrm{known}}=
\frac{\sum_{(i,r)\mid K_{hir}A_{hir}=1} C_{hir}}
{\sum_{i,r}K_{hir}A_{hir}}.
```

Conditional mean. Report coverage and counts for each cost type, token field and tool metric separately.

## 7. Results pipeline

```mermaid
graph TD
    L["Immutable run records"] --> V["Schema + integrity checks"]
    V --> G["Independent grader outcomes"]
    G --> J["Join compatible task / repeat blocks"]
    V --> C["Availability + telemetry coverage"]
    J --> S["Success + paired differences"]
    J --> U["Timing + resource distributions"]
    C --> O["Results with denominators"]
    S --> O
    U --> O
    O --> RAW["Raw records / manifest"]
    O --> REP["Plots / intervals / failure breakdown"]
```

Report tradeoffs, without a composite ranking or universal claim.

## 8. Build sequence

```mermaid
graph TD
    P["1. Task schema + frozen protocol"] --> R["2. Offline runner + test adapters"]
    R --> A["3. Documented harness adapters"]
    A --> E["4. Repeated pilot + freeze evaluation"]
    E --> D["5. Results + reproducibility manifest"]
```

Sequential first; parallel runs require controlled contention tests.
