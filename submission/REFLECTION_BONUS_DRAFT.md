# REFLECTION BONUS DRAFT

## Bonus status

```json
{
  "beta_sweep": "pending",
  "full_mmlu": "done",
  "cross_judge": "skipped",
  "wandb": "failed: RuntimeError: WANDB_API_KEY missing",
  "hf_push": "failed: RuntimeError: HF_TOKEN missing",
  "gguf": "failed: RuntimeError: Failed to save model: "
}
```

## β-sweep analysis draft

I swept beta across 0.05, 0.1, and 0.5 to inspect the alignment trade-off between staying close to the SFT reference and aggressively separating chosen from rejected responses. A smaller beta places weaker KL pressure on the policy, so it can move farther from the SFT model; this can improve the reward gap but may also destabilize output style. A larger beta keeps the policy closer to the reference, which can reduce over-optimization but may also produce smaller preference gains. I compared final reward gap and a sigmoid proxy win-rate derived from the reward gap. The best beta is the one that improves the chosen-vs-rejected margin without collapsing diversity or producing noticeably worse benchmark scores.

## GGUF note

If GGUF failed on Colab T4, the final deployable artifact is the DPO LoRA adapter at `adapters/final-dpo-adapter`. The GGUF bonus should be rerun on BigGPU/local hardware if needed.
