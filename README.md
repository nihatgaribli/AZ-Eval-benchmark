# AZ-Eval

[![Leaderboard](https://img.shields.io/badge/%F0%9F%A4%97%20Leaderboard-live-blue.svg)](https://huggingface.co/spaces/nihatgaribli/az-eval-leaderboard)
[![Dataset](https://img.shields.io/badge/%F0%9F%A4%97%20Dataset-az--eval-yellow.svg)](https://huggingface.co/datasets/nihatgaribli/az-eval)
[![tests](https://github.com/nihatgaribli/AZ-Eval-benchmark/actions/workflows/tests.yml/badge.svg)](https://github.com/nihatgaribli/AZ-Eval-benchmark/actions/workflows/tests.yml)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22695091.svg)](https://doi.org/10.5281/zenodo.22695091)
[![Code license: MIT](https://img.shields.io/badge/code%20license-MIT-green.svg)](LICENSE)
[![Data license: CC BY 4.0](https://img.shields.io/badge/data%20license-CC%20BY%204.0-green.svg)](LICENSE-DATA)

**How well do language models answer in Azerbaijani, compared with their own English?**

AZ-Eval asks each model the same short factual and math questions in both languages and scores the answers
with open, repeatable rules. [**See the live leaderboard →**](https://huggingface.co/spaces/nihatgaribli/az-eval-leaderboard)

![Share of questions answered correctly in Azerbaijani and in English, for the best API model of each organisation and the best open models run on a laptop](docs/leaderboard.png)

## Main results

63 ranked models, 926 questions (v2.2), December 2026:

- **The best API models are nearly even.** GPT-6 Sol gets 92.5% in Azerbaijani and 92.9% in English,
  GPT-5.6 Sol 92.3% and 93.5%, and Gemini 3 Flash 91.6% and 93.0%.
- **Small open models are far behind.** In 31 of the 35 ranked open models run on a laptop, the gap is more than 20 points.
  The best of them, Qwen3.5-4B-Base, gets 45.6% in Azerbaijani and 72.2% in English.
- **Tuning on a neighbouring language can cost Azerbaijani.** Qwen3.5-4B-Base-Kazakh scores 22 points lower than its
  base model in Azerbaijani and 10 lower in English. The other Kazakh-tuned model changed by less than 1 point in both, and the
  comparison cannot say whether script, base model or training data is the cause.
- **A wrong score is not always a wrong fact.** Some models know the answer but write it in Cyrillic or in Turkish.
  A separate scoring mode shows how many Cyrillic answers would otherwise count as correct.

The test covers short answers only. It does not measure conversation, writing or translation quality.

## Dataset

Each item has an Azerbaijani and an English version with matching answers. No language model wrote, translated or
answered any item: they come from Wikidata templates, from algorithms, or were written by hand, and each was checked by a human.
For v2.1 and v2.2, the author revised the answer list, with AI tools helping to review answers and collect accepted forms.

| Version | Questions | Where | Use it for |
|---|---|---|---|
| **v2.2** | 926 | [`az_eval_v2.2.jsonl`](https://huggingface.co/spaces/nihatgaribli/az-eval-leaderboard/blob/main/az_eval_v2.2.jsonl) in the leaderboard Space | new evaluations; changes listed in [`changes_v2.1.md`](https://huggingface.co/spaces/nihatgaribli/az-eval-leaderboard/blob/main/changes_v2.1.md) and [`changes_v2.2.md`](https://huggingface.co/spaces/nihatgaribli/az-eval-leaderboard/blob/main/changes_v2.2.md) |
| **v2.0.1** | 1,006 | [`data/az_eval_v0.jsonl`](data/az_eval_v0.jsonl), [Hugging Face](https://huggingface.co/datasets/nihatgaribli/az-eval), [Zenodo](https://doi.org/10.5281/zenodo.22695091) | reproducing the results in this repository |

## Quick start

```bash
git clone https://github.com/nihatgaribli/AZ-Eval-benchmark
cd AZ-Eval-benchmark
pip install -r requirements.txt

# run a local model in both languages (add --load-in-4bit on a small GPU)
python -m src.run_eval --model Qwen/Qwen3-1.7B --language az --load-in-4bit
python -m src.run_eval --model Qwen/Qwen3-1.7B --language en --load-in-4bit

# score all saved answers and write the tables
python -m src.analyze
```

This scores with v2.0.1. API models work through any OpenAI-compatible endpoint; the command is in the
[full documentation](docs/RESULTS_v2.0.1.md#reproducing).

## What is in the repository

| Path | Contents |
|---|---|
| [`docs/RESULTS_v2.0.1.md`](docs/RESULTS_v2.0.1.md) | full v2.0.1 results, method, quality checks, limitations and negative results |
| [`data/`](data) | dataset, drafts and rejected items with reasons |
| [`src/`](src) | data collection, review tool, evaluation and scoring |
| [`results/`](results) | raw model answers and generated tables |
| [`paper/`](paper) | an earlier draft of the paper; a revised version is under review |
| [`tests/`](tests) | 855 tests |

Azərbaycanca sənədləşdirmə: [README.az.md](README.az.md)

## Suggest a model or report an error

[Open an issue](https://github.com/nihatgaribli/AZ-Eval-benchmark/issues) with the model name, or with the question ID if a
reference answer looks wrong.

If AZ-Eval is useful to you, a star helps others find it.

## Citation

```bibtex
@misc{garibli2026azeval,
  author = {Garibli, Nihat},
  title  = {AZ-Eval: a parallel Azerbaijani-English benchmark},
  year   = {2026},
  doi    = {10.5281/zenodo.22695091},
  url    = {https://github.com/nihatgaribli/AZ-Eval-benchmark}
}
```

Code is under [MIT](LICENSE), data under [CC BY 4.0](LICENSE-DATA).
