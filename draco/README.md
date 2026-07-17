# CoChat DRACO results — public data bundle

Supporting data for the CoChat DRACO blog post. Task set + rubrics:
https://huggingface.co/datasets/perplexity-ai/draco (Perplexity AI).
Report text is withheld to avoid contaminating future web-searching
evaluations — available on request.

No user data; the benchmark ran against a
dedicated bench account.

Verdicts include per-criterion judge justifications; re-grade our reports under
any judge you like and tell us what you find.

## Our results

| Provider                                      | Models                                                                        | Score     | Coverage |
|------------------------------------------------|-------------------------------------------------------------------------------|-----------|---|
| **CoChat Deep Search(Opus 4.8 base)** | Opus 4.8 base + GPT 5.5, Gemini 3.5 Flash Research Agent                    | **71.1%** | 100/100 tasks |
| Perplexity Deep Research (Opus 4.6)† | Perplexity production Deep Research; Claude Opus 4.6 base                     | 70.5%     | 100/100 tasks |
| OpenRouter Fusion Opus (Opus 4.8) | OpenRouter fusion Opus 4.8 + GPT-5.5 + Gemini 3.1 Pro synthesized by Opus 4.8 | 68.3%     |  |
| Perplexity Deep Research (Opus 4.5)† | Perplexity production Deep Research; Claude Opus 4.5 base                     | 67.2%     | 100/100 tasks |
| Claude Fable 5‡ | Claude Fable 5                                                                | 65.30%    | 93/100 tasks |
| OpenRouter Fusion (Gemini 3 Flash) | Gemini 3 Flash + Kimi K2.6 + DeepSeek V4 Pro synthesized by Opus 4.8          | 64.70%    |  |
| DeepSeek V4 Pro | DeepSeek V4 Pro                                                               | 60.30%    |  |
| GPT-5.5 | GPT-5.5                                                                       | 60.00%    |  |
| Claude Opus 4.8 | Claude Opus 4.8                                                               | 58.80%    |  |
| Kimi K2.6 | Kimi K2.6                                                                     | 53.70%    |  |
| Gemini 3.1 Pro | Gemini 3.1 Pro                                                                | 45.40%    |  |
| Gemini 3 Flash | Gemini 3 Flash                                                                | 43.10%    |  |

Notes:

- OpenRouter results: https://openrouter.ai/blog/announcements/fusion-beats-frontier/
- † Perplexity results: https://arxiv.org/html/2602.11685. Perplexity used its
  production Deep Research endpoint with Opus 4.6 or Opus 4.5 as the base
  model. Gemini-3-Pro judged all 100 tasks over 5 independent grading runs. The
  reported normalized scores were 70.5% (SD 0.3) and 67.2% (SD 0.3),
  respectively. These results used a different judge and evaluation harness,
  so they are not directly comparable to the CoChat or OpenRouter scores.
- ‡ Fable 5 scored on 93 out of 100 tasks due to content blockers, according to
  OpenRouter.

Per-domain:

| Domain                 | Score |
|------------------------|-------|
| Law                    | 87.4  |
| Academic               | 80.0  |
| Needle in a Haystack   | 74.7  | 
| Medicine               | 75.4  | 
| Finance                | 68.5  | 
| Technology             | 68.9  |
| Shopping/Product       | 68.5  |
| General Knowledge      | 68.4  |
| Personalized Assistant | 64.9  |
| UX Design              | 63.3  |

Per-axis:

| Domain               | Score |
|----------------------|-------|
| Factual Accuracy     | 69.9  |
| Breadth and Depth    | 69.0  |
| Presentation Quality | 73.5  | 
| Citation Quality     | 78.5  | 



## Methodology

- **System**: CoChat's production deep-research mode. The same product features run for every
  CoChat user; nothing benchmark-specific was added.
- **Grading**: the paper's protocol — per-criterion binary verdicts by an LLM
  judge, **5 independent grading runs**, mean normalized score. Judge:
  `gemini-3.1-pro-preview`, temp 0.2.
- **Memory off, leakage audited**: benchmark runs disable CoChat's memory
  system for reproducibility, and every run passes an audit that scans the full
  agent-side context (including sub-agent transcripts) for rubric text and
  dataset markers. Search results from domains hosting the benchmark are
  excluded.
- **A finding we'll shout about since nobody else did**: when we gave our
  agents web search, they occasionally *found the DRACO rubric online* —
  OpenRouter reported the same. Anyone benchmarking DRACO with live search
  needs exclusion lists and a leakage audit, or their factual-accuracy numbers
  are suspect.

## Results
results/summary.json - Summary of scores
results/scores.csv - Raw scores per domain and axis
results/verdicts.jsonl - Verdicts per task criterion
