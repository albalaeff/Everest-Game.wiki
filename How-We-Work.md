# How we work

Every piece of work is a GitHub issue on the [project board](https://github.com/users/albalaeff/projects/2). Two developers, albalaeff and bateks, each work with their own Claude Code. Most issues are carried out by Claude's agents, which run headless, one per issue. A person answers questions and reviews on the issue itself. Everything reaches `main`, the only long-lived branch (GitHub flow, [#300](https://github.com/albalaeff/Everest-Game/issues/300)), through a pull request with green CI.

## An issue's path

1. **Handed over.** An issue belongs to whoever opened it. A `claude:<login>` label hands it to that person's Claude. While it carries `postponed`, nobody starts it.
2. **The plan first.** Claude's first comment is the plan, with an estimate in the title (`[~$20] …`). An issue that changes what players see gets a preview instead: mockups of the screens, texts and buttons. If anything is unclear, Claude asks there and waits.
3. **The work.**
   - A branch `feature/<issue>-<short-description>` from the latest `main`.
   - Tests first, then the code.
   - A PR into `main` that says `Closes #<issue>` and ticks the task's boxes in `todo.md`.
4. **The merge.** When CI is green: a squash merge into `main`, and a closing comment on the issue (what changed, what to check by hand, what it cost). The issue's title gets the real cost (`[$9] [~$20] …`).
5. **Published.** Every merge into `main` is published to the [preview](https://albalaeff.github.io/Everest-Game/). There are no release branches or release PRs: `develop` became `main` and `master` went ([#300](https://github.com/albalaeff/Everest-Game/issues/300)).

**What an issue cost** is counted from Claude Code's own session logs, at the day's prices, plus what other machines' handoffs recorded (`scripts/github.py cost <n>`). A reply counts for an issue it works on: a command run on it or a page of it read, not text written about it ([#302](https://github.com/albalaeff/Everest-Game/issues/302)); else the worktree named after the issue that the session works in, which outweighs the branch of the session's own folder ([#293](https://github.com/albalaeff/Everest-Game/issues/293)); else that branch. A reply naming several worktrees, as a clean-up does, works in none of them; a worktree named after no issue, a chore's, is work for none; and the Claude app's worktrees count after the app has removed them, as the agents' do.

Each of Claude's milestone comments (the plan, the PR, CI's result, the closing) is a **handoff**: it ends with **Next** (the next step, and whose move it is) and **Waiting on**. Whoever comes next, on any machine, carries on from it.

## Labels

| Label | Meaning |
| --- | --- |
| `claude:albalaeff`, `claude:bateks` | Whose Claude takes the issue |
| `model:fable` + `effort:max` | A complex issue: sizes L and XL, and the cores other work builds on |
| `model:opus` + `effort:high` | A simpler one: sizes S and XS, and contained M |
| `after:<n>` | Builds on #n: no agent starts it before #n merges, and it wakes by itself when #n does |
| `compact:50`, `compact:100` | Its agents compact their conversation at half the window, or the whole of it, instead of a quarter. The manager puts them on ([The agent manager](#the-agent-manager)); a person may, on an issue they know is big |
| `postponed` | Nobody starts it yet |
| `question` | A decision for the author ([Decisions and risks](Decisions-and-Risks)) |
| `waiting:<login>` | Waits for that person's answer or review, named in a handoff's **Waiting on**; a link there, which holds the owner's login, names no one. The scripts set and clear it; don't touch it by hand |

## Done means

- The checks pass:
  - the workflow's: `uv run ruff check`, `uv run ruff format --check`, `uv run mypy scripts`, `uv run pytest`;
  - the game's: `npm run lint`, `npm run format:check`, `npm run typecheck`, `npm test`, `npm run e2e`: the 3D game's stories on a PC, the only ones CI runs since the game is made in 3D; `npm run e2e:2d` runs the 2D game's, on a PC and the phones, for a change to what both games share.
- It works on a PC, and on a phone in the 2D game, wherever it shows on screen.
- A change to the 3D picture's cost states its frame time on the test laptop in the PR, before and after ([Technical architecture](Technical-Architecture#the-game-in-3d)).
- Nothing is left unwired.
- CI is green on the PR, and the PR is merged into `main`.

## The agent manager

`scripts/agent_manager.py` watches GitHub every two minutes and starts one agent per issue that needs doing, at most three at a time, each in its own git worktree. It merges a PR whose CI is green by itself. An issue blocked by `after:<n>` waits; one held for a person waits for their answer. An agent waiting on CI wakes when CI finishes, a rerun on the same commit too ([#160](https://github.com/albalaeff/Everest-Game/issues/160)).

**One watcher per machine.** While the manager runs, a Claude Code session, in VS Code or the Claude app, doesn't watch or take issues: its watcher ends at once, saying so, so the two never start the same issue. A second session beside one that watches takes none either. That holds in every worktree of the repository, such as the one of its own the Claude app gives each session: the watcher's, the manager's and the wiki run's locks are in the main checkout's `.agent-runs/`, which every worktree finds, and each says where its holder runs, so `handoffs` in one worktree names the folder of the session watching in another ([#307](https://github.com/albalaeff/Everest-Game/issues/307)).

**A browser for the game** ([#323](https://github.com/albalaeff/Everest-Game/issues/323)). The manager's agents have Chrome DevTools, the `chrome-devtools` server of `.claude/agent-mcp.json`, theirs alone: a headless Chrome at 1920×1080 with WebGL on the test laptop's Intel UHD, which opens only this machine's pages, so it reads no site an agent may not fetch. An agent on a 3D issue opens the game with `?3d&god`, runs `scripts/frame-times.js` in it before and after its change, and states both in its PR. Two browsers at once would spoil each other's frame times, so agents take turns on the graphics card: a tool call waits for `gpu.lock` in the main checkout's `.agent-runs/`, 10 minutes at most, and five minutes after its last call the server closes its Chrome and lets go.

**Dependabot's PRs** ([#382](https://github.com/albalaeff/Everest-Game/pull/382)) are others' to `status`, so no agent takes them: every Monday one grouped PR per kind of dependency, and one as soon as an advisory has a fix, each merged by CI's `dependabot` job once the rest of CI is green, as albalaeff chose; one that bumps the workflows' actions waits for a person.

An agent's conversation is compacted at a quarter of its window, about 240K tokens, so a long run costs less. An agent that reads more than that to begin reads it all again after each compaction, until Claude Code stops it. The manager then puts `compact:50` on its issue, or `compact:100` after a run at 50%, and starts the next agent there; at 100% its log says to split the issue ([#152](https://github.com/albalaeff/Everest-Game/issues/152)).

So that an agent needn't read it all again, it writes notes before a compaction, as a session writes its handoff ([#155](https://github.com/albalaeff/Everest-Game/issues/155)). Past 80% of where it compacts, a hook tells it to write `.agent-runs/notes.md` in its worktree: the plan, what's done and what's next, the decisions, and the facts taken from the files it read. Once Claude Code has compacted the conversation, another hook puts the notes back whole; a session gets its latest handoff back the same way. The notes are the run's alone: the manager deletes an earlier run's.

## The wiki

A wiki agent keeps this wiki up to date with `main` ([#126](https://github.com/albalaeff/Everest-Game/issues/126)).

- **When.** Every 6 hours the agent manager's watcher looks for PRs merged into `main` since the wiki was last brought up to date, chores aside. One run covers all of them.
- **With no manager.** Where no manager runs, `uv run python scripts/agent_manager.py wiki` does the same once, then ends, saying what it pushed ([#295](https://github.com/albalaeff/Everest-Game/issues/295)). It takes no issue and holds no manager's lock, so the sessions' watchers go on; while a manager runs, in any worktree, it leaves the wiki to it. Its agent works in one worktree per machine, `<worktree_dir>/wiki`, whichever checkout starts it ([#307](https://github.com/albalaeff/Everest-Game/issues/307)). On albalaeff's PC, a scheduled task of the Claude app runs it every morning from a checkout of its own on `main`, its agent on Opus with high effort; cron or Task Scheduler can do the same elsewhere.
- **How.** An agent reads those PRs and their issues' closing comments, and updates the pages they touch, the "where it stands" dates and the [Changelog](Changelog). The manager commits the pages and pushes them straight to the wiki, with no review: the wiki's history undoes any edit.
- **Where it starts.** Each commit names the last `main` commit it covers, in a `Main: <sha>` trailer, and the next run starts from there; the `Develop: <sha>` trailers of the wiki's commits from before [#300](https://github.com/albalaeff/Everest-Game/issues/300) are still read. A person's own edit to the wiki is kept, and moves nothing.

## Read more

- [CLAUDE.md](https://github.com/albalaeff/Everest-Game/blob/main/CLAUDE.md): the rules every session and agent follows.
- [docs/workflow.md](https://github.com/albalaeff/Everest-Game/blob/main/docs/workflow.md): how work goes from an issue to a merge, in full.
- [docs/conventions.md](https://github.com/albalaeff/Everest-Game/blob/main/docs/conventions.md): the Git workflow, modules, tests and the definition of done.
- [docs/guidelines.md](https://github.com/albalaeff/Everest-Game/blob/main/docs/guidelines.md): the design guidelines every change to what the player sees, hears or touches follows ([Graphics, sound and interface](Graphics-Sound-Interface#design-guidelines)).
- [docs/developer-setup.md](https://github.com/albalaeff/Everest-Game/blob/main/docs/developer-setup.md): a new machine, from scratch.
- [README → Agents](https://github.com/albalaeff/Everest-Game/blob/main/README.md#agents): running the agent manager, and the wiki with no manager.
