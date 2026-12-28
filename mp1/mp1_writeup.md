# Prompt Strategy Comparison

| Strategy | Accuracy (mean of 3) | Parse rate | Judge score | Total cost ($) | Latency p50 (s) |
|---|---|---|---|---|---|
| cot | 2.7 | 1.0 | 3.9 | 0.001143 | 3.381 |
| **few_shot** | **2.9** | **1.0** | **3.9** | 0.000463 | **1.888** |
| structured | 2.4 | 0.9 | 3.6 | **0.000323** | 1.965 |
| zero_shot | 2.7 | **1.0** | **3.9** | 0.000362 | 1.953 |

## 1. Which strategy won, and on what dimension?

**Few-shot was the overall winner.**

- **Accuracy:** few-shot was highest, at 2.9 out of 3 fields.
- **Latency:** few-shot had the lowest median (1.89 s), though its lead over zero-shot (1.95 s) is negligible.
- **Parse rate and judge score:** few-shot, zero-shot and CoT tied at 1.0 and 3.9.
- **Cost:** structured was cheapest ($0.000323) but weakest on accuracy, parse rate and judge score.

Few-shot cost about 28% more than zero-shot ($0.000463 vs $0.000362), a small price for the best accuracy.

## 2. What surprised you?

- **Structured did worst on quality**, despite having a persona and an explicit schema. Its 0.9 parse rate may explain much of this: if failed parses score 0, accuracy on the parsed responses is about 2.4 / 0.9 ≈ 2.7, the same as zero-shot.
- **CoT didn't justify its cost.** It cost about 3.2x as much as zero-shot and took about 1.7x as long, but accuracy was the same (2.7). Its reasoning adds output tokens without helping on a simple extraction task.

## 3. Which strategy would you reach for first in your capstone domain?

I would start with **few-shot**. My capstone answers questions over the Singapore Peppol guides, where several specifications overlap (e.g. Ordering, Advanced Ordering and Order Agreement), so worked examples can show the model how to name the right document, cite the section or rule it used, and say when the answer isn't in the corpus. Few-shot also had the best accuracy here (2.9 / 3) for about 28% more cost than zero-shot, a worthwhile trade because a wrong answer about a mandatory field or code could lead to a rejected invoice.

## 4. What would you try next with another day?

1. **Inspect the failures:** read the structured prompt's failed responses, then rerun it with the API's JSON schema output mode.
2. **Add more and harder snippets:** include cases such as "3–5 years", "senior level" or no stated experience, because a 0.2 accuracy gap on a small test set could be noise.
3. **Try a hybrid prompt:** combine few-shot examples with the structured prompt.
4. **Compare a second model:** measure accuracy per dollar.