# Designing the argument

## Read a reference like a designer

Inspect the full figure, then the smallest interesting region. At the intended print width, note the first object you see, the path your eye follows, the smallest readable unit, and the element that makes a comparison easy. Record which choices depend on the source paper's subject. Borrow the organizing principle and create new artwork for the current science.

| Reference | Design move to study | Transfer test |
| --- | --- | --- |
| [KABB, Fig. 2](https://arxiv.org/abs/2502.07350) | Characters, concept graphs, and expert modules occupy distinct layers. | Can a reader trace one expert's contribution to the result? |
| [Harness-S, Fig. 2](https://arxiv.org/abs/2611.04277) | A family tree leads into training and transfer. | Does the object leaving one panel reappear in the next? |
| [Image-First Video Encoding, Fig. 3](https://arxiv.org/html/2610.06616v3) | Repeated inputs anchor a three-way comparison. | Can the reader locate the changed operation without rereading labels? |

If the user likes one picture's composition and another's illustration, specify which governs geometry and which governs rendering. Do not reproduce a distinctive composition wholesale.

## Choose a structure

| Figure | Start with | Common failure and repair |
| --- | --- | --- |
| Survey overview | A question connecting research dimensions | A grid of papers hides relationships. Show the shared object, decision, or constraint that crosses dimensions. |
| Method framework | One input traced to the output | Generic boxes obscure computation. Expand the one operation that explains the contribution. |
| Motivation | A minimal contrast exposing the limitation | A dramatic anecdote can imply generality. Label examples and distinguish observations from hypotheses. |
| Comparison | Identical coordinates for shared inputs and outputs | Independent layouts force mental rotation. Vary only the mechanism being compared. |
| Taxonomy | One explicit classification criterion at each level | A paper can span branches. Mark overlap or name the aspect being classified. |
| Timeline | A time axis and consistent research lanes | Chronology can look like inheritance. Reserve lineage arrows for documented relationships. |
| Mechanism | The state before and after an operation | An inset floats without context. Link it to its exact source layer or interval. |
| Evolution | Candidate generation, feedback, and retained change | A circular arrow says little. Show what survives and where it enters the next round. |

## Encode relationships precisely

- **Flow.** Give each edge a verb and an object in the design notes. Distinguish data, control, and supervision only where the distinction matters.
- **Dependency.** Split tasks only when they can proceed independently. Join at the first operation requiring both outputs. An observed execution order alone does not establish a dependency.
- **Alternatives.** Avoid arrows between competing methods unless one actually consumes the other's output. Use aligned lanes or branches from a shared input.
- **State change.** Preserve unchanged nodes and positions. Highlight additions, removals, or changed weights with a second cue such as an outline.
- **Feedback.** Draw the return path to the component that changes. Name the signal and, when important, its source and timing.

## Two worked design decisions

**Message recovery versus use.** A reader can decode a fact from a message even when the receiving model ignores it. Align three views of the same channel. Show a probe trained on messages, a receiver responding to a relevant edit and an irrelevant control, and a task score with and without the channel at matched compute. Use question marks for unmeasured outcomes. A changed answer alone does not establish a correct revision.

**Exploration versus selection.** Suppose two candidate schedules pass the same checks in different times. Join the pair of outcomes before splitting into two scoring rules. Pass/fail alone yields a tie. A time tie-break favors the faster schedule. Placing a different scoring rule beside each schedule falsely suggests different tests. State the fixed workload and mark illustrative times.

For a general framework, an example may occupy a subordinate inset. Remove it if the reader must first learn an unrelated story. Use an equation only when it clarifies a boundary, transformation, or comparison more directly than prose.
