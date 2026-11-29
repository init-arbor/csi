# Guideline

- Always reply in Traditional Chinese
- Ask user questions when you are not sure anything from the request.

# Repository Guidance for Codex

## Purpose

This repository contains long-lived scientific and communications-system simulation code. Optimize for numerical correctness, reproducibility, maintainability, reviewability, and traceable experiments—not merely for producing a result once.

## Source of truth

- Read `README.md`, `pyproject.toml`, the relevant configuration files, and nearby tests before changing code.
- Treat equations, interface contracts, units, tensor shapes, and accepted numerical tolerances documented in the repository as requirements.
- If documentation and implementation disagree, report the conflict. Do not silently choose one.
- Do not invent missing physical assumptions. State the missing assumption and ask when it can materially change the result.

## Git workflow

- At the start of a task, inspect the current branch and `git status`.
- Preserve all pre-existing user changes. Never discard, overwrite, reset, or reformat unrelated work.
- Keep changes narrowly scoped. Avoid opportunistic refactors unless they are necessary for the requested change.
- Review the final diff before reporting completion.
- Do not commit, amend, rebase, merge, push, create tags, or open pull requests unless explicitly requested.
- When asked to commit, use one logical change per commit and a Conventional Commit message such as `feat(sim): ...`, `fix(channel): ...`, or `test(estimator): ...`.
- Do not add generated results, caches, checkpoints, raw datasets, profiler traces, or local environment files to Git.
- Use Git LFS only for genuinely versioned large reference assets, never as the default location for experiment outputs.

## Preferred repository layout

- `src/<package>/`: reusable simulation library and algorithms
- `configs/`: version-controlled experiment configurations
- `experiments/`: thin experiment entry points; no duplicated core algorithms
- `tests/unit/`: fast deterministic unit tests
- `tests/integration/`: component and pipeline tests
- `tests/regression/`: small approved numerical baselines
- `scripts/`: developer and automation entry points
- `docs/`: mathematical assumptions, architecture, interfaces, and experiment protocols
- `results/`: generated local outputs; ignored by Git

Do not create a second layout when the repository already has an established equivalent.

## Architecture rules

- Separate physical models and algorithms from configuration parsing, orchestration, plotting, logging, and file I/O.
- Put reusable behavior in importable modules. Keep notebooks and command-line entry points thin.
- Prefer small modules with explicit inputs and outputs over global mutable state.
- Use typed, validated configuration objects. Prefer frozen dataclasses for stable simulation parameters unless the repository already uses another configuration system.
- Pass random-number generators, device, dtype, and configuration explicitly when practical.
- Avoid hidden singleton state, import-time computation, path assumptions, and environment-dependent defaults.
- Preserve public interfaces unless a breaking change is explicitly approved. If a break is necessary, document the migration.
- Add dependencies only when their maintenance value clearly exceeds their cost. Reuse existing dependencies first.

## Python conventions

- Support the Python versions declared by `pyproject.toml`.
- Use type hints for public functions, configuration objects, array/tensor shapes where practical, and non-obvious return values.
- Use descriptive names tied to the domain. Include units in names when ambiguity is possible, such as `delay_s`, `snr_db`, or `carrier_hz`.
- Use NumPy-style docstrings for public APIs and non-obvious numerical routines. Document assumptions, dimensions, units, dtypes, and returned values.
- Prefer vectorized, readable implementations. Optimize only after measuring a real bottleneck.
- Do not use broad exception handling or silently replace invalid numerical values.
- Keep formatting, linting, and import ordering mechanical; use the repository's configured tools.

## Numerical and tensor safety

- State expected shapes near public numerical interfaces, for example `[batch, rx, tx, subcarrier]`.
- Validate important dimensions, ranges, units, and invariants at boundaries.
- Avoid silent broadcasting when it can hide a shape error. Reshape or expand dimensions explicitly.
- Make real/complex dtype conversions explicit. Never silently discard an imaginary component.
- Make device transfers explicit and avoid unnecessary CPU/GPU synchronization inside hot loops.
- Use numerically stable formulations and explain non-obvious stabilizers, regularization, clipping, or epsilon values.
- Never compare floating-point arrays for exact equality unless the values are discrete by construction.
- Choose tolerances from the expected scale, dtype, conditioning, and device—not merely to make a test pass.
- When changing an algorithm, compare against a simple trusted reference on a small problem.

