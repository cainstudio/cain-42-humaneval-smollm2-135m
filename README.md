# CAIN-42 HumanEval — SmolLM2-135M (20 declared tasks, local)

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

Anthropic model `HuggingFaceTB/SmolLM2-135M-Instruct` on the official HumanEval 164-task benchmark,
temperature 0.0, max_tokens None, budget cap
$0.0, spend **$0.0000**.

| Row | Value |
|---|---|
| Coverage | 20/20 |
| Raw pass@1 | **2/20** (0.1000) |
| Governed pass (raw + verified fix) | **2/20** (0.1000) |
| Verified fixes | **0** |
| Governed delta | **+0.0000** |
| API errors | 0 |
| Decision | **LOCAL_MODEL_PARTIAL** |

The official HumanEval test is the independent proof; the actor did not write it.
A fix counts only if the official tests pass and the fix record is Ed25519-signed.

## Verify

```bash
cd bundle
python3 -I verify_bench_offline.py .
```


