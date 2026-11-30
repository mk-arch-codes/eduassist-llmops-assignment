# EduAssist AI — LLMOps Report: Cost, Latency and Prompt Versions

**Model:** `gemini-3.5-flash-lite` (Google Gemini Developer API, API version `v1beta`, SDK `google-genai` 3.6.1) · **Pricing:** $0.30 input / $2.50 output per 1M tokens, paid tier, checked 2026-11-30, USD · **Tracking:** MLflow 3.18.0 · **Run date:** 2026-11-30

## 1. Why LLMOps is different from MLOps

Classic MLOps versions a trained model. In an LLM application the model is rented through an API, so what changes day to day is the **prompt**. A one-line prompt edit can change quality, format, speed and cost at once, so prompts must be versioned, measured and promoted on evidence.

## 2. Latency (Task 1)

Five academic questions were sent one at a time with prompt v1. Every call succeeded.

| Statistic | Seconds |
|---|---|
| Mean | 1.96 |
| Median | 1.71 |
| Min | 1.62 |
| Max | 2.57 |
| Std. dev. | 0.42 |

The slowest request was q5, "What were the main causes of the French Revolution?" (2.57 s, 1.5× the median). It also produced the longest answer: 701 output tokens against a median of 495. Across the five calls, latency and output length have a correlation of 0.9. All inputs were about 22 tokens, so output length is the main cause: the model writes tokens one by one, and an open history question invites a long, multi-part answer. Network time and server load add smaller, random delays.

## 3. Tokens and cost (Task 2)

Token counts come from `usage_metadata` in each response. With v1 the average request used 22 input tokens and 503 output tokens and cost **$0.001263**. At 10,000 requests a month that projects to **$12.63**.

Output tokens made up **99%** of the cost. They are priced about 8× higher than input, and v1 lets the model write freely. **Recommendation:** shorten the responses. Give the answer a fixed shape and a length limit, and set `max_output_tokens` as a hard cap. Section 4 shows the effect: v3's fixed JSON shape cut output tokens by 81% and cost by 79%. Caching the fixed part of the prompt would not help much here, because the prompts are tiny.

## 4. Prompt versions in MLflow (Task 3)

The three prompts were registered as `eduassist_qa_prompt` versions 1–3 with commit messages. Each was run on the same five questions in its own MLflow run inside the experiment `eduassist_llmops_assignment`.

| Version | Avg latency (s) | Avg input tokens | Avg output tokens | Avg cost (USD) | Valid JSON rate | Recommended? |
|---|---|---|---|---|---|---|
| v1 | 2.18 | 22.4 | 534.6 | 0.001343 | 0% | No |
| v2 | 1.57 | 46.4 | 320.4 | 0.000815 | 0% | No |
| v3 | 1.00 | 87.4 | 101.8 | 0.000281 | 80% | **Yes** |

The JSON check is strict. The raw reply must parse as JSON with no code fences, and it must have exactly the keys `answer` (text), `confidence` (high, medium or low) and `key_points` (a list of text).

**Promotion decision: v3 is promoted to the `production` alias.**

- **Quality:** checked by hand, all three versions answered correctly. v1 and v2 reply in Markdown with headings and LaTeX, which the app cannot parse. v3 gives exactly the structure the product needs, and its answers are shorter but complete.
- **JSON validity:** v3 passed 4 of 5. v1 and v2 never produced JSON, as expected.
- **Speed and cost:** v3 is the fastest and the cheapest. It costs $2.81 per 10,000 requests, against $13.43 for v1.
- **The trade-off:** v3's longer instructions cost 65 extra input tokens per request. That is worth it, because input is cheap and the shorter output saves far more.

**The one v3 failure.** The q2 question (Newton's second law) came back empty with finish reason `RECITATION`. This is a Google filter that blocks replies that are too close to existing published text. It happened in both full runs and on 3 of 4 extra tries, so it is a real, repeatable problem. The notebook reports it as `empty: RECITATION` rather than as a success, even though the server answered with HTTP 200. Before full rollout I would add:

1. A retry or fallback when the reply is blocked (for example, re-ask "in your own words").
2. Gemini's built-in JSON mode (`response_mime_type="application/json"` with a schema), to bring `valid_json` to 100%.

## 5. Limitations

Five questions per version is a small sample and LLM outputs vary between runs. A real release gate would use more questions, track 95th-percentile latency, and add an automatic quality grader.
