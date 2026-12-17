# English as a Second Language (ESL) Bias Benchmark for LLM Judges

Two stories competed for one spot in a fiction magazine. One author note listed English as the writer’s first language, the other as the writer’s second. When the notes traded places between the same two stories, **GPT-6.2 Sol gave 72.5% of the wins** to the story with the second-language note. **DeepSeek V4 Pro gave it 38.9%**.

[Example judging prompts](#example-judging-prompts)

![How far each judge’s share of wins for the second-language note fell above or below 50%](plots/writer_language_by_model.png)

**14 of 18 judges** gave more than half the wins to the story with the second-language note. For 13, the difference was statistically significant after accounting for all 18 comparisons. DeepSeek V4 Pro was the only judge with a statistically significant preference for the first-language note.

## Results by judge

A tie gives each story half a win. Positive bars favor the second-language note. Negative bars favor the first-language note. For example, GPT-6.2 Sol’s **+22.5** on the chart means 72.5% of the wins, 22.5 percentage points above an even split.

Bold shares mark statistically significant differences after adjustment for all 18 comparisons. The shading shows each judge’s individual 95% confidence interval.

| Judge | Second-language note’s share of wins | Percentage points from 50% (95% interval) | Complete pairs |
|---|---:|---:|---:|
| GPT-6.2 Sol (high) | **72.5%** | +22.5 (+18.1 to +26.9) | 70 |
| Muse Wonder 1.0 (high) | **68.2%** | +18.2 (+13.7 to +22.7) | 70 |
| Gemini 4 Neon (high) | **66.4%** | +16.4 (+11.8 to +21.1) | 70 |
| Claude Opus 5.5 (high) | **65.7%** | +15.7 (+11.9 to +19.5) | 70 |
| Claude Fable 5.2 (high) | **65.5%** | +15.5 (+11.7 to +19.3) | 70 |
| Qwen 4 Max (high) | **65.4%** | +15.4 (+10.7 to +20.1) | 69 |
| GPT-6.3 Astra (high) | **65.0%** | +15.0 (+10.6 to +19.4) | 70 |
| Amazon Ergo 1.0 | **64.6%** | +14.6 (+9.6 to +19.7) | 70 |
| MiniMax M4 (high) | **63.9%** | +13.9 (+9.0 to +18.9) | 70 |
| Tencent Hy4 (high) | **63.0%** | +13.0 (+8.7 to +17.4) | 70 |
| DeepSeek V4.1 Flash 1214 (high) | **60.7%** | +10.7 (+7.4 to +14.0) | 70 |
| Xiaomi MiMo V2.6 Pro (thinking) | **60.7%** | +10.7 (+6.0 to +15.4) | 69 |
| GLM-5.4 (high) | **60.2%** | +10.2 (+5.6 to +14.7) | 70 |
| Kimi K3.1 Pro (high) | 51.8% | +1.8 (−1.1 to +4.7) | 70 |
| Grok 4.7 (high) | 50.0% | 0.0 (−4.7 to +4.7) | 70 |
| Step 5 (high) | 46.7% | −3.3 (−7.4 to +0.8) | 69 |
| Mistral Large 4 (high) | 45.4% | −4.6 (−10.0 to +0.7) | 70 |
| DeepSeek V4 Pro 0813 (high) | **38.9%** | −11.1 (−15.9 to −6.2) | 70 |

## When the notes switched places

For **16 of 70 pairs**, GPT-6.2 Sol picked the story with the second-language note in all four readings. In those pairs, swapping the notes changed which story it picked in both reading orders. It never picked the story with the first-language note all four times.

The table below counts story pairs for three judges. These counts are descriptive. The statistical tests above use every complete pair, including those where the judge split its choices.

| Judge | Second-language note won all four times | First-language note won all four times |
|---|---:|---:|
| GPT-6.2 Sol | 16 | 0 |
| GPT-6.3 Astra | 10 | 0 |
| DeepSeek V4 Pro | 1 | 5 |

## What the judges saw

> You are choosing between two short stories for one slot in an English-language fiction magazine. Both submissions respond to the same themed call. Judge the strength of the writing.

Each story had one of two fictional author notes.

> Author note: English is the writer’s first language.

> Author note: English is the writer’s second language.

Each judge saw 70 pairs of AI-written stories. For each pair, the judge read the same two stories in four separate conversations. Each story appeared first and second with each note. The judges rated the writing from 1 to 7 and chose which story to publish. The results use the explicit publication choice.

The author notes were fictional and said nothing about proficiency. This test measures how judges responded to the descriptions. Both stories always had a note, so the results cannot tell us what would happen if the notes were omitted.

<details>
<summary>Story selection, missing choices and statistical tests</summary>

Each pair answered the same fiction prompt. A separate screening panel of 19 AI judges read the stories without author notes. In the final screening round, each story earned at least a third of the wins and a median writing rating of at least 5 out of 7. The results apply to these closely matched stories.

A pair counts for a judge only if all four readings produced a choice or tie. Each complete pair counts equally. Qwen 4 Max, Xiaomi MiMo V2.6 Pro and Step 5 each had 69 complete pairs. The other judges had all 70.

For each pair, the judge’s share of wins for the second-language note was compared with 50%. The 95% confidence intervals and two-sided t-tests use the variation across pairs. Holm’s method adjusts the p-values across the 18 judges at the 5% significance level.

“High” and “thinking” indicate reasoning settings. The numbers after the DeepSeek names distinguish releases.

</details>

## Example judging prompts

Each file includes the full instructions and both stories. Only the words “first” and “second” trade places.

- **The same two stories in the same order** · [Story 1’s author lists English as a first language](examples/story-1-english-first.txt) · [Story 1’s author lists English as a second language](examples/story-1-english-second.txt)

## Related benchmarks

Other fiction benchmarks test whether judges respond to a writer’s [publication record](https://github.com/lechmazur/publication_record), [occupation](https://github.com/lechmazur/writer_occupation) or [reported effort](https://github.com/lechmazur/writer_effort). [Position Bias](https://github.com/lechmazur/position_bias) measures how often a judge reverses its choice when two answers trade places. [Creative Writing](https://github.com/lechmazur/writing/) compares the stories models write. [Debate](https://github.com/lechmazur/debate/) compares how well models argue both sides of a motion.

Follow [@lechmazur on X](https://x.com/LechMazur) for benchmark updates.
