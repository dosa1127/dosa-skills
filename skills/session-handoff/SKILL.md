---
name: session-handoff
description: Decide whether a fresh agent should take over. If so, write and test its kickoff prompt.
---

Should a fresh agent take over?

Finish quick tasks and anything costly to restart. A long task you've just started can wait.

If handing off, write a plain-text kickoff for a fresh orchestrator. Give it the subagent levels the user specified in the conversation, memory, or `AGENTS.md`, and tell it to use them. Ask the user if you can't find the levels.

Give the new agent just enough to understand the user's vision and intent. Prefer the user's own words for their explicit instructions and examples. Cover anything costly to find or get wrong.

Put each lasting rule, decision and open item in the project doc that owns it, and link it. The kickoff holds only what no doc should: the intent in brief, the baseline, and what is true just for now.

State what the user decided. Label anything you inferred. Check the repo and say what's done, what's verified, and what's still open or unverified.

Give a fresh subagent only the kickoff and what it links, with no chat history. Ask for its next 3 actions and open questions. Fix each gap in the doc that should have answered it; add to the kickoff only if no doc should.