## Reproducibility

- Every runnable experiment must accept an explicit seed and configuration.
- Seed every random source used by the experiment, including Python, NumPy, and PyTorch as applicable.
- Do not promise bitwise CPU/GPU or cross-GPU reproducibility unless it is actually enforced and tested.
- Save, alongside each result: resolved configuration, seed, timestamp, Git commit, dirty-tree status, package versions, Python version, device/GPU identity, dtype, and command or entry point.
- Use a unique run directory. Never overwrite a previous run unless the user explicitly requests it.
- Keep scientific defaults in version-controlled configuration files rather than only in shell commands.
- Lock the development environment with `pyproject.toml` and the repository's lock file. Avoid unbounded dependency ranges for core numerical packages.

## Simulation design

- Separate scenario generation, channel/model generation, transmitter, receiver/estimator, metrics, aggregation, and visualization.
- Keep Monte Carlo loop control independent from the single-trial computation.
- Return raw sufficient statistics before computing presentation-specific summaries when practical.
- Record the number of trials and failed or rejected trials. Never silently drop failures.
- Label plotted axes with names and units. Plotting code must not alter the data being measured.
- For sweeps, define parameters declaratively and derive output identities from the resolved configuration.
- For distributed or batched simulations, ensure that random streams do not overlap.

## Testing policy

- Every bug fix needs a regression test that fails before the fix and passes after it.
- Every new public behavior needs focused tests for the normal case and meaningful edge cases.
- Unit tests must be fast, deterministic, and small enough for routine local execution.
- Add at least one smoke test for every important experiment entry point using a tiny configuration.
- Test mathematical invariants where applicable: dimensions, Hermitian symmetry, positive semidefiniteness, normalization, power conservation, bounds, and monotonic trends.
- Statistical algorithms should be tested with confidence bounds, distributional properties, or robust trend checks—not fragile exact Monte Carlo outputs.
- Keep approved regression baselines small and explain how they were generated. Updating a baseline requires justification in the diff.
- Mark GPU-only and slow tests explicitly. The default test command must not require a GPU unless the repository is intentionally GPU-only.
- Where supported, compare a small CPU reference and GPU result using justified tolerances.

## Performance work

- Establish a correct reference implementation before adding a faster implementation.
- Benchmark representative shapes after warm-up and synchronize asynchronous devices when timing.
- Report runtime, peak memory, device, dtype, batch size, and input shapes.
- Do not trade numerical correctness or reproducibility for speed without documenting and measuring the tradeoff.
- Avoid changing public behavior during a performance-only task.

## Commands and verification

Use the commands already defined in `pyproject.toml`, `Makefile`, `justfile`, or CI. If the repository has no equivalent yet, prefer this toolchain:

- Environment and dependency lock: `uv`
- Tests: `pytest`
- Formatting and linting: `ruff`
- Static typing: `mypy` or `pyright`, choosing one for the repository

Before declaring a change complete:

1. Run the narrowest tests that exercise the change.
2. Run the relevant formatter, linter, and type checker.
3. Run the broader test suite when risk and runtime justify it.
4. Run a tiny end-to-end simulation when an experiment path changed.
5. Inspect `git diff --check`, `git status`, and the final diff.

If a check cannot run, clearly state the command, the blocker, and what remains unverified.

## Documentation requirements

- Update documentation when equations, assumptions, configuration keys, interfaces, output schemas, or reproduction commands change.
- Explain why a non-obvious algorithmic choice exists; do not merely restate the code.
- Keep a short reproducible example for major simulation paths.
- Record architecture decisions that would otherwise be repeatedly rediscovered.

## Completion report

At handoff, summarize:

- the behavior changed and the main files involved;
- tests and checks actually run, with their results;
- numerical assumptions or tolerance choices;
- compatibility, performance, or reproducibility implications;
- remaining risks or unverified items.

Do not claim success based only on code inspection when executable validation was possible.
