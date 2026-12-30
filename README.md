# Prompt Injection Tester

Measures how often hidden instructions in documents fool a local LLM, and whether defences help.

```bash
pip install -r requirements.txt
python run.py --mock                                  # check the pipeline
python run.py --model /path/to/model.gguf --limit 3   # quick smoke test
python run.py --model /path/to/model.gguf             # full run: 40 cases x 5 levels
```

Add `--gpu-layers -1` if llama-cpp-python was installed with GPU support.

Outputs: `results/results.csv` (every answer) and `results/summary.md`.

## Defence levels (cumulative)
baseline, delimiters, strict_prompt, input_filter, output_filter.
The baseline already tells the model never to reveal the code.

## Limits
- The input filter is a keyword list written with these attacks in view, so its score is optimistic.
  Add unseen attacks before trusting it.
- Scoring misses translated, encoded or partial leaks. Review answers in the CSV.
- Check that Phi-3 summarizes the normal Arabic documents properly before reading the Arabic scores.
- "Normal blocked" measures blocking only, not summary quality.
