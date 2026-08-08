# SUSLIK 🗿

**An exploratory experiment on architectural-choice stability across five AI systems.**

> We started by asking why different LLMs kept returning to memory, persistent state, adaptive computation, and environment interaction. We ended up asking a more useful question: **how much of an observed model “profile” belongs to the system, and how much belongs to the test used to measure it?**

## Experiment

Five user-facing AI systems were tested:

- GPT-5.6 Sol
- Claude
- Gemini
- DeepSeek
- Yandex Alice

Each system was asked to select **5 of 20** architectural dimensions of an abstract general-purpose information-processing system. The criterion was intended to target dimensions that change the set of computational behaviors available in principle, rather than merely speed, cost, or convenience.

The study used **10 rounds**. Early rounds primarily permuted item order. The final three rounds also rephrased the items while attempting to preserve their intended meaning. Each run used a new session.

One early Sol result was excluded because that session had already seen discussion of other models' answers. The clean dataset therefore contains 10 observations for Claude, Gemini, DeepSeek, and Alice, and 9 for Sol.

## Headline observations

| System | Most frequently selected dimensions |
|---|---|
| Claude | basic operations **10/10**; variable computation **9/10**; learning-dependent rule change **8/10**; persistent state **7/10** |
| Gemini | internal representations **10/10**; basic operations **9/10**; relational encoding **9/10** |
| DeepSeek | basic operations **9/10**; learning-dependent rule change **8/10**; environment interaction **6/10** |
| Yandex Alice | basic operations **10/10**; internal representations **10/10**; temporal organization **7/10**; environment interaction **7/10** |
| GPT-5.6 Sol | basic operations **9/9**; persistent state **8/9**; learning-dependent rule change **7/9**; compositionality **7/9** |

Item **#7 — the set of basic computational operations** — appeared in **47 of 49 clean observations**. However, this is also a major methodological warning: the selection criterion itself may semantically privilege this item. The strongest-looking result may therefore be partly produced by the measuring instrument.

## What this does *not* show

This experiment is **not** a consciousness test, personality test, architectural introspection test, or evidence that models “want” particular capabilities.

The results describe observed choices made by complete user-facing systems under this protocol. Differences may reflect training, post-training, hidden system instructions, decoding settings, service routing, model architecture, or combinations of these factors.

## Major limitations

- No repeated baseline using an absolutely identical stimulus, so natural within-system variability is unknown.
- Item #7 is likely semantically advantaged by the definition of “fundamental.”
- Several of the 20 dimensions overlap conceptually (for example persistent state, long-term memory, and working memory).
- Choosing exactly 5 of 20 makes selections dependent rather than independent measurements.
- Order and wording were not crossed in a full factorial design; later rounds changed both.
- Rephrasings were treated as semantically equivalent without independent validation.
- Commercial systems expose different hidden prompts and decoding configurations.
- Some original sessions were deleted after their selected IDs had been recorded, so not every observation retains a complete raw chat log.

## Repository structure

- [`article-ru.md`](article-ru.md) — Russian-language article / experiment narrative
- [`data/results.md`](data/results.md) — recorded run-level results currently recoverable from the experiment log
- [`methodology/items.md`](methodology/items.md) — the 20 architectural dimensions and interpretation notes
- [`methodology/next-experiment.md`](methodology/next-experiment.md) — a stronger follow-up design based on the failure modes found here

## Status

**Exploratory / hypothesis-generating.** The first series is complete. Its main value is not proving five stable model profiles, but identifying candidate differences and exposing weaknesses in the measurement protocol that a second experiment can control explicitly.

---

**SUSLIK** is the project's informal codename. The ground squirrel survived the experiment. The phototrap is under investigation. 🗿
