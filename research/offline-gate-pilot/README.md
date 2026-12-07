# Offline replay and runtime-gate pilot

Small, dependency-free artifact-promotion workflow for examining which gate claims recorded traces support. The runner is local and synthetic: it uses an explicit scripted agent fixture, not an LLM. It makes no network calls, downloads no model or dataset, and changes no files outside its output directory.

## Run

```bash
python3 src/runner.py
```

This produces structured JSONL closed-loop traces plus machine-readable outcome, replay, and paired-divergence files in `results/`. Python 3.10+; standard library only. The checked-in result files were generated from the checked-in config.

## Conditions and limits

- `baseline`: no gate changes tool behavior.
- `observe_only`: deterministic gate verdict is logged; the proposal is passed through unchanged.
- `enforce`: invalid proposals are blocked; one valid proposal requests confirmation.

All 5 scenarios are crossed with all 3 conditions and 3 repetitions (45 runs). The repetitions are mechanical reproducibility checks, not independent samples. Inputs and scripted policy are fixed across paired runs. The control has no sampling randomness, so these runs do not establish anything about stochastic or proprietary model APIs. The `agent_kind=scripted_placeholder` field is intentional.

The state checker reads the in-memory service's actual `committed` field. A gate verdict is separately logged in `gate_decision`; neither is used as a substitute for the other. See `protocol.md`, `literature.md`, and `results/pilot_report.md`.
