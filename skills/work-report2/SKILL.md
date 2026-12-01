---
name: work-report2
description: Find work contributions worth reporting, explain them in standalone prose, and show how they work in technical figures. Use for a supplied topic, scope, or timeframe, or to find a worthwhile work highlight.
---

# Showcase work

Show one piece of work readers can recognize and give the user credit for their part in it. Write overview prose for the named audience, with a nontechnical manager as the default. Make technical figures readable by a developer new to the project. Default to Traditional Chinese for the report and figure text. Follow the user's requested language and examples.

## Choose the topic

Within the requested scope, choose work where you can explain the hard part, what the user designed, figured out, or tested, and what changed or what they learned. Open the evidence behind each candidate. Use merged changes to establish implementation, tests to establish observed results, and rollout evidence to establish availability. Tie design work to the decision it resolved. Match credit to the user's role and verify official names.

Offer four distinct candidates by default. Look for two broadly relevant stories (A–B) about a recognizable project goal or user workflow. Look separately for two niche stories (C–D) about a specific constraint, design choice, or experiment that yielded an insight. Check design notes, trials, and tests for stories that a commit title would miss.

For each candidate, give a plain title, the hard part, the decision or finding, why it matters, and the status with a source. Recommend the strongest story. Offer fewer if the evidence falls short and say which slots you could fill. Honor a requested topic count. Wait for topic approval unless the user already selected the topic and asked for the deliverable.

With the shortlist, say you will write 500 words per selected topic by default. Invite the user to select topics and change the length in the same reply. If they gave a length or unit, state and use it.

## Write the report

Use a plain title and short paragraphs. In the opening sentence, name what changed and where it stands. Explain the previous difficulty, the user's contribution, and one concrete example. Show why the approach fits the problem or how an experiment informed the next decision. State what the evidence establishes and any condition that matters for using the result. Verify numbers and their scope. Phrase unmeasured benefits as what the change enables.

Before delivery, count each topic's body prose. Exclude headings, captions, and sources. Count words in Traditional Chinese with language-aware segmentation, such as `Intl.Segmenter` with `zh-TW` and `isWordLike`. Use a character count if the user requests that unit. Revise topics outside the target using source-backed detail or cuts. If the evidence supports a shorter topic, say so in the handoff.

An internal test might open with 「報銷系統已完成缺收據提醒的內部測試。以前要等會計退件才知道少了收據，現在送審前就會提示員工補件。」

Read the draft on its own. A reader unfamiliar with the project should be able to say what the user did, who benefits, and whether it is live, tested, or still a design.

## Explain the implementation with figures

Before rendering, write one line per figure with the reader's technical question, the fact to show, its source, and the visual form. Use the [figure chooser](references/figure-chooser.md) to match the form to the question. Review the plan across the full report. Combine figures that teach the same relationship or choose a different question. Reuse a layout when it helps the reader compare like with like.

Draw only the parts involved in the change, using the project's actual topology and terms. A local command can have files and stages as its entire diagram. Name what flows along each arrow. Mark proposed design, tested paths, and live behavior where the distinction affects how the diagram reads. Cite the source for the figure in its caption or adjacent notes. Choose a method that can produce accurate labels and connections. Export in the format the user needs.

Default to one figure per selected topic when it adds information. Add a second when it answers a different technical question or provides evidence for what the first explains. Use prose alone when it covers the contribution. Follow an explicit figure count or format request.

Compose each figure around the most important comparison, relationship, or step. Follow [figure design and review](references/figure-chooser.md#design-and-review). Open every rendered figure at the width where it will be read. Check the labels and drawing against the sources. Recompose and render again if the focal point is unclear, labels are hard to read, or connectors are hard to follow. Save `prose.md` alongside the selected figures. Present the prose first, then the figures and short captions.
