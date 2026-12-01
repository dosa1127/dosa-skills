# Choose a technical figure

Use the reader question and available evidence to choose what the reader will do with the figure: locate ownership, follow events, look up a rule, inspect a record, or compare results. Keep typography consistent across a report. Change the layout when the reading task changes.

| Reader question | Figure form | Evidence to look for |
| --- | --- | --- |
| How does one action or artifact move through the system to its result? | [Illustrated system walkthrough](#illustrated-system-walkthrough) | Entry point, handoffs, actual inputs and outputs, screens or sample artifacts |
| What owns this responsibility, and where does it run? | Component map for ownership or deployment topology for runtime placement | Imports, interfaces, configuration, deployment manifests |
| What happens after this action, command, or event? | Sequence diagram for ordered messages, swimlanes for handoffs, or trace waterfall for recorded timing | Entry points, handlers, integration tests, traces |
| Which conditions produce which outcome? | Decision table with one row per relevant case | Rules, validators, test cases, design decisions |
| How can this record change over time? | State diagram with transition triggers and any relevant retry or terminal state | State definitions, transition code, lifecycle tests |
| How is this information represented and linked? | Schema slice, entity relationship diagram, or annotated payload | Types, migrations, contracts, sample records |
| Where did this output or decision come from? | Provenance matrix, annotated output excerpt, or transformation diagram | Inputs, source references, fixtures, generated artifacts |
| What changed and how will it be rolled out? | Before/after comparison, change map, or migration timeline | Diffs, decision records, migration plans, compatibility tests |
| What did a run show? | Benchmark chart, failure matrix, or annotated reproduction | Test output, paired results, logs, screenshots |

## Illustrated system walkthrough

Give the reader a recognizable way into the workflow. A user action, document, command, or record can help them connect what they see with what happens inside the system. Trace the main path and any handoff that explains the work. Use illustrations where they make a role, boundary, or transformation easier to recognize.

Choose the composition and tools for the subject and available evidence. You can generate the whole figure, compose illustrations with rendered labels and connections, or draw it directly. At delivery width, check that the reader can follow the workflow from its trigger to its result. Verify labels, connections, and values against their sources. Mark fictional example data.

## Design and review

- Make the main result easy to find at a glance. Give it the strongest position, size, or accent. Use the project's visual style if supplied. Otherwise use a quiet background, high-contrast type, a restrained palette, and generous margins.
- Use alignment and whitespace to group related elements. A border should identify an object, group, or boundary. Put short labels next to the thing they name. Move supporting prose and source detail into the caption.
- Build around a shareable source artifact when it answers the question, such as a trace, output excerpt, or actual screen. Give comparisons a common scale. For a schema or artifact, highlight the relevant fields or passages. Route sequence and architecture connectors so their endpoints and directions are easy to follow.
- Preview the export at delivery width. Check the title and focal point first, then scan for clipped text, tiny labels, crowded marks, and ambiguous arrows. Shorten, rearrange, or split when needed, then render and inspect the result again.

## Example plans

- **Generated document** — use an annotated paragraph to show which source supports it. Use a benchmark chart for a measured change in output length. Label the metric and sample size on the chart.
- **Approval workflow** — use a decision table for which documents each approval creates. Use an annotated payload to show which confirmed field the documents share. Label proposed interfaces as design.
- **Offline tool** — use an input/output specimen to show what happens to one file. Use a short sequence for error recovery when that explains a separate behavior. Show the command, files, and steps established by the source.
