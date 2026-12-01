# Firefighter Problem: SAT, MaxSAT & CP-SAT Solvers



**Exact solving of the Firefighter Problem through propositional encodings, with bound-based preprocessing, cross-solver verification, and scalability analysis.**















## Key Highlights



- **100% Optimal on 50-Vertex Graphs (`n = 50`):** CP-SAT proves optimality on all **300/300** benchmark instances in an average of **2.0 s** (faster than BBGRL's 2.8 s), matching 298 cases, improving 2, and losing 0.

- **Strong Improvements on 100-Vertex Graphs (`n = 100`):** CP-SAT proves optimality on **271/300** instances and **outperforms BBGRL on 42 cases** (23 proven optimal, saving up to **33** fewer burned vertices), with only 1 loss due to timeout.

- **100% Cross-Solver Agreement:** Zero discrepancies across all **487** shared CP-SAT/SAT optimal solutions and **128** CP-SAT/MaxSAT optimal solutions, empirically validating encoding soundness.

- **Clear Scalability Regime (`n ≤ 100` vs. `n ≥ 500`):** Exact propositional encodings excel on small-to-medium graphs up to ~100 vertices; beyond 500 vertices, formula growth shifts the practical advantage to heuristic/approximate methods.



## Overview



This project solves the **Firefighter Problem** *exactly* by reducing it to propositional logic and solving it with three back-ends that share one unified model:



| Back-end | File | Approach |

|---|---|---|

| **SAT** (incremental) | `sat_thuong.py` | Glucose3 + `ITotalizer` + assumptions; tightens the burned-vertex threshold one step at a time. |

| **MaxSAT** | `Max_SAT.py` | Hard clauses for fire/defense dynamics and weight-1 soft units `¬b(v,T)` for the objective, solved by EvalMaxSAT. |

| **CP-SAT** | `cpSat.py` | Same Boolean dynamics with native linear cardinality constraints and a native objective in Google OR-Tools. |



The SAT and CP-SAT solvers share a common **preprocessing** pipeline (`Tien_Xu_Li.py`) combining distance-based unit propagation, lower bounds, greedy upper bounds, and certified horizon bounds. All results are benchmarked against the **BBGRL** reference set (`results-BBGRL.csv`).



## The Problem



Given an undirected graph $G=(V,E)$, a set $B \subseteq V$ of initially burning vertices, and an integer $D \ge 1$ (firefighters available per step):



- At each time step, fire spreads from every burning vertex to all of its **unprotected, non-burning** neighbors.

- Before fire spreads, the firefighter may **protect up to $D$ new vertices**. A protected vertex can never burn, and a burning vertex can never be protected.

- The process terminates once fire can no longer spread.



**Goal:** Find a protection schedule that minimizes the total number of burned vertices when the fire is contained.



## Method



### Variables



Time is discretized as $t \in \{0, 1, \dots, T\}$.



| Variable | Range | Meaning |

|---|---|---|

| `b[v,t]` | `0 ≤ t ≤ T` | Vertex *v* is burning at time *t* |

| `d[v,t]` | `0 ≤ t ≤ T` | Vertex *v* is protected at time *t* |

| `a[v,t]` | `1 ≤ t ≤ T` | A firefighter is **newly** placed on *v* at step *t* |

| `h[t]` | `1 ≤ t ≤ T` | Containment flag ("fire is contained at step *t*", SAT solver only) |

| `o[T,j]` | `1 ≤ j ≤ UB` | Totalizer output: $\sum_v b_{v,T} \ge j$ (SAT solver only) |



### Constraints



| # | Clause / Constraint | Meaning |

|---|---|---|

| 1–3 | `b(v,0)` for $v \in B$ · `¬b(v,0)` for $v \notin B$ · `¬d(v,0)` | Initial state |

| 4 | `¬b(v,t-1) ∨ b(v,t)` | Burning is permanent |

| 5 | `¬d(v,t-1) ∨ d(v,t)` | Protection is permanent |

| 6 | `¬d(v,t) ∨ ¬b(v,t)` | Mutual exclusion (cannot be both burning and protected) |

| 7–8 | `a(v,t) ↔ d(v,t) ∧ ¬d(v,t-1)` (3 clauses) | Identifies a *newly* placed firefighter |

| 9 | `∑_v a(v,t) ≤ D` | Per-step budget (sequential counter in SAT/MaxSAT; native linear constraint in CP-SAT) |

| 10 | `¬b(u,t-1) ∨ d(v,t) ∨ b(v,t)` $\forall \{u,v\} \in E$ | Fire spreads unless the neighbor is protected |

| 11 | `¬b(v,t) ∨ b(v,t-1) ∨ ⋁_{u∈N(v)} b(u,t-1)` | Causal propagation (vertices burn only from an already-burning neighbor) |

| 12 | `¬h(t) ∨ ¬b(u,t) ∨ b(v,t) ∨ d(v,t)` $\forall \{u,v\} \in E$ | Containment condition at step *t* |

| 13 | `¬b(v,t)` for `1 ≤ t < δ(v)` | Distance-based unit propagation |



The objective is to minimize $\sum_{v \in V} b_{v,T}$.



> Full mathematical formulation and algorithm details: [MODEL\_AND\_ALGORITHMS.md](https://www.google.com/search?q=MODEL_AND_ALGORITHMS.md). Output parsing and reproduction guide: [`RESULTS.md`](RESULTS.md).



### Preprocessing



Implemented in `Tien_Xu_Li.py` and shared by the SAT and CP-SAT solvers:



| Step | Description |

|---|---|

| **Distance map `δ(v)`** | Multi-source BFS from $B$. Fire cannot reach $v$ before step $\delta(v)$, yielding unit clauses `¬b(v,t)` for `1 ≤ t < δ(v)`. Unreachable vertices ($\delta = \infty$) never burn. |

| **Lower bound (`LB`)** | `LB = \|B\| + max(0, \|N(B) \ B\| - D)` — the first wave threatens `N(B) \ B`, of which at most $D$ vertices can be defended. |

| **Upper bound (`UB`)** | Greedy simulation with three heuristics: **C1** lowest ID, **C2** highest degree, **C3** random (20 runs, fixed seed). `(UB, T0)` is the lexicographic minimum of `(burned, rounds)`. |

| **Early exit** | If `UB == LB`, the greedy schedule is provably optimal and no solver call is needed (`optimal(greedy)`). |

| **Certified horizon (`T_ht`)** | `T_s = ⌈(n - \|B\|) / (D + 1)⌉`, `T_UB = UB - \|B\|`, `T_LB = ⌊(n - LB) / D⌋ + 1`, and `T_ht = max(1, min(T_s, T_UB, T_LB))` — a proven upper bound on the horizon beyond which no better solution can exist. |



### Search Procedure



```text

K ← UB,  T ← T_init            # in the current code T_init = T_ht

build steps 0..T, unit clauses (13), containment flag, totalizer on {b(v,T)}

loop:

    if K - 1 < LB:         return K               # proven optimal

    r ← Solve( assumptions: h(T), ¬h(t<T), ¬o(T, K) )  # "is there a solution with ≤ K-1 burned?"

    if r = SAT:            K ← #{v : b(v,T)}      # improve incumbent

    elif r = UNSAT and T < T_ht:

                           T ← min(2T, T_ht)      # extend horizon incrementally

                           add steps, new totalizer

    else:                  return K               # UNSAT at T = T_ht → optimal

```



> **Note on horizon initialization:** Although incremental horizon extension (`T < T_ht`) is implemented, the current code sets `T_init = min(T_ht, ⌈1.5·n⌉)`. Because `T_ht ≤ T_s ≤ n`, `T_init` always equals `T_ht` and the full certified horizon is encoded up front. Starting from a shorter horizon (e.g., `⌈1.5·T0⌉`) is a natural next step to shrink initial formulas on larger graphs.



Key design properties:



- **Incremental SAT solving:** Glucose3 preserves learnt clauses across iterations; threshold *K* and horizon flag `h(T)` are enforced via **assumptions** without rebuilding the CNF.

- **Certified optimality:** `UNSAT` at `T = T_ht` guarantees global optimality.

- **Graceful timeout handling:** On timeout, the best incumbent *K* is returned with status `TIMEOUT` (upper bound only).



## Implemented Solvers



### 1. SAT (`sat_thuong.py`)

Incremental Glucose3 (PySAT) using sequential-counter cardinality constraints, `ITotalizer` for the objective, and the full preprocessing pipeline. The default 1200 s time limit applies to solving time.



### 2. MaxSAT (`Max_SAT.py`)

Baseline MaxSAT model with fixed horizon `T = n`, hard clauses for dynamics, and weight-1 soft clauses `¬b(v,T)` solved via **EvalMaxSAT** (`hermax`). Runs **without preprocessing** and includes a built-in **schedule verifier** that independently validates every constraint on the returned model.



### 3. CP-SAT (`cpSat.py`)

Added after the initial SAT and MaxSAT experiments, using Google OR-Tools CP-SAT:



- Encodes `At-most-D` as a native **linear constraint** (avoiding sequential-counter auxiliary variables).

- Minimizes `∑ b(v,T)` bounded by `LB ≤ ∑ b(v,T) ≤ K - 1` across 8 workers.

- Enforces containment (`¬b(u,T) ∨ b(v,T) ∨ d(v,T)`) as a hard constraint at the final step.

- Because CP-SAT is non-incremental, any re-solve rebuilds the model; with `T_init = T_ht`, it typically builds once and solves to optimality or timeout.



## Repository Structure



```text

.

├── dataset/                    # Benchmark instances (*.in)

├── docs/                       # Supporting documentation (e.g., formal encoding spec)

├── ket_qua/                    # Output CSV logs (created automatically)

├── GraphParser.py              # .in parser → NetworkX graph and initial burning set

├── Tien_Xu_Li.py               # Preprocessing: δ(v), LB, greedy UB, certified horizon bounds

├── sat_thuong.py               # Incremental SAT solver (Glucose3)

├── Max_SAT.py                  # MaxSAT solver (EvalMaxSAT) + independent schedule verifier

├── cpSat.py                    # CP-SAT solver (Google OR-Tools)

├── file_run.py                 # Experiment runner (SAT / MaxSAT) with isolated subprocesses

├── MODEL_AND_ALGORITHMS.md     # Detailed model, preprocessing, search, and back-end notes

├── RESULTS.md                  # Output format, BBGRL reference comparison, and reproduction

├── LICENSE

└── README.md

```



## Installation



```bash

git clone https://github.com/25023189-bit/Firefighter-Problem-SAT-MaxSAT-CPSAT.git

cd Firefighter-Problem-SAT-MaxSAT-CPSAT



python -m venv .venv

source .venv/bin/activate        # Windows: .venv\Scripts\activate



pip install networkx python-sat ortools psutil

pip install hermax               # only needed for the MaxSAT solver

```



Requires **Python 3.10+**.



## Usage



### Run SAT or MaxSAT experiments



```bash

# SAT (default), D = 1..10, all instances in BBGRL/

python file_run.py --dir BBGRL



# Only graphs with 50 and 100 vertices, 20-minute limit

python file_run.py --dir BBGRL --n 50 100 --gioi-han 1200



# Run both SAT and MaxSAT for selected values of D

python file_run.py --phuong-phap SAT_thuong MaxSAT --D 1-5 8 10

```



| Option | Default | Description |

|---|---|---|

| `--dir` | `xyz` | Directory containing `.in` instances (e.g., `BBGRL`) |

| `--phuong-phap` | `SAT_thuong` | `SAT_thuong`, `MaxSAT`, or both |

| `--D` | `1-10` | Firefighters per step; accepts `2`, `1 2 3`, `1-10`, `1,2,5-7` |

| `--n` | all | Filter instances by vertex count |

| `--gioi-han` | `1200` | Time limit per case (seconds) |

| `--so-lan` | `1` | Number of repetitions |

| `--limit-files` | – | Run only the first *k* files |

| `--thu-muc-ket-qua` | `ket_qua` | Output directory |

| `--tiep-tuc` | – | Resume from an existing CSV |



Each case executes in an **isolated subprocess** terminated on timeout, preventing memory blow-ups or hangs in one instance from affecting the rest of the benchmark suite.



### Run CP-SAT



```bash

python cpSat.py

```



Reads `BBGRL/`, runs `D = 1..10` with a 1200 s limit, and writes `ket_qua/CP_SAT_KQ_<date>.csv`.



### Resume after interruption



All runners append one row per completed `(instance, D)` pair and automatically skip pairs already logged in prior CSVs. Press `Ctrl+C` at any time and re-run the same command to continue.



### Use as a Python library



```python

from GraphParser import doc_du_lieu_do_thi

from sat_thuong import giai_sat_thuong



G, V, Binit = doc_du_lieu_do_thi("BBGRL/50_ep0.1_0_gilbert_1.in")

status, burned, t_enc, t_solve, n_vars, n_clauses = giai_sat_thuong(G, V, Binit, D=2)

print(status, burned)        # e.g., optimal 7

```



## Input & Output Formats



### Instance format (`.in`)



Whitespace-separated integers:



```text

graph_id  n  m  param4  |B|

<|B| burning vertices>

<m edges: u v>

```



Both 0-based and 1-based vertex indexing are supported (1-based files are detected and converted automatically). Self-loops and duplicate burning vertices are stripped with a warning.



### Output CSV



| Column | Description |

|---|---|

| `File`, `Method` | Instance filename and solver (`SAT_thuong`, `MaxSAT`, `CP_SAT`) |

| `Nodes`, `Edges` | Graph size |

| `Firefighters` | Resource budget $D$ |

| `Variables`, `Clauses` | Encoded model size (`0` if solved during preprocessing) |

| `Encoding Time`, `Solving Time`, `Total Time` | Runtime breakdown in seconds |

| `Status` | `OPTIMAL`, or `SAT` / `TIMEOUT` / `UNKNOWN` when optimality is not proven |

| `Burned Nodes Found` | Best number of burned vertices found |

| `Convergence Time` | Certified horizon `T_ht` (`0` if solved during preprocessing) |



## Experimental Results



Benchmarks are evaluated against `results-BBGRL.csv` (graphs with `n ∈ {50, 100, 500, 1000}`, `D = 1..10`, 30 graphs per size). The `result` column is compared against `Burned Nodes Found` (**lower is better**) under a **1200 s** solving time limit.



### Coverage and optimality



| Solver | Graph size (`n`) | Cases run | Proven optimal | Not proven |

|---|---:|---:|---:|---:|

| **CP-SAT** | 50 | 300 | **300 (100%)** | 0 |

| | 100 | 300 | **271 (90.3%)** | 29 |

| | 500 | 300 | 92 (30.7%) | 208 |

| **SAT** (incremental) | 50 | 300 | 276 (92.0%) | 24 |

| | 100 | 300 | 201 (67.0%) | 99 |

| | 500 | 40 | 10 (25.0%) | 30 |

| | 1000 | 30 | 8 (26.7%) | 22 |

| **MaxSAT** (EvalMaxSAT) | 50 | 147 | 128 (87.1%) | 19 |



*MaxSAT was evaluated on a 147-case subset of `n = 50` without preprocessing (`T = n`); 19 cases timed out without a solution.*



### Comparison against BBGRL



| Solver | Size (`n`) | Better than BBGRL | Equal | Worse | No value |

|---|---:|---:|---:|---:|---:|

| **CP-SAT** | 50 | **2** | 298 | **0** | 0 |

| | 100 | **42** | 257 | 1 | 0 |

| | 500 | 3 | 126 | 171 | 0 |

| **SAT** | 50 | 0 | 280 | 20 | 0 |

| | 100 | 3 | 206 | 85 | 6 |

| | 500 | 1 | 13 | 25 | 1 |

| | 1000 | 0 | 9 | 20 | 1 |

| **MaxSAT** | 50 | 1 | 127 | **0** | 19 |



### Key findings & regime analysis



- **Soundness & zero optimality losses:** Every proven-optimal result across all three back-ends is at least as good as BBGRL. Whenever two solvers both proved optimality on the same case (**487** CP-SAT vs. SAT pairs; **128** CP-SAT vs. MaxSAT pairs), they agreed on the exact burned-vertex count with zero disagreements.

- **Exact dominance on small-to-medium graphs (`n ≤ 100`):** CP-SAT is the strongest back-end, proving 300/300 cases at `n = 50` and 271/300 at `n = 100` (vs. 276 and 201 for incremental SAT). At `n = 100`, CP-SAT improves upon BBGRL in **42 cases** (23 proven optimal), with the largest reductions being **33** (`100_ep0.1_0_gilbert_2`, `D = 7`), **19** (`100_ep0.1_0_gilbert_5`, `D = 9`), and **13** (`100_ep0.075_0_gilbert_3`, `D = 6`).

- **All "worse" cases stem from timeouts:** Every case where SAT or CP-SAT scored worse than BBGRL at `n ≤ 100` was an unproven timeout (20 for SAT at `n = 50`; 85 for SAT and 1 for CP-SAT at `n = 100`, specifically `100_ep0.1_0_gilbert_1`, `D = 6`).

- **Scalability boundary (`n ≥ 500`):** Beyond 100 vertices, time-expanded propositional models grow to hundreds of thousands of variables and clauses. At `n = 500`, CP-SAT proves 92/300 instances and trails BBGRL on 171 cases under the 20-minute cap; at `n = 1000`, SAT proves 8/30.



### Running time (solving time, seconds)



| Solver | Size (`n`) | Mean (s) | Max (s) |

|---|---:|---:|---:|

| **CP-SAT** | 50 | **2.0** | 39.8 |

| **CP-SAT** | 100 | 211 | 1620 |

| **CP-SAT** | 500 | 841 | 1344 |

| **SAT** | 50 | 152 | 1214 |

| **SAT** | 100 | 398 | 1250 |

| **MaxSAT** | 50 | 67 | 952 |

| **BBGRL** (reference) | 50 / 100 / 500 / 1000 | 2.8 / 7.5 / 54 / 111 | 8.4 / 16.9 / 86 / 172 |



*Mean runtimes include easy instances solved in ~0 s by preprocessing, so medians are substantially lower. BBGRL's max runtime (~17 s at `n = 100`) reflects a tight time-limited heuristic/search budget, whereas exact solvers here are allowed up to 1200 s to certify optimality.*



Raw experiment logs are stored in `ket_qua/` (`CP_SAT_KQ_*.csv`, `SAT_thuong_KQ_*.csv`, `MaxSAT_KQ_*.csv`).



## Scope & Limitations



- **Recommended regime (`n ≤ 100`):** Exact solving is highly effective up to ~100 vertices (CP-SAT proves 100% at `n = 50` and 90.3% at `n = 100`, with remaining timeouts concentrated in mid-range $D$ where the branching space is widest).

- **Large graphs (`n ≥ 500`):** Time-indexed encodings expand to hundreds of thousands of variables and clauses, making exact certification impractical within 20 minutes; heuristic or hybrid methods are preferable in this regime.

- **Unproven statuses:** Any `TIMEOUT`, `SAT`, or `UNKNOWN` status indicates an **upper bound only**, not a proven optimum.

- **Non-incremental CP-SAT & wall-clock overhead:** CP-SAT rebuilds its model on re-solves, and model construction plus worker startup can push wall-clock time slightly past the solver limit (up to 1620 s on one `n = 100` instance against the 1200 s cap).



## Authors



| Contributor | Role |

|---|---|

| **Nguyễn Kim Trung Đức** | Problem formulation and SAT encoding design |

| **Bùi Thế Dũng** | Implementation of all solvers (SAT, MaxSAT, CP-SAT), preprocessing pipeline, and experimental evaluation |



## License



This repository is published for **viewing and reference only**. Copyright © 2026 Nguyễn Kim Trung Đức and Bùi Thế Dũng. **All rights reserved.** You may not copy, modify, redistribute, or use the code or derived works without written permission from the authors. See [LICENSE](https://www.google.com/search?q=LICENSE) for details.



The benchmark instances (`BBGRL`) and reference results (`results-BBGRL.csv`) belong to their original authors and are **not** covered by this license.



If you reference this work in academic research, please cite:



```bibtex

@software{firefighter_sat,

  author = {Nguyễn Kim Trung Đức and Bùi Thế Dũng},

  title  = {Firefighter Problem: SAT, MaxSAT \& CP-SAT Solvers},

  year   = {2026},

  url    = {https://github.com/25023189-bit/Firefighter-Problem-SAT-MaxSAT-CPSAT}

}

```

