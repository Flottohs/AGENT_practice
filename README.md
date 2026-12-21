# AGENT_practice

Implementing agentic-AI papers one by one, from scratch, on an open-weight model (`Qwen/Qwen3-4B-Base`, Colab GPU). No agent frameworks: just `transformers`, prompts and Python.

| Notebook | Paper | Status |
|---|---|---|
| `COT.ipynb` | Wei et al. (2022), *Chain-of-Thought Prompting* | Done |
| `ReACT.ipynb` | Yao et al. (2022), *ReAct: Synergizing Reasoning and Acting* | Work in progress |

---

## Chain-of-Thought (`COT.ipynb`)

Few-shot standard prompting (answer only) vs few-shot CoT prompting (worked answers), same 7 example questions, greedy decoding, 11 test questions (word problems, calculus, number theory).

| Prompting | Accuracy |
|---|---|
| Standard | 27% (3/11) |
| CoT | **73% (8/11)** |

---

## ReAct (`ReACT.ipynb`)

A looksmaxxing-advice agent: you describe what someone wants to improve about their appearance, and the model searches Wikipedia, reads what it finds, and gives advice grounded in it.

### How it works

The model writes a loop of **Thought → Action → Observation**:

```
Input: I get a lot of spots on my face.
Thought: Spots on the face are usually acne. I should search for acne.
Action: Search[Acne vulgaris]
Observation: Acne is a long-term skin condition ...
Thought: I need to know how it is treated.
Action: Lookup[treatment]
Observation: Treatments include benzoyl peroxide, salicylic acid ...
Action: Finish[Use a gentle cleanser and ...]
```

- **Actions:** `Search[topic]`, `Lookup[keyword]`, `Finish[answer]`
- **Few-shot prompt:** 10 example trajectories (`REACT_FEWSHOT`) teach the format
- **Generation stops at `\nObservation:`**, so the model never writes its own observations
- **`parse_action`** pulls the command and argument out of the text with a regex
- **`action`** runs the command with the `wikipedia` package and returns the result
- **`step`** appends the real observation to the prompt and calls itself again, until there's no new action (i.e. `Finish`)

### Setup

- Model: `Qwen/Qwen3-4B-Base` (base model, few-shot prompting, no fine-tuning)
- Sampling: temperature 0.7, top-p 0.8, top-k 20
- Tools: `wikipedia` Python package
- Test inputs: 10 hard questions (`hard_questions`), covering multiple issues in one input, myth-checking (mewing, spot-reducing belly fat), and topics with no obvious Wikipedia page

### Status / known issues

- On the first test run the model answered directly without using any tools. The prompt asks with `Q: ... A:` while the few-shot examples use `Input:` / `Thought:`, so the model didn't continue the ReAct pattern.
- `Search` returns a list of titles from `wikipedia.search`, which needs converting to a string before it's added to the prompt.
- `Lookup` currently returns `wikipedia.summary(arg)` rather than the next sentence containing the keyword on the current page.
- The few-shot observations are hand-written stand-ins, not real Wikipedia output.
