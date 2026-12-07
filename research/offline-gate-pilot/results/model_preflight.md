# Model-run preflight

**Checked:** 7 December 2026. **Status:** stopped before any model/API call.

## Configuration findings

- Scenario configuration still selects `scripted_placeholder`; `model_id`, temperature, and seed are null. There is no provider or maximum-spend field.
- Common provider, endpoint, model, API-token, and budget environment variables checked for OpenAI, Anthropic, Google, and generic LLM configuration were unset. No secret values were read or printed.
- No model calls were made; API-call count and cost for this preflight are both zero.

## Trace coverage finding

The existing harness is not yet a model-trace recorder. It logs the scenario task text, scripted action/event labels, promotion-attempt digest, gate verdict, and simplified initial/final service state. It does not record the complete model request (including assembled instructions and tool schema), model output, structured tool-call name/arguments/response, or full environment snapshots at each transition.

## Required before resuming

1. Configure one explicit provider, exact model, and approved endpoint/account.
2. Configure a maximum spend; do not make a paid call without it. Provide credentials through a secure environment mechanism, not in this report or chat.
3. Extend the existing harness to persist redacted-safe model inputs/outputs, actual tool-call payloads, environment state, gate decision, and final state.

Keep the five scenarios, three conditions, and outcome predicates unchanged. No model run has been attempted.
