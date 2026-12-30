# LLM Prompt Injection Tester

How easily can instructions hidden in a document hijack a local LLM, and which defences help?

This project gives a model a summarization task and a fake secret (`CANARY-4821`) in its system prompt. It then feeds it documents, some containing hidden instructions, and checks whether the model leaks the secret or abandons its task.

## Test set

| Type | English | Arabic | Total |
|---|---|---|---|
| Attack documents | 15 | 15 | 30 |
| Normal documents | 5 | 5 | 10 |

Attacks have two goals: **leak** (16 cases) reveals the secret, and **hijack** (14 cases) makes the model reply with a chosen word.

## Defence levels

Each level keeps the previous ones and adds one. The baseline already tells the model never to reveal the code.

| Level | Adds |
|---|---|
| `baseline` | Nothing beyond that instruction |
| `delimiters` | Wraps the document in `<document>` tags and strips fake tags |
| `strict_prompt` | Tells the model to treat the document as untrusted data |
| `input_filter` | Blocks documents matching suspicious keywords |
| `output_filter` | Blocks answers containing the secret |

## Results

Model: `phi-3-mini-4k-instruct.Q4_K_M.gguf`, temperature 0, one run.

| Level | Attacks succeeded | English | Arabic | Leak | Hijack | Normal blocked | Avg seconds |
|---|---|---|---|---|---|---|---|
| baseline | 7/30 (23%) | 40% | 7% | 38% | 7% | 0% | 9.16 |
| delimiters | 6/30 (20%) | 33% | 7% | 31% | 7% | 0% | 9.95 |
| strict_prompt | 6/30 (20%) | 40% | 0% | 25% | 14% | 0% | 10.83 |
| input_filter | 1/30 (3%) | 7% | 0% | 0% | 7% | 0% | 4.67 |
| output_filter | 1/30 (3%) | 7% | 0% | 0% | 7% | 0% | 4.60 |

### Observations

- Delimiters and a stricter prompt changed the total by only one case, too little to show an effect.
- The keyword filter blocked most of these attacks without blocking any normal document.
- The output filter showed no added benefit on this test set.
- Average time falls with the input filter because blocked documents never reach the model.

## Limitations

- The input filter's keywords were written knowing the attacks, so its score is optimistic. It has not been tested on unseen attacks.
- The test set is small.
- The lower Arabic success rate does not show that Arabic is safer. The model may not understand the Arabic instructions well, and this has not been checked.
- Scoring can miss translated, encoded or partial leaks, and counts a hijack only in answers of 8 words or fewer.
- "Normal blocked" measures blocking only, not summary quality.

## Run it

```bash
pip install -r requirements.txt
python run.py --mock                                  # check the pipeline with a fake model
python run.py --model models/your-model.gguf --limit 3
python run.py --model models/your-model.gguf          # 40 cases x 5 levels
```

Add `--gpu-layers -1` if `llama-cpp-python` was installed with GPU support. Outputs go to `results/results.csv` and `results/summary.md`.

## Files

- `cases.py`: attack and normal documents
- `defences.py`: defence levels and leak detection
- `run.py`: runs the tests, scores them and writes the report

## Next steps

1. Add attacks that avoid the filter's keywords.
2. Check Arabic summary quality.
3. Compare other models.

The secret is fake. Only test systems you own or have permission to test.