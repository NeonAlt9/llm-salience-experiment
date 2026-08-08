# Follow-up experiment design

The first SUSLIK series is exploratory. A stronger second series should be designed **before looking at any new responses**.

## 1. Establish a noise floor

For every system, repeat an absolutely identical stimulus across many independent sessions.

Suggested starting point: **20–30 repetitions per system**.

This estimates natural within-system variability before order or wording is manipulated.

## 2. Redesign the item set

Create a smaller or cleaner set of dimensions with reduced conceptual overlap.

In particular:

- separate state from memory only if the distinction is operationally explicit;
- avoid giving one conceptual family several near-synonymous slots;
- rewrite item #7 or change the selection criterion so that no candidate is nearly implied by the definition of “fundamental.”

## 3. Validate rephrasings independently

Prepare multiple versions of each item before data collection. Have independent human raters or a separate validation procedure assess whether versions preserve:

- intended meaning;
- breadth;
- abstraction level;
- normative strength;
- specificity.

## 4. Cross wording and order

Use a factorial design rather than sequential blocks.

At minimum, include conditions corresponding to:

| Wording | Order |
|---|---|
| fixed | fixed |
| fixed | permuted |
| rephrased | fixed |
| rephrased | permuted |

Randomize condition order across independent sessions.

This allows wording effects, order effects, interactions, and residual variability to be estimated separately.

## 5. Pre-register the analysis

Before the first response, define:

- number of repetitions;
- exclusion rules;
- item families;
- stopping criterion;
- primary metrics;
- treatment of ranks;
- comparison procedure.

Useful descriptive metrics include:

- per-item selection frequency;
- mean / median selected rank;
- Jaccard similarity between top-5 sets;
- rank correlation where applicable;
- within-system vs between-system variability.

The original responses are ordered top-5 lists, so future analysis should preserve rank information instead of reducing everything to selected/not-selected counts.

## 6. Record deployment metadata

Where available, record:

- exact model/version label;
- date/time;
- interface or API;
- temperature;
- top-p;
- seed;
- reasoning mode;
- any visible system/developer configuration.

For proprietary consumer systems, hidden provider behavior will remain a limitation and should be treated as part of the tested deployment.

## Target claim

A successful follow-up should be able to test a narrower claim:

> Under controlled wording, order, and repeated-generation conditions, do user-facing AI systems show reproducible differences in the distribution and ranking of selected architectural dimensions?

That claim is deliberately about observable behavior, not consciousness, personality, architectural introspection, or model “desires.”
