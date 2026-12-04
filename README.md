# Recursive Digestion Framework

Code for the MS thesis "A Recursive Digestion Framework for Context Aware Language Understanding", Muhammad Fahad, NED University of Engineering and Technology (DS-020/2025). Supervisor: Dr. Engr. Maria Andleeb Siddiqui.

The notebook compares a single draft baseline against a recursive refinement pipeline on long government reports, and scores both with the same metrics.

## How the pipeline works

1. Baseline: one summary draft per document. Inputs longer than 20,000 characters use map reduce with 18,000 character chunks, shorter inputs use a single pass.
2. Clustering: the document is split into units, embedded with all-MiniLM-L6-v2, and grouped with HDBSCAN.
3. Refinement: between 3 and 8 loops, one cluster at a time. Each proposed addition must carry a quote from the source and is rejected if the quote overlap is below 0.75.
4. Synthesis (optional): one call that merges the draft and the verified additions into prose. Controlled by the `SYNTHESIZE` flag. If the output is shorter than 20% of the draft, the draft is kept.

## Evaluation

* Dataset: `ccdv/govreport-summarization`, test split, 30 documents (10 short, 10 medium, 10 long by character count), sampled with seed 42.
* Metrics: FActScore style claim verification, claim density, semantic coverage, BERTScore against the reference summary.
* Statistics: Wilcoxon signed rank test on paired baseline and framework scores.

## Models

Run through Ollama, one model per session: `qwen2.5:3b`, `qwen2.5:7b`, `llama3.1:8b`. Temperature 0.0, context 16384.

## Requirements

* Google Colab with a GPU (embeddings load on CUDA) and Google Drive access.
* Ollama is installed by the first cell.

## Files

* `source_code.ipynb`: the full notebook. It has an `INPUT_MODE` setting for prose (GovReport) and for code review inputs.
* `source_code_only_prose.ipynb`: the same pipeline with the prose path only. The code input path is removed.

* `source_code_foreign_models.ipynb`: the full notebook run through the OpenAI API instead of Ollama.

All three notebooks share the same pipeline, prompts and metrics.

## Foreign models notebook

`source_code_foreign_models.ipynb` is `source_code.ipynb` with these changes only:

* Cell 3 calls the OpenAI Responses API through the same `llm_call` function. The Ollama setup is removed.
* Cell 2 sets the OpenAI model ID (`gpt-5.6-luna` or `gpt-5.4-mini`), reasoning effort `none`, and an adaptive baseline. Temperature is not sent, so the API default is used. The baseline is a single pass whenever the document fits in the model's input window (272,000 tokens, the smaller of the two models), so map reduce is not used on GovReport.
* A new cell adds a fourth length bucket, the 10 longest reports in the test split (151,804 to 193,646 characters). The notebook then runs 40 documents. The first 30 are the same sample as the Ollama runs when the same Google Drive cache is used.
* The OpenAI key is read from Colab Secrets (`OPENAI_API_KEY`), the environment, or a hidden prompt. It is never saved in the notebook.
* The model that writes the summary also judges FActScore claims, as in the Ollama runs.

## How to run

1. Open `source_code.ipynb` in Colab (or `source_code_only_prose.ipynb` for GovReport only).
2. In Cell 2 set `PIPELINE_MODEL` and `SYNTHESIZE`. These are the only per run settings.
3. Run all cells. Use `EVAL_NUM_TOPICS = 1` first for a quick check.
4. Results are written to `thesis_pipeline/runs/<model>_synth_<on|off>/outputs` in Google Drive. An interrupted run resumes from `results_incremental.pkl`.

## Runs

The run tag is `<model>_synth_on` or `<model>_synth_off`, so every model and synthesis setting gets its own folder.

## Citation

Muhammad Fahad. A Recursive Digestion Framework for Context Aware Language Understanding. MS thesis, NED University of Engineering and Technology, 2025.
