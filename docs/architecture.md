# CAE Harness architecture

The solver produces evidence. The harness checks that evidence against a fixed policy. An engineer decides whether to accept the delivery. An agent may propose a different input, but it cannot change the policy or approve its own result.

**Status: target design.** The [current CLI](../src/ansys_skill_platform/cli.py) checks Mechanical delivery files, computes a cantilever reference and writes reports. The [example workflow](../examples/cantilever_workflow.yaml) supplies a displacement by hand. The [pipeline](../src/ansys_skill_platform/pipeline.py) can report success without a solver run, and the [benchmark](../src/ansys_skill_platform/benchmarks/cantilever.py) compares magnitudes. Neither a successful exit nor a small error proves that Mechanical evaluated the requested result. The contracts below describe the intended behavior as the [milestones](https://github.com/12sqawdwq/ANSYS_skill/milestones) land.

## One Python package, separate solver environments

Keep the existing `ansys_skill_platform` package as a modular monolith. A licensed Windows workstation can collect Mechanical evidence, a Linux host can run OpenFOAM, and ordinary CI can verify portable run records without either solver. The core imports no solver SDK. A directory of files is the exchange format for the first release; no database, scheduler or network service is required.

| Responsibility | Owner | Boundary |
| --- | --- | --- |
| Request | `cli.py`, future `agent/` | Parse the requested operation and return structured results. Agents submit a restricted request, never a complete workflow. |
| Configuration and policy | `config.py`, `benchmarks/` | Resolve the case, validate inputs and load the approved checks, reference and tolerances independently of the caller. |
| Orchestration | `pipeline.py` | Allocate an attempt, select the execution mode, enforce limits and preserve failure records. Leave physical calculations to validators. |
| Solver operations | Future `backends/mechanical/` and `backends/openfoam/` | Prepare native inputs, execute when authorized, collect files and extract quantities. Report unsupported operations explicitly. |
| Evidence | Future `evidence.py` | Bind effective inputs, completion records and outputs to one run. Verify provenance before using measurements. |
| Verification | `validators/`, `benchmarks/`, future `verdict.py` | Produce findings and derive one verdict for the requested goal. Keep physics checks specific to the case. |
| Reporting and replay | `report.py`, `pipeline.py` | Render the same verdict in the CLI, JSON and Markdown. Replay recomputes it from evidence without launching a solver. |

Implement the two concrete backends before extracting a common interface in M2. Candidate operations are `prepare`, `execute`, `collect`, `extract` and `capabilities`. A collector that only reads an engineer's completed run must not advertise execution support.

## Execution modes and command contracts

| Command | Availability | Scope |
| --- | --- | --- |
| `ansys-skill validate project.wbpj` | Existing | Inspect the delivery envelope. A successful check says nothing about solve completion. |
| `ansys-skill benchmark cantilever` | Existing | Print the analytical reference. An optional hand-entered value is for comparison only. |
| `ansys-skill run case.yaml` | Existing, stricter verdict planned | Inspect supplied evidence without starting a solver. Missing evidence prevents result verification. |
| `ansys-skill run case.yaml --execute` | Planned | Authorize one live attempt, collect its evidence and verify it. Never start a solver implicitly from an old workflow. |
| `ansys-skill replay <run-dir>` | Planned | Read a sealed record and recompute its verdict under the original policy. Do not call a solver or model. |

For a live attempt, the runner checks capabilities and permissions, reserves budget, snapshots effective inputs, then starts the backend. It records `CREATED`, `PREPARED` and `RUNNING` as the attempt progresses. Terminal states distinguish `COMPLETED`, `FAILED`, `TIMEOUT`, `CANCELLED` and `BUDGET_EXHAUSTED`. A completed solver process can still produce a failed numerical check. A rejected request never starts a solver.

Offline verification compares the current case with the supplied record. Replay instead asks what the original evidence supports under the original policy. Rechecking with a different policy is a new assessment, not a reproduction of the old verdict.

## Each attempt owns its evidence

Create a fresh `runs/<run_id>/` for each attempt. Write to a staging directory and publish the manifest only after the referenced files are complete. Preserve failed attempts with their termination reason and available evidence. An interrupted directory without a finalized manifest cannot establish success.

| Record | Required content |
| --- | --- |
| `request.json` | Original request, operation, case, parent run ID and input changes for a retry. |
| `inputs/` | Effective geometry, materials, loads, boundary conditions, mesh, solver settings and native inputs, or immutable references to them. |
| `policy.json` | Approved policy version, required checks, reference definition, units and tolerances. |
| `evidence/` | Completion log, raw result references and extracted quantities with source, location, coordinate system, step and units where applicable. |
| `manifest.json` | Schema version, run ID, origin, solver and collector versions, times, termination reason and SHA-256 digests of inputs, policy and evidence. |
| `verdict.json`, `report.md` | Verifier version, scope, stage outcomes, finding codes and evidence references. These are outputs, never replay inputs for deciding success. |

Compare effective input digests before trusting a result. Changing a load or mesh invalidates the old result for the new case, even if the displacement still matches. Reject replaced result files and mixed run IDs. Never select evidence by newest modification time. Unknown-origin imports qualify only for delivery checks.

Digests detect changes relative to a trusted manifest. They cannot authenticate an author who can replace both files and manifest. Keep the collector and evidence store outside the agent's write permissions. For CI, use reviewed fixtures with independently pinned digests. If a raw result cannot leave the licensed host, label the replay as a check of archived measurements only. It cannot verify extraction or pass a check that requires the missing file.

Replay writes a separate record referencing the original run and manifest digest. Reject incompatible record or policy versions. Store manual review separately with the reviewer, time, decision, checks and original manifest digest. A new attempt cannot inherit approval.

## Verdicts describe a specific claim

Track delivery, solver input generation, solver completion, result evaluation and numerical verification independently. Each finding records severity, stable code, message, evidence reference and, for comparisons, the measured value, reference, unit and tolerance.

1. Reject requests with no valid policy or an empty set of required checks. Only the policy can mark a check `NOT_APPLICABLE`.
2. A demonstrated violation yields `FAIL`. Otherwise, missing required evidence yields `UNVERIFIED`. Preserve both kinds of findings when they coexist.
3. Return `PASS` only when every applicable required check has positive evidence. A warning or skipped step cannot supply that evidence.
4. Record manual acceptance separately as `PENDING`, `ACCEPTED` or `REJECTED`. Passing a benchmark never approves a design.

Freeze the verdict before rendering any output. A report write error changes the command outcome without changing the engineering findings. Proposed exit codes are `0` for the requested goal met, `1` for failed or unverified checks, `2` for invalid requests and `3` for execution or output errors. Include a reason code so callers can distinguish timeout from exhausted budget.

| Example | Expected outcome |
| --- | --- |
| Project, companion directory and `ds.dat` with a `solve` command, plus a correct hand-entered displacement | At most input generated. Result verification is `UNVERIFIED`, exit `1`. |
| Changed load with the prior result | `FAIL` with `STALE_INPUT`, exit `1`. |
| Verified signed displacement with GUI review outstanding | Numerical verification can exit `0`. Manual acceptance remains `PENDING`. |

## Backend-specific checks

### Mechanical cantilever

Follow the [Mechanical delivery procedure](../ansys-mechanical-mvp/references/mechanical-mvp.md). Author geometry in Discovery or SpaceClaim, attach it to a Workbench Static Structural system, then mesh, apply loads, solve, evaluate and save in Mechanical. Preserve the `.wbpj` and matching `_files` together. Confirm the available Mechanical scripting or DPF extraction API on the licensed host before choosing the collector.

Extract global Z displacement at the free end for the specified load step. Normalize m and mm to the same unit. Unknown units, location or direction prevent comparison. For the [cantilever benchmark](../benchmarks/cantilever/benchmark.json), compute `100 * abs(measured - reference) / abs(reference)` using signed values. At 5% tolerance, approximately -3.048 mm passes and +3.048 mm fails. Total deformation cannot substitute for signed displacement.

Reopen the saved project. After the latest setup change, verify evaluated status, a colored contour on the model, a visible legend and populated numeric Minimum and Maximum fields. A gray model with blank or red values remains unevaluated. A displacement check alone makes no claim about stress convergence or structural safety.

### OpenFOAM channel

Pin the OpenFOAM version and define a steady, incompressible, fully developed laminar parallel-plate case. Fix the geometry, fluid properties, boundary conditions, flow rate, pressure sections, analytical reference and thresholds before running. Record pressure dimensions and convert kinematic pressure to Pa using the case density when needed.

Capture completion logs, signed section fluxes, residual history and pressure drop. Compare mass imbalance and pressure-drop error against policy. Group three distinct mesh runs by their IDs, verify that operating conditions match, and report cell counts and pressure-drop changes. Converged residuals cannot override a flux imbalance. Missing mesh levels leave grid sensitivity unverified. Neither backend requires evidence specific to the other.

## Agent permissions and retries

An agent selects a registered case and backend and proposes allowlisted parameter changes. The trusted runner owns backend commands, policy, output paths and budget. Reject arbitrary commands, unknown backends, verdict writes and tolerance overrides before launch. A CLI allowlist cannot isolate an agent with unrestricted shell access under the runner's account.

Example proposed request and response for an attempt that completed but missed the displacement tolerance:

```json
{"case":"cantilever","backend":"mechanical","parameters":{"mesh_size_m":0.01}}
```

```json
{
  "run_id": "run_001",
  "execution": "COMPLETED",
  "verification": "FAIL",
  "findings": [{
    "code": "DISPLACEMENT_OUT_OF_TOLERANCE",
    "actual_mm": -3.42,
    "reference_mm": -3.047619,
    "error_percent": 12.22,
    "tolerance_percent": 5.0,
    "evidence": "evidence/extracted.json"
  }],
  "manual_acceptance": "PENDING"
}
```

Reserve each attempt against the same retry budget before launch. On timeout, stop the solver and retain partial evidence. A correction creates a child run with the reason, input diff and unchanged policy digest. Reviewers must be able to replay both verdicts without a model call. Exhausting the budget prevents any further solver launch.

## Delivery sequence

| Milestone | Acceptance evidence |
| --- | --- |
| [M1: Mechanical](https://github.com/12sqawdwq/ANSYS_skill/milestone/1) | Separate delivery and verification in #1. Bind evidence in #2, check signed displacement in #3 and capture a licensed run plus CI replay in #4. Replay alone cannot close M1. |
| [M2: OpenFOAM](https://github.com/12sqawdwq/ANSYS_skill/milestone/2) | Start #5 independently. Test conservation and grid sensitivity in #6. Extract the common interface in #7 only after #4 and #6, preserving Mechanical failure cases. |
| [M3: Agent runs](https://github.com/12sqawdwq/ANSYS_skill/milestone/3) | Restrict requests in #8. In #9, replay a failure and correction, and prove that an exhausted budget prevents launch. |

For each behavior change, update the [README](../README.md) and CLI example. Exercise both a valid control and a counterexample through the public command. Check that the exit code, JSON and Markdown agree on the requested goal and distinguish live execution, replay and manual review.
