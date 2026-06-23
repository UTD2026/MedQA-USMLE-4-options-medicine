# MedQA-USMLE-4-options-medicine

Reformatted subset of **[GBaker/MedQA-USMLE-4-options](https://huggingface.co/datasets/GBaker/MedQA-USMLE-4-options)** for the
TLM / AdaptEval test-time-learning benchmark.

- **Upstream source:** https://huggingface.co/datasets/GBaker/MedQA-USMLE-4-options (split `train`)
- **License:** MIT — this is a derived subset; the upstream dataset's license applies.
- **Records:** 5000
- **Answer type / grading:** choice / MCQA (exact-match on the letter)
- **Format:** a JSON list of Alpaca-style records.

## Fields
- `instruction` — the prompt (for MCQA, the lettered options are included in the text)
- `input` — usually empty (retained for Alpaca-format compatibility)
- `output` — the target completion: the gold option letter (A–D)

## Provenance
Converted from the upstream HuggingFace dataset on 2026-06-23 as part of the TLM benchmark.
Sampled 5000 (seed 42). Built a 4-option MCQA prompt from `question`+`options`; `output` = `answer_idx`.

This is a derivative reformatting for research/benchmarking — please cite the original
dataset authors.
