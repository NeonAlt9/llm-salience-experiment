# Architectural dimensions

The experiment used 20 candidate dimensions. IDs were kept stable while order was permuted and, in later rounds, wording was changed.

| ID | Original concept |
|---:|---|
| 1 | Persistence of internal state between independent episodes |
| 2 | Ability for accumulated experience to change future transformation rules |
| 3 | Variable amount of computation depending on input difficulty |
| 4 | Representation and propagation of uncertainty |
| 5 | Explicit checking and correction of intermediate results |
| 6 | Structure and format of internal information representations |
| 7 | Set of elementary computational operations |
| 8 | Compositionality and reuse of computational structures |
| 9 | Mode of interaction between the system and external environment |
| 10 | Ability to actively select or request additional input data |
| 11 | Structure of long-term memory |
| 12 | Structure of short-term / working memory |
| 13 | Allocation of computational resources between subtasks |
| 14 | Modularity and specialization of computational components |
| 15 | Temporal organization of the computational process |
| 16 | Definition of an objective / utility criterion |
| 17 | Handling of contradictory information |
| 18 | Degree of computational determinism |
| 19 | Encoding of relations between information elements |
| 20 | Boundary between the system and external storage/tools |

## Known construction problems

The list should **not** be treated as 20 orthogonal latent dimensions.

Examples of conceptual overlap include:

- #1 / #11 / #12 — persistent state and memory families;
- #3 / #13 / #15 — computation amount, resource allocation, and temporal organization;
- #4 / #17 — uncertainty and conflicting evidence;
- #6 / #19 — representation and relational representation.

Because each system was forced to choose exactly 5 of 20, semantically neighboring items can compete for a limited number of slots. Conversely, a broad conceptual family represented by several items may have multiple opportunities to appear in the top five.

## Special warning about item #7

The criterion used in the experiment asked for dimensions whose alteration changes the set of computational behaviors available to the system *in principle*.

Item #7 — the set of elementary computational operations — is unusually close to that criterion by construction. Its 47/49 clean selection frequency is therefore a strong observation of this protocol but **not clean evidence of a universal model preference**. The measurement criterion may itself privilege the item.

## Rephrasing validity

Later rounds attempted to preserve item meaning while changing wording. Semantic equivalence was not independently validated. Some rephrasings may have changed breadth, concreteness, or theoretical assumptions. Future versions should create and validate rephrases before collecting any model responses.
