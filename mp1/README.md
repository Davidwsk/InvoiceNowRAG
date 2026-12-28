# MP1: Prompt Lab

Compares four prompt strategies (zero-shot, few-shot, structured and chain-of-thought) on one task: extracting `company`, `role` and `years_experience_required` from job posting snippets.

Each strategy runs on the same 10 snippets with `gpt-4o-mini`, and is scored on accuracy, parse rate, an LLM judge (`gpt-4o`), cost and latency. **Few-shot scored best on accuracy (2.9 out of 3).** See [mp1_writeup.md](mp1_writeup.md) for the full results and discussion.

## Files

| File | Purpose |
|---|---|
| [mp1_prompt_lab.ipynb](mp1_prompt_lab.ipynb) | Prompts, batch runner, scoring and comparison table |
| [mp1_writeup.md](mp1_writeup.md) | Results and reflection |
| [requirements.txt](requirements.txt) | Python dependencies |
| [README.md](README.md) | this file |

## Running the project

You need Python (the saved run used 3.14), VS Code with the Python and Jupyter extensions, and an OpenAI API key with access to `gpt-4o-mini` and `gpt-4o`.

1. From the **repo root**, create a virtual environment and install the dependencies:

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   pip install -r mp1/requirements.txt
   ```

   On macOS or Linux, activate with `source .venv/bin/activate`.

2. Copy `.env.example` to `.env` in the repo root and fill in your values:

   ```
   OPENAI_API_KEY=your-key
   OPENAI_BASE_URL=https://api.openai.com/v1
   ```

   Change `OPENAI_BASE_URL` only if you use a different OpenAI-compatible endpoint. `.env` is gitignored; do not commit it.

3. Open the **repo root** folder in VS Code, so that it picks up `.env`. Then open `mp1/mp1_prompt_lab.ipynb`, select the `.venv` kernel and choose **Run All**.

A full run makes 80 API calls: 40 extractions and 40 judge calls. The comparison table appears at the end of Step 5. The writeup is not updated automatically, so copy new figures across if you rerun.

### Troubleshooting

| Problem | Fix |
|---|---|
| `Set OPENAI_API_KEY first` | Check that `.env` is in the repo root and that VS Code has that folder open, then restart the kernel. |
| `FileNotFoundError` for a file in `data` | The notebook must run with `mp1/` as its working directory. Otherwise, change `DATA_DIR` in Step 1. |
| Rate limit error (429) | All calls are sent in parallel. Wait and rerun, or use a key with a higher limit. |

## Interpreting the results

| Column | Meaning | Better |
|---|---|---|
| Accuracy (mean of 3) | Average number of fields, out of 3, that match the golden set. Text must match exactly, ignoring case and surrounding spaces. A failed parse scores 0. | Higher |
| Parse rate | Share of responses containing valid JSON with all three fields in the expected types | Higher |
| Judge score | Average 1–4 rating from `gpt-4o`, where 4 means all fields are correct | Higher |
| Total cost ($) | Extraction cost for all 10 snippets. Judge calls are not included. | Lower |
| Latency p50 (s) | Median response time per extraction call | Lower |

### Results from the saved run

| Strategy | Accuracy (mean of 3) | Parse rate | Judge score | Total cost ($) | Latency p50 (s) |
|---|---|---|---|---|---|
| cot | 2.7 | 1.0 | 3.9 | 0.001143 | 3.381 |
| **few_shot** | **2.9** | **1.0** | **3.9** | 0.000463 | **1.888** |
| structured | 2.4 | 0.9 | 3.6 | **0.000323** | 1.965 |
| zero_shot | 2.7 | **1.0** | **3.9** | 0.000362 | 1.953 |

### What to keep in mind

- **Small gaps mean little.** There are only 10 snippets, so one wrong field moves accuracy by 0.1.
- **Few-shot's lead comes from punctuation.** The other three strategies returned "Northwind Ltd." and "Wonka Confectionery Ltd." with a trailing full stop, which the exact match counts as wrong. That accounts for the whole 0.2 gap to zero-shot and CoT.
- **2.9 is the highest accuracy possible.** Snippet `j10` states no years of experience, so its expected value is `null`, but the notebook only accepts an integer. No answer can earn that point.
- **Structured is scored too harshly.** Its one parse failure was on `j10`, where it correctly returned `null`. The other strategies returned `0`, which is wrong but parses. If `null` were accepted, structured would score 2.7 with a parse rate of 1.0.
- **Reruns will vary.** Latency depends on network and API load, and model output can change slightly even at temperature 0.
