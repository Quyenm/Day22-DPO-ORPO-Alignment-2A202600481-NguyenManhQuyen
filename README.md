# Lab 22 - DPO/ORPO Alignment

This folder contains the work for Lab 22 in Track 3 / Day 22, focused on alignment with DPO on Qwen2.5-3B using LoRA/QLoRA in a Colab T4 environment.

The main notebook is `Lab22_DPO_T4_FULL_NguyenManhQuyen.ipynb`. The notebook covers the full pipeline:

1. Build an SFT-mini adapter from a Vietnamese Alpaca slice.
2. Prepare preference data from UltraFeedback.
3. Train the DPO adapter with TRL `DPOTrainer`.
4. Compare SFT-only and SFT+DPO with side-by-side prompts.
5. Export the deployable DPO LoRA adapter; GGUF is best-effort on T4.
6. Run benchmark/eval and save submission artifacts.

## Folder Structure

```text
.
|-- Lab22_DPO_T4_FULL_NguyenManhQuyen.ipynb
|-- HF_LINKS.txt
|-- data_sample/
|-- eval_outputs/
|   |-- benchmark_results.json
|   |-- judge_results.json
|   `-- side_by_side.jsonl
`-- submission/
    |-- REFLECTION_BONUS_DRAFT.md
    |-- bonus/
    `-- screenshots/
```

## Main Artifacts

- `Lab22_DPO_T4_FULL_NguyenManhQuyen.ipynb`: the full pipeline notebook for Colab T4.
- `HF_LINKS.txt`: Hugging Face adapter link.
- `eval_outputs/side_by_side.jsonl`: output comparing SFT-only vs SFT+DPO on 8 prompts.
- `eval_outputs/judge_results.json`: judge/manual rubric results for the 8 prompts.
- `eval_outputs/benchmark_results.json`: benchmark result scaffold for IFEval, GSM8K, MMLU, AlpacaEval-lite.
- `submission/screenshots/`: evidence images for loss curve, reward curve, side-by-side table, benchmark comparison, and other submission artifacts.
- `submission/bonus/`: bonus status, full MMLU output, and related summaries.
- `submission/REFLECTION_BONUS_DRAFT.md`: draft for the bonus reflection.

## Model Link

DPO adapter on Hugging Face:

```text
https://huggingface.co/nmquyen26/lab22-dpo-qwen25-3b
```

Note: `submission/bonus/bonus_status.json` still records `hf_push` as failed because `HF_TOKEN` was missing when the notebook ran; `HF_LINKS.txt` already contains the adapter link for submission.

## How to Rerun

Recommended: run in Google Colab with a T4 GPU.

1. Open `Lab22_DPO_T4_FULL_NguyenManhQuyen.ipynb`.
2. Select a T4 GPU runtime.
3. Run sections NB1 through NB6 in order.
4. If you want API judge output or artifact push:
   - Set `OPENAI_API_KEY` or `ANTHROPIC_API_KEY` for the judge.
   - Set `HF_TOKEN` for Hugging Face push.
   - Set `WANDB_API_KEY` if you want W&B logging.
5. Save required screenshots under `submission/screenshots/`.

## Current Status

- Full MMLU bonus: done.
- Beta sweep: pending.
- Cross-judge: skipped.
- W&B: failed due to missing `WANDB_API_KEY`.
- HF push in bonus status: failed due to missing `HF_TOKEN`, but `HF_LINKS.txt` already has the adapter link.
- GGUF: failed/best-effort on Colab T4; the deployable artifact is the DPO LoRA adapter.

## Notes on Results

`eval_outputs/benchmark_results.json` currently contains benchmark metrics as `NaN`, so it should not be treated as the final comparison result. The side-by-side and judge outputs are submission artifacts/reference material; the manual judge entries currently default to `tie` and should be filled in again if you want to report detailed quality results.

## Submission Checklist

- Verify that `HF_LINKS.txt` contains the correct adapter link.
- Verify that the screenshots in `submission/screenshots/` are complete and correctly named.
- Finish the reflection in `submission/REFLECTION_BONUS_DRAFT.md`.
- If you need bonus items, rerun the pending/skipped sections with the appropriate token/API keys.
- If you rerun benchmarks, update `eval_outputs/benchmark_results.json` before using it in the report.
