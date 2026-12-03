<p align="right"><strong>English</strong> · <a href="README.zh.md">繁體中文</a></p>

# dosa skills

[Offline guide](field-guide.html)

<table>
  <tbody>
  <tr>
    <th align="left" valign="top" scope="row">①&nbsp;<a href="skills/session-recap/SKILL.md"><code>session-recap</code></a></th>
    <td><strong>Use when:</strong> You’ve forgot what happened and don't want to scroll back.<br>
      Get a short recap of what you asked for and why, what the agent did, and how it turned out. See what’s still waiting on you.
      <details>
        <summary><strong>Steps</strong></summary>
        <ol>
          <li>Group the conversation by what you asked for.</li>
          <li>Check reported results against the Git log and project files.</li>
          <li>Summarize each outcome and flag surprises, open decisions, and next steps.</li>
        </ol>
      </details>
    </td>
  </tr>
  <tr>
    <th align="left" valign="top" scope="row">②&nbsp;<a href="skills/session-close/SKILL.md"><code>session-close</code></a><br><small>Wrapper</small></th>
    <td><strong>Use when:</strong> You want one command to update notes, clean up leftovers, and create hand off the work.<br>
      Save unfinished work in your project notes and recycle the files you approve. Get a short summary of what changed and a tested handoff note for your next chat.
      <details>
        <summary><strong>Uses</strong></summary>
        <img src="docs/images/session-close.svg" alt="session-tidy calls refine-docs on changed notes. Then session-close runs cleanup-workspace, the repo’s push-prep skill if available, and session-handoff. You get a summary and the path to the handoff note.">
        <br>If the repo has a push-prep skill such as <code>prepare-for-push</code>, it runs before handoff. The agent may commit the notes under your repo’s rules. It pushes only if you ask.
      </details>
    </td>
  </tr>
  <tr>
    <th align="left" valign="top" scope="row">③&nbsp;<a href="skills/session-tidy/SKILL.md"><code>session-tidy</code></a></th>
    <td><strong>Use when:</strong> You want to get your project notes and open tasks in order before you keep working.<br>
      Save what you learned, cross off resolved items, and record what’s still in progress. If your agent keeps memory across chats, it also fixes stale facts and merges duplicates.<br>
      <strong>Uses</strong> <a href="skills/refine-docs/SKILL.md"><code>refine-docs</code></a> for changed notes and, when available, <code>consolidate-memory</code> for saved memory.
      <details>
        <summary><strong>Steps</strong></summary>
        <ol>
          <li>Record running jobs, uncommitted changes, and unanswered questions.</li>
          <li>Update the notes changed this session with useful findings. Clear items confirmed finished.</li>
          <li>If memory persists across chats, back it up before correcting stale or duplicate entries.</li>
        </ol>
      </details>
    </td>
  </tr>
  <tr>
    <th align="left" valign="top" scope="row">④&nbsp;<a href="skills/cleanup-workspace/SKILL.md"><code>cleanup-workspace</code></a></th>
    <td><strong>Use when:</strong> Old experiments and duplicate folders make it hard to find the work you want to keep.<br>
      Start with a scan. You get a list of what to keep, what looks safe to recycle, and what still needs a closer look. If you ask for cleanup, only the items you approve go to recoverable trash.<br>
      Uses <code>dima</code>’s rules only in Dima projects.
      <details>
        <summary><strong>Steps</strong></summary>
        <ol>
          <li>Inventory the workspace and identify what still depends on each candidate. A scan ends here.</li>
          <li>Check the files you’ll keep. Get a second reviewer to check the cleanup list.</li>
          <li>Recycle only approved items, then verify the kept files and the recovery path.</li>
        </ol>
      </details>
    </td>
  </tr>
  <tr>
    <th align="left" valign="top" scope="row">⑤&nbsp;<a href="skills/session-handoff/SKILL.md"><code>session-handoff</code></a></th>
    <td><strong>Use when:</strong> The session has gotten too long, and it’s time to pick up the work in a fresh session.<br>
      See whether it’s worth switching now. If it is, get a prompt to paste into the new chat. A fresh agent tests it by naming its next 3 steps using only the prompt and its links.
      <details>
        <summary><strong>Steps</strong></summary>
        <ol>
          <li>Decide what’s worth finishing before switching chats.</li>
          <li>Write a kickoff with your decisions, verified progress, and open work.</li>
          <li>Give a fresh agent only the kickoff and its links. Use its next 3 actions and questions to fix gaps.</li>
        </ol>
      </details>
    </td>
  </tr>
  <tr>
    <th align="left" valign="top" scope="row">⑥&nbsp;<a href="skills/refine-docs/SKILL.md"><code>refine-docs</code></a></th>
    <td><strong>Use when:</strong> You keep adding rules to a prompt or guide and the important instructions are getting lost.<br>
      Cut stale steps and repeated advice while keeping the examples and exceptions that prevent mistakes. Ask for a review first if you want to see the suggested edits.<br>
      When editing a skill, it reads <code>skill-creator</code> if available.
      <details>
        <summary><strong>Steps</strong></summary>
        <ol>
          <li>Identify the rules, exceptions, and examples the reader still needs.</li>
          <li>Review suggests fixes. Editing applies them.</li>
          <li>Compare the revision with the original to catch lost requirements or broken references.</li>
        </ol>
      </details>
    </td>
  </tr>
  <tr>
    <th align="left" valign="top" scope="row">⑦&nbsp;<a href="skills/refine-context/SKILL.md"><code>refine-context</code></a></th>
    <td><strong>Use when:</strong> You wrote shitty prose and need it refined.<br>
      Put decisions like “export only filtered rows” into the brief in your own voice. The next reader can see what you agreed on, why, and what’s still open.
      <details>
        <summary><strong>Steps</strong></summary>
        <ol>
          <li>Read the draft alongside the discussion or source material.</li>
          <li>Fold missing decisions and reasons into the passages they affect.</li>
          <li>Check that the rewrite keeps your voice and leaves undecided questions open.</li>
        </ol>
      </details>
    </td>
  </tr>
  <tr>
    <th align="left" valign="top" scope="row">⑧&nbsp;<a href="skills/review-by-intent/SKILL.md"><code>review-by-intent</code></a></th>
    <td><strong>Use when:</strong> You want to check your intent was followed.<br>
      Compare it with your original request and any decisions you made along the way. See what’s covered, what’s missing, and how to check anything still in doubt.
      <details>
        <summary><strong>Steps</strong></summary>
        <ol>
          <li>Start with your request and later decisions. If this agent shaped the work, use a fresh reviewer.</li>
          <li>Check the work for evidence that it meets each requirement.</li>
          <li>Report gaps, what still needs proof, and the simplest check that would settle it.</li>
        </ol>
      </details>
    </td>
  </tr>
  <tr>
    <th align="left" valign="top" scope="row">⑨&nbsp;<a href="skills/rewrite-git-history/SKILL.md"><code>rewrite-git-history</code></a></th>
    <td><strong>Use when:</strong> A branch has too many tiny commits.<br>
      Preview which commits belong together, like a fix and its tests. After you approve, the agent backs up your branch, tests the rewrite in a copy, then applies it to your local branch and gives you undo steps. It pushes only if you ask.
      <details>
        <summary><strong>Steps</strong></summary>
        <ol>
          <li>Preview the commit order, messages, and groups. A plan-only request ends here.</li>
          <li>After approval, back up the original history, test the restore, and build the rewrite in a separate copy.</li>
          <li>Check the result before updating the approved local branches. Return the commit map and undo steps.</li>
        </ol>
      </details>
    </td>
  </tr>
  <tr>
    <th align="left" valign="top" scope="row">⑩&nbsp;<a href="skills/work-report2/SKILL.md"><code>work-report2</code></a></th>
    <td><strong>Use when:</strong> You want to turn a stretch of project work into a research log.<br>
      Use on Git coding repositories. Find work worth recording, explain the decisions or experiments behind it, and use technical figures to show how it works.
      <details>
        <summary><strong>Steps</strong></summary>
        <ol>
          <li>Review 2 broad topics and 2 focused engineering stories, each backed by evidence.</li>
          <li>Pick the topics and set the length. The default is 500 words per topic.</li>
          <li>Get a standalone write-up and technical figures where they help explain the work.</li>
        </ol>
      </details>
    </td>
  </tr>
  </tbody>
</table>
