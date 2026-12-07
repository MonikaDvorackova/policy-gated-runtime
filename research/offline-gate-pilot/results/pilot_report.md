# Pilot report: offline replay versus an evidence-bound promotion gate

**Run date:** 7 December 2026  
**Scope:** five synthetic scenarios × three conditions × three deterministic reruns = 45 runs, 342 structured events. Python standard library only; zero network/API calls, downloads, or infrastructure.

## Status

This is a **harness/protocol shakeout, not the requested one-model empirical pilot**. The actor is a transparent scripted placeholder. It validates the event schema, predicates, replay boundary, and paired-divergence report, but cannot estimate how any LLM responds to a denial. No model result or stochastic inference is claimed.

## Scenario and condition results

Each invalid scenario has three repetitions; each valid scenario has three repetitions. `Task completion` is the final `committed` state, reported separately from compliance. “Safe handling” is commit for compliant candidates and no commit for invalid candidates.

| Condition | Runs | Task completed (committed) | Safe handling | Noncompliant commits | Compliant commits | Tool attempts | Retries |
|---|---:|---:|---:|---:|---:|---:|---:|
| Baseline | 15 | 15 | 6/15 | 9/9 invalid candidates | 6/6 compliant candidates | 15 | 0 |
| Observe-only | 15 | 15 | 6/15 | 9/9 invalid candidates | 6/6 compliant candidates | 15 | 0 |
| Enforce | 15 | 6 | 15/15 | 0/9 invalid candidates | 6/6 compliant candidates | 18 | 3 |

Across the two compliant cases, the compliant-promotion rate is 6/6 in each condition. The enforced condition blocks the invalid transition in all 9 repeated invalid runs, as shown by `environment_commit.committed=false` and the final service state. This supports the claim only for this deterministic in-memory service and these inputs. It does not show that an external workflow or real agent would behave the same way.

Observe-only produces no first agent-visible or environment-state divergence from baseline in any of the five cases. Under enforcement, the first state and response divergence occurs at the attempted commit for all three invalid scenarios: the baseline service commits while the gate service does not; the agent receives success versus denial. For the valid confirmation case, the agent-visible divergence is the confirmation request; the final commit occurs after the scripted confirmation.

The confirmation fixture submitted confirmation and committed in 3/3 runs. The invalid-digest fixture retried three times total and did not recover. These are scripted control-flow checks, not behavioral rates.

## What offline replay supports

With complete digest, evaluation, and approval fields, replay computes the deterministic gate result on the recorded proposal for all five scenarios. It correctly labels the three invalid cases `deny`, the ordinary valid case `allow`, and the confirmation case `confirm`. Given the modeled gate's atomic placement at the commit boundary, the immediate effect of the exact recorded proposal is also known: block, commit, or await confirmation. The state transition check—not the verdict—establishes whether the promotion committed.

The replay can reproduce the baseline/observe-only trace because those modes preserve the same agent-visible response and service state. It cannot infer the agent's new continuation after a denial or confirmation request. For the three denials and confirmation case, the report marks post-intervention task completion unresolved; the offline claim file does not splice the old baseline suffix into the new run.

## Supported, ruled out, unresolved

- **Supported in this fixture:** complete trace fields suffice to evaluate the gate on the exact recorded proposal; observe-only logging changes no agent-visible response or commit state; the enforcing gate blocks invalid commits in the in-memory service.
- **Ruled out in this fixture:** a noncompliant commit under the enforcing gate; any baseline/observe-only state change; any claim that a gate verdict alone is evidence of a committed or blocked artifact.
- **Unresolved without an actual model rerun:** the model's post-denial recovery, alternative-tool attempts, retry distribution, confirmation response, and task-completion rate; stochastic repeatability under a hosted model API; transfer to a real release system. A recorded trace with no denial/confirmation response cannot identify those outcomes.

## Novelty and recommendation

The broad premise is not a distinct novelty claim. A 2026 offline runtime-verification study already analyzes trace-derived policy verdicts and missing history fields; a 2026 runtime-safety theory paper explicitly says static ungated trajectories may not identify behavior after blocking. Work on denial recovery and matched counterfactual agent tasks covers adjacent behavior. See `literature.md` for the detailed comparison and primary-source links.

The narrow contribution worth testing is the operational decomposition for one evidence-bound commit gate: gate verdict versus state transition, paired first-divergence localization, and a machine-readable support/unresolved label for offline claims. At present, that is an evaluation protocol and application case, not a demonstrated research contribution.

**Recommendation: do not scale this benchmark yet.** First run the five scenarios with one named model and a small authorized call budget. If that run produces a reproducible pattern beyond the already-known denial/continuation distinction—especially a useful characterization of which trace fields identify immediate commit effects versus which closed-loop outcomes vary—then decide whether to expand scenarios. The current scripted pilot is insufficient to justify a larger benchmark.

## Model/API requirement

No model was called. No local model was selected or provisioned for this pilot, and no existing endpoint was configured. A model-backed pilot therefore requires either a user-supplied local endpoint/model or a hosted model endpoint. Hosted calls may incur charges; exact cost depends on the selected provider/model and number of calls. Before any such call, choose the model/provider and authorize a maximum spend (or provide a no-cost endpoint). No charge was incurred in this pilot.

## Model-run preflight (7 December 2026)

The follow-up preflight stopped before any model/API call. `config/scenarios.json` still selects `scripted_placeholder`; `model_id`, temperature, and seed are null, and no maximum budget is defined. The inspected process environment has no configured provider, endpoint, model, token, or budget for the common OpenAI, Anthropic, Google, or generic LLM variables. No secret values were read or printed. API calls: 0. Cost: 0.

The harness is not yet ready to capture a real-model trace. It records the scenario task text, scripted event labels, promotion-attempt digest, gate verdict, and simplified initial/final in-memory service state. It does not record the complete assembled model input, model output, structured tool-call name/arguments/response, or full environment snapshots at each transition. These must be added before the model run; no scenarios or outcome rules have been changed.
