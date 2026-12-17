# guided-review

An agent skill that turns a branch or pull request diff into a guided
walkthrough page. You open it next to the PR during the final human review, read one
chapter at a time, and mark files as viewed on your code host as you go.

It's a guide, not a reviewer. It doesn't hunt for bugs or comment on style. It
explains what changed and in what order to read it.

## What the page shows

- **Overview:** one sentence of context, the main changes, and before/after diagrams
  of the change.
- **Chapters:** files grouped by idea, such as a screen change, a logic change or an
  API change, with the core change first. Each chapter has a short summary, an
  optional diagram, at most one "Look at" pointer, and its files in reading order
  with +/− counts. Files link into the PR's diff on GitHub, GitLab and Bitbucket.
- **Progress:** a "Reviewed" tick per chapter, saved in your browser.
- **Skipped:** lock files and generated files are listed by name and never read.

Diagrams are Mermaid flowcharts drawn in the page's light or dark theme. New parts
are green, changed parts amber, and removed parts red.

## Install

It works in any agent that loads Agent Skills (a folder with a `SKILL.md`) and can run
shell commands, such as Claude Code, Codex, Pi, Cursor or Gemini CLI, with any model.
You need `git` and `python3` (standard library only).

From 1mg SkillHub:

```sh
skillhub install @global/guided-review --agent <your-agent>
```

With [skills](https://github.com/vercel-labs/skills) or
[skillshare](https://github.com/runkids/skillshare):

```sh
npx skills add AnimeshRy/skills --skill guided-review -g
# or
skillshare install github.com/AnimeshRy/skills --skill guided-review && skillshare sync
```

By hand, copy the `guided-review` folder into your agent's skills folder (for
example `~/.agents/skills/`). Start a new session so the agent picks it up.

### Optional subagent

`agents/guided-review.md` is a subagent definition in the common Markdown format. In
an agent that supports subagents (Claude Code, Pi with pi-subagents), it lets the run
happen in its own context so the diff stays out of your main conversation. Copy or
link it into that agent's agents folder. Agents without subagents run the skill
inline; `SKILL.md` holds every instruction it needs.

## Use

From inside the repository you're reviewing, ask your agent:

```text
guided review of this branch                         # current branch vs the default branch
guided review of main..feature/coupons               # any base and head
guided review of this branch, PR <pr-url>            # also link each file into the PR diff
guided review of merge commit abc123, PR <pr-url>    # an already-merged PR
```

Agents with skill commands can also run it directly, for example `/guided-review` or
`/skill:guided-review`.

It replies with a link or a path to the page. If your agent has a tool that publishes
HTML pages, you get a shareable link; otherwise it opens a local HTML file in your
browser.

## How it works

1. `guide.py collect` lists the changed files and sorts them into core, tests and
   skipped. It prints a slimmed diff of the core files: one line of context, without
   markup-only lines. New files over 150 lines are shown as an outline instead of in
   full.
2. The agent groups the files into chapters and writes a small `data.json`.
3. `guide.py build` checks the JSON and renders `template.html`. It checks that every
   core file sits in one chapter, the word limits, and the diagram rules: at most 10
   nodes, one connected graph, and no hand-set colours. Then it renders the page.

The model never writes HTML or CSS, so output stays small and every guide looks the
same.

## Cost

Reading the diff is the main cost. On a 3,500-line frontend PR (33 files), one run
used about 117k tokens over 7 tool calls in under 3 minutes on a mid-size model. Small PRs cost
much less.

## Limits

- Each file belongs to one chapter. A file that serves several chapters is linked
  from the others with `also`.
- `build` can't check that diagram labels are real identifiers from the code. The
  skill tells the model to use only names from the diff.
- File links need a PR URL. If none is given, the skill tries `gh pr view` when the
  GitHub CLI is installed.
