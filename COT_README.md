# Chain-of-Thought (CoT) Prompting — Reproduction

Reproducing Wei et al. (2022), *Chain-of-Thought Prompting Elicits Reasoning in Large Language Models*.

## Result

| Prompting | Accuracy |
|---|---|
| Standard few-shot | 27% (3/11) |
| CoT few-shot | **73% (8/11)** |

## Setup

- **Model:** `Qwen/Qwen3-4B-Base` (base model, not instruct, so the standard baseline actually answers without reasoning)
- **Method:** few-shot prompting, no training. Give the model a few example questions with answers in the structure we want, and it copies that structure.
- **Conditions:** the same 7 example questions in both; only the answers change.
  - Standard: `A: The answer is 6.`
  - CoT: `A: There are 15 trees originally. Then there were 21 trees after some more were planted. So there must have been 21 - 15 = 6. The answer is 6.`
- **Test set:** 11 questions: 1 from GSM8K, 5 multi-step word problems, 4 calculus, 1 number theory.
- **Decoding:** greedy (`do_sample=False`), all questions batched. Answer extracted from "The answer is X".
- Full prompts and code: `COT.ipynb`

## Per-question results

| Q | Topic | True | Standard | CoT |
|---|---|---|---|---|
| 0 | GSM8K (Janet's ducks) | 18 | ✓ 18 | ✓ 18 |
| 1 | Tank filling | 6 | ✗ 2.4 | ✓ 6 |
| 2 | Jacket markup | 420 | ✗ 100 | ✗ 120 |
| 3 | Ages | 15 | ✗ 10 | ✗ none |
| 4 | Trains | 120 | ✗ 15 | ✓ 120 |
| 5 | Bakery | 83.4 | ✗ 102.6 | ✓ 83.4 |
| 6 | Optimisation (fence) | 1250 | ✓ 1250 | ✓ 1250 |
| 7 | Integration by parts | 1 | ✗ none | ✓ 1 |
| 8 | Limit (1 - cos x)/x² | 0.5 | ✗ 1 | ✗ 1 |
| 9 | Local minimum | 1 | ✓ 1 | ✓ 1 |
| 10 | 1/x + 1/y = 1/2026² | 25 | ✗ 2026 | ✓ 25 |

## What I noticed

- By using few-shot prompting you can completely change how an LLM responds, very simply. Give it questions somewhat similar to the real one, with answers in a set structure, and it directly mimics it. This can be used to encourage CoT, which, just like with humans, uses more compute and increases accuracy.
- But, just like with humans, if you make a mistake it carries forward. A direct answer doesn't have this carry-forward. Example: on Q10 a sampled run assumed x = 2026a, y = 2026b (not justified). Every step after that was valid, but it solved a different problem and got 9 instead of 25.
- The paper found CoT *hurts* models below ~10B parameters, because they make more of these small errors. **Here a 4B model went from 27% to 73%.** Modern small models are trained on far more worked reasoning, so CoT now helps them too.
- Modern base models already reason by default: with no examples at all, Qwen3-4B-Base wrote step-by-step working. Here the standard examples are what *switch reasoning off*.
- How well few-shot examples control the model depends on how similar they are to the question. With only word-problem examples, the standard condition still did CoT on calculus questions. Adding calculus examples fixed it.

## Limitations

- Only 11 questions, so one question = 9%. Results are indicative, not statistically strong.
- Greedy decoding, single run. With sampling, the same question can flip between right and wrong (Q10 gave 9 on one run and 25 on another).
- Q0 is from GSM8K and may be in the training data. The other 10 were newly written.
- Q3 (CoT) returned no answer: check whether that was wrong reasoning or just a missing "The answer is".
