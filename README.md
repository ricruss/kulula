# <img src="artwork/kulula.png" width="40" align="left"> Kulula

Your AI coding subscriptions, working together in one native Mac app. Use Claude Code, Codex, Google's Antigravity CLI, Grok Build, Cursor and Apple's on-device model to write code, review pull requests and run recurring tasks — with one conversation history and controls over what agents can do.

**Bring your own subscriptions. Kulula adds no subscription of its own.** Connect the command line tools you already use and keep using your existing provider accounts.

<img src="artwork/kulula-screenshot.webp" alt="Kulula" width="100%" align="center">

## Install

Download the latest `.dmg` from [Releases](https://github.com/ricruss/kulula/releases), open it and drag the app to Applications. The app is signed with a Developer ID certificate and notarized by Apple. It checks this feed for updates once a day and never installs one without asking.

## Why Kulula?

- **Use several coding agents in one workflow.** Choose an engine and model, let on-device routing choose, or hand a conversation to another engine with a brief of the work so far.
- **Get a second opinion before you ship.** Bring review findings into a worklist, ask another engine to assess them, and work through fixes, tests and re-review.
- **Put recurring work on a schedule.** Run repository prompts on a timetable, inspect each run, and continue the result in chat.
- **Work on separate changes in separate worktrees.** Give a conversation its own branch and checkout, with checks that keep actions on the intended branch.
- **Let agents hand work to each other.** An agent can split a separate change into its own subthread, branch and pull request, and a subthread can send a report back to the thread that started it.
- **Run a whole piece of work from one orchestrator thread.** Approve a plan, let the orchestrator split the work into child threads, watch their pull requests and checks, and merge them in order with your approval. It is your single point of contact for the children: their approvals, questions and plans go to it first, and only what it cannot settle comes to you.
- **Plan before anything changes.** Ask the engine to draft a plan first, review it, and turn it into board cards.
- **Keep tests and fixes moving.** Queue project tests and builds, get the result back in the thread, and use Auto Fix for bounded rounds of fixes, builds and tests.
- **Plan work on a Kanban board.** Keep a workspace's tasks as cards in columns that move on their own as threads start, open pull requests and merge, and let columns run prompts when a card arrives.
- **Save the prompts you reuse.** Keep them in the Actions tab and run them again without retyping.
- **Choose how much to delegate.** Use approval cards for hands-on control or select a security level for more autonomous work, with decisions visible in the transcript.
- **Keep unattended commands contained.** macOS sandboxing limits where app-run builds, tests and other unattended commands can write, including in Trust Mode.

## Bring your own subscriptions

Kulula uses your installed coding CLIs and their existing logins. If you already use Claude Code, Codex, Antigravity, Grok Build or Cursor, you can bring those accounts into one app. Install and connect only the engines you want to use.

Provider plan limits and billing still apply; Kulula does not include model usage or add a subscription of its own. Apple's on-device model handles routing and short local turns. Grok Build can also use your xAI API key, and the optional model-based approval assessment uses your OpenAI API key; API usage is billed separately by the provider.

## One window, six engines

Add a repository, start a thread, type. Kulula runs the command line tools you already have — `claude`, `codex`, `agy`, `grok` and `cursor-agent` — as background processes and renders what they do in a single transcript: text, collapsible reasoning, tool calls with their output and exit code, and diffs per file. Apple's on-device model answers the short turns itself.

Threads sit in the sidebar under their repository, each showing which engine answered last, a spinner while a turn runs, a badge while something is waiting on you, and a ready-to-merge indicator when its pull request is ready. You can queue follow-up messages while a turn is running or interrupt it when needed, and the composer checks prose spelling without flagging code identifiers.

## Routing, and overriding it

Every turn is routed on device: quick questions stay local, edits go to Claude Code, second opinions go to Codex. The route and the reason for it show above the composer, and one click sends the same turn elsewhere.

To choose yourself, name the engine: `@claude`, `@codex`, `@agy`, `@grok`, `@cursor` or `@local`. Add a model to pin it for the thread, as in `@claude:opus`.

## Approval cards

Nothing is written, run, committed or posted without a decision, and the app makes that decision itself rather than handing the question to the engine. By default it is yours: a card shows what was actually asked for, the command and its arguments, the paths it touches, the diff it wants to apply, and you allow it, allow it for the session, allow it from now on, or deny it. The security level below sets how many of those cards you see.

A standing grant covers the program and the paths it reaches rather than the text you approved, so approving one command does not let a differently spelled one through. Commands that provably only read need no approval. A grant can also cover one specific MCP tool, which allows every call to that tool and nothing else on its server. Grants stay listed and revocable in Settings.

When an engine wants to ask you something rather than ask permission, that arrives as its own card and waits for a real answer.

## A security level to match the task

One control in the composer sets how much the app answers on your behalf.

| Level | What it does |
|---|---|
| **Always Ask** | Asks for every call. Your grants are kept but not consulted. |
| **Approval Mode** | The default. Asks for everything except commands that provably only read, and the rules you made with "Always allow". |
| **Auto Mode** | Allows anything confined to the repository, including file writes and local git. Discarding uncommitted work still asks, and so does anything that leaves the machine. |
| **Trust Mode** | Answers every request with no card at all, pushing and publishing and merging included. Confirmed once, by name, before it takes effect. |

Below Trust Mode, merging a pull request, releasing and any request to widen the app's own permissions always ask. Trust Mode is the level that answers those, for when you have decided to let an engine finish a job unattended. It stores nothing and touches none of the rules you have made, so leaving it takes every answer back from the next request onward, and each answer it gives appears in the transcript naming the level that gave it.

A question card is the exception: it appears at every level, Trust Mode included, since there is no answer the app could invent on your behalf.

### Sandboxed execution

Approval controls decide whether an action may proceed. For commands Kulula runs unattended, macOS also enforces where they can write. Builds and tests are confined to the workspace, the per-user temporary directory and system device paths. App-managed Git operations can additionally write to the specific Git metadata paths needed for a linked worktree.

This protection stays in place at every security level, including Trust Mode. If the sandbox is unavailable, Kulula refuses those commands rather than running them unconfined. Reads outside the workspace remain possible, subject to macOS permissions: this is write containment, not a promise that commands cannot read other files. Provider CLIs also have their own execution and permission mechanisms.

### Asking a model before asking you

Set an OpenAI API key in Settings and Auto Mode gains a step: an otherwise unclassified shell command whose arguments stay inside your repository can go to a model for an assessment rather than straight to a card. That one call is allowed if it comes back safe enough. Anything less, an error, or an answer it cannot read still shows you the card.

Some things never reach the model. Any program the app already has a rule about is one, so no assessment can allow `curl`, `sudo`, `git push` or a package install; so is anything whose arguments reach outside the repository, and any command line carrying what looks like a credential. Nothing is remembered either way, and every assessment appears in the transcript with the result it gave. None of this runs until you set the key.

## The pull request review loop

The inspector's Review tab turns a review into a worklist. Kulula watches the open pull requests on the current repository, and when a review arrives it groups the findings by severity with a file and line for each, including the ones left in replies and in the body of the review itself.

Per finding: fix it with an engine, ask Codex for a second opinion, reply only, or dismiss it. "Fix all" works a severity at a time. Fixes run in the thread you are already in, with the usual cards, and the diffs render inline.

Shipping is one card: a commit message drafted on device, the push, and a reply on each finding. Approve, edit or skip each line, and the exact `git` and `gh` commands are shown before anything runs. A shipped fix resolves its review thread, so GitHub stays the record of what is still open and a thread someone reopens brings its findings back. Asking for a fresh review is the last step.

Adversarial review findings are kept for each round, readable in the Review tab and ready to post to the pull request.

Open, Fixed, Dismissed and All filters each carry a count, and merged pull requests stay hidden until you ask for them.

Merging is a confirmation, not a click-through. The dialog says how many open issues the pull request has, names a worktree that will be deleted, and flags fixes still in progress, failing or unfinished checks, drafts, requested changes and a branch that is behind its base. It also warns when the pull request's base is not the default branch, and lists the branches it will delete and when. After the click the card shows step-by-step progress at once, including a build that is being stopped, then the outcome and who answered, and an optional **Pull main afterwards** brings the default branch up to date. After a merge, pull requests stacked on the merged branch are retargeted, and the merged branch is kept until they have moved.

## Auto Fix

The same loop left to run, with a cap on rounds and on minutes that both count down on screen. A round is fix, build, test, and optionally a fresh review. It stops on either cap, on a round that changed nothing, or on a build that fails. It works within the permissions you have already given and never grants itself anything, so on a machine with no grants it is exactly as interactive as clicking Fix yourself. With Auto Push on, **Auto Resolve** also marks findings resolved once the fix has been pushed; it is unavailable until Auto Push is on.

## Test queue

The Inspector's Tests tab brings project test runs together. Kulula discovers individual tests where the project supports it, so you can run a single test or the full suite and see which tests passed, failed, have not run yet, or need rerunning after a change.

Runs started from the Tests tab, requested by an engine, or started by Auto Fix share a queue. You can choose how many runs happen at once; others wait their turn, and the checkout stays protected while a test process is still using it. Engines can request tests by their listed identifiers, and builds through the same queue, and the result goes back to the agent that asked. A passing build reports its warnings to the agent and shows their count on the run's card. A held process tree no longer stalls the queue. Test commands remain subject to the usual approval and workspace protections.

## Work with Xcode

Connect Claude Code, Codex, Antigravity CLI or Grok CLI to Xcode's Model Context Protocol (MCP) tools to work with Xcode projects, workspaces and simulators from a Kulula conversation.

1. In Xcode, enable external agent access in **Settings > Intelligence > Model Context Protocol**, then open the project or workspace.
2. In Kulula, open **Settings > Xcode MCP**. It shows whether an Xcode MCP server is registered for each detected CLI and provides the setup commands.
3. Register the CLI you want to use from Terminal. For example:

   ```bash
   codex mcp add xcode -- xcrun mcpbridge
   ```

   Other supported CLIs:

   ```bash
   claude mcp add --scope user --transport stdio xcode -- xcrun mcpbridge
   agy mcp add xcode xcrun mcpbridge
   grok mcp add --scope user xcode -- xcrun mcpbridge
   ```

These commands update the CLI's user-level MCP configuration; Kulula checks the registration but does not configure it automatically. When the agent calls an Xcode tool, approve the CLI request using Kulula's usual approval card. Xcode may also ask you to authorize the agent and the project path. If the first simulator boot or launch fails, start that simulator once from Xcode and retry.

## Kanban board

<img src="artwork/kulula-kanban.webp" alt="Kulula" width="100%" align="center">

The sidebar's Board tab opens a workspace's board without selecting a thread, and the Chat, Board and Orchestrator switcher above the conversation is always visible. The board shows a workspace's tasks as cards in columns. Choose **Turn On Board** to create the default columns, then add, edit, reorder and move cards by drag or from a menu (also available as VoiceOver actions). A card has a title and description, notes, subtasks and a history of recent changes, a **Discuss** button, and a shortened ID with a copy button; you can search by ID. Filter cards, sort each column, and hide columns you do not need; hidden columns keep their cards and stay valid places to move a card, and an eye menu brings them back.

**Cards move with the work.** A thread started for a card moves it to In Progress, then In Review when its pull request opens, then Done when the pull request merges. Cards show a git status icon and the pull request number, and work an agent starts in a subthread gets a card too. A card is locked while a thread linked to it is running, so it cannot be edited or moved underneath that thread. Renaming or reordering a column does not change where those moves go.

**Prerequisites.** A card can depend on other cards, and work on it does not start until they are finished.

**Releases and tags.** Group cards into release versions, assign a card to one from its detail view, and filter the board by one or several releases or by cards with none. Released versions are grouped apart in the menus and can be hidden. Marking a release as released moves its cards to Done, and released cards count as finished for prerequisites and release note drafts. Tags can be defined, assigned to cards, filtered on and colored, and the board remembers your filters for each workspace. A thread started in a worktree gets its card automatically, which you can turn off in the project's settings.

**Columns can run prompts.** Give a column a prompt and an agent, and each card that arrives there, whether you dragged it or Kulula moved it, starts a new thread with that prompt and the card as context. A column or a task can also have its own model, and a task can work in its own worktree. Prompts run through the usual approval cards at your current security level.

**Import tasks you already track.** Choose a tracker file or a whole folder and an agent proposes cards from it. Nothing is added until you review the batch and approve it, and you can deselect cards first. Your files are never edited, and importing again skips cards you already hold, even ones you have moved or edited.

**Agents can use the board.** An agent can read it, create, edit and move cards, set any field you can set (prerequisites, tags, release and model included), and add notes and subtasks. It cannot delete a card: it can only ask, and nothing is deleted until you click Delete on that card, at every security level, Trust Mode included.

## Actions

The Actions tab keeps your saved prompts in one place. Save a prompt you use often, such as a review checklist or a release summary, and run it in a thread without retyping it.

## Model defaults

Settings opens in a larger window with a sidebar of sections: Model Configuration, Look and Feel, Grants and Security, and Acknowledgements, which lists each third-party project separately with its own licence. It has multi-level model and effort selectors, so you can set a default model and effort for each kind of action. The transcript, review, fix and resolve actions each keep their own choice, and changing one does not change the others.

## Scheduled tasks

Turn a prompt into a recurring task for a repository: a morning summary of recent changes, a weekly review of test coverage, or a regular check for documentation that needs updating.

Open Schedules in the sidebar and add a schedule under a workspace. Set the prompt, choose an engine and model or leave routing on Auto, then choose a time zone and recurrence: every few minutes, daily, weekly, monthly, annually, or a custom five-field cron expression. The editor previews the upcoming occurrence.

A schedule can also be a heartbeat for an orchestrator run: it wakes the orchestrator only when a child's state, pull request or checks changed, and stops when the run ends.

Use **Run Now** to try a schedule immediately, or disable it to pause future runs. Each run has a status and a linked conversation in its schedule's history. Open a completed run and choose **Continue in Chat** to follow up on its findings.

Schedules run locally while Kulula is open and your Mac is awake. Missed occurrences are not replayed, and an occurrence is skipped if that schedule is still running. Scheduled turns use the app's current security mode and normal approval flow; the security control in the editor changes the app-wide mode, not just that schedule. A run can wait for your approval or an answer to a question.

## Branches and worktrees

The Inspector's Branches tab brings local and remote branches together with their worktrees. Search and filter the inventory, see matching pull requests and whether a checkout has local changes, and refresh the view as work progresses.

Start the current conversation in a new worktree to give it an isolated branch and checkout, or start a subthread in a new branch, an existing worktree, or an existing remote or local branch. Existing threads and their work are left in place. New threads start without a root: a thread gets a worktree only when you or an agent deliberately creates or attaches one, never just because it shares a branch name. A thread that is not on a branch yet can create one in place with `git switch -c`. If a turn is refused because a thread has no repository or root, the composer shows a button that fixes it: choose the repository, check out the thread's branch, or open it in a worktree. Before deleting a branch, removing a worktree, or deleting a thread, Kulula previews what will be affected and checks for active threads, uncommitted changes, or unmerged branches; it will not discard local work as part of cleanup. Deleting the last thread attached to a worktree offers to delete the worktree too.

## Project settings

Each project has its own settings for the branch work happens on, whether Kulula pulls it after a merge, which branches are protected (names may contain commas), whether a thread started in a worktree gets a board card automatically, and whether branch deletion is blocked altogether. When a project has a working branch, agents are told to open pull requests against it rather than assuming the repository default; work stacked on another feature branch still uses that branch as its base. An agent can propose settings it finds in your project, such as build and test commands, and nothing changes until you approve the proposal on a card.

## Agents that hand work to each other

When part of a task deserves its own branch and pull request, Claude Code, Codex and Antigravity CLI can ask Kulula to start a **subthread** for it. The agent writes a self-contained brief: the goal, what has been decided, and what the new thread must leave alone. You review the request before anything starts. The subthread then gets its own agent and its own worktree, so the current thread stays focused on its own change and each pull request keeps its own thread through review.

A subthread on any engine can also send a **report** back to the thread that started it, such as the URL of the pull request it opened. Nothing is forwarded automatically; the child sends only the message it chooses. The report appears as a green message in both transcripts, and the parent receives it on its next turn once it is idle. Reports are treated as claims, not instructions: the parent is told who sent the text and to check it, for example with `gh pr view`, before relying on it.

If Kulula quits while a parent turn may or may not have received a report, the report is shown as uncertain rather than sent again. You can retry it on a later turn or mark it delivered. A scheduled run cannot receive reports until it has finished and you have chosen **Continue in Chat**; the child is told to try again after that.

A thread on the default branch cannot create a branch in its own checkout. It can instead commit the change locally, hand it to a subthread that builds, tests and opens the pull request, and then offer to put the default branch back where it was. Pushing, opening the pull request and discarding that local commit each still need your approval.

## Orchestrator runs

Start a run from the Orchestrator tab and the thread becomes an orchestrator. It drafts a plan first, and the run starts only when you approve it; you can approve or change the pending plan from the run view, which stays on the Orchestrator tab when a run starts. The orchestrator then splits the work into child threads, each with its own branch, worktree and pull request, and supervises them: it can see each child's state, pull request, checks and open findings, message an idle child or ask it for information, and stop the whole run in one click. Once all of a run's work has ended, the orchestrator drops out of the Chat list; **Continue in Chat** in the run view brings it back. It is told when a child's pull request is opened, updated or merged, and when you type to one of its children. A run summary shows progress and the usage across all of its threads. A message to a child never interrupts a turn that is running, and it is treated as data, never as an approval. How many children run at once is a per-project setting, and the rest wait in a queue.

Regular subthreads inherit their parent's security level. Orchestrator children start at Auto or Approval Mode, and at Trust only if you pick it on the spawn card; you can raise a child's security level from the UI. A child's permission selector shows the level it actually runs at and will not go above its ceiling.

**The orchestrator is the children's single point of contact.** A child's approval requests go first to Kulula's rules for exact, safe commands (a plain build or test, edits inside its own worktree, and add, commit and push of its own branch), then to the orchestrator, and only then to you. You set how far the orchestrator may go on the plan card, as Auto or as Trust, stated plainly. Merges, releases, history rewrites and anything outside the child's own branch always come to you. A child's questions and plans reach the orchestrator first as well. It answers a question only when it can quote your approved plan, the child's card or something you wrote; otherwise it passes the question to you with a recommended answer. Plans are still approved only by your click. The orchestrator can also judge a child's edits to its own pull request description, its comments and its replies to review comments, and it can start review and fix rounds on a child's pull request; each round starts only when you click its card.

The orchestrator can order the run's pull requests and put an ordinary merge card in front of you. Only your click merges it. You can also approve **auto merge** for one run, on the plan card or the run view. It answers that run's merge cards only, covers children started later, and lasts until you revoke it, stop the run, the run finishes or you change security level. It and the approval ceiling survive quitting the app and are restored with a visible note. Releases and board deletions are never answered this way.

A card appears in the transcript when a message between a parent and a child fails to send, with the error, the retries and the message text, and the orchestrator suggests an engine, model and effort for cards that have none.

## Remote management

Settings has a Remote Management section that runs a private tunnel for you, so the ChatGPT desktop and mobile apps can manage Kulula on your running Mac. You pair each client and approve every connection; pairings expire and can be revoked. A paired client can list projects, boards, threads, schedules and orchestrators, read and message threads, edit the board, start an orchestrator in plan mode, and answer pending approvals, questions and plans, including approvals a child escalated and review rounds an orchestrator proposed. Answers from the client and from the Mac go to the same card, and the first one wins. Pairing never grants standing permissions or turns on auto merge, and deleting board cards or schedules still takes your click on the Mac.

## Compaction

A long conversation can be compacted with the Compact button, or automatically once it passes a limit you set in Settings. Kulula starts the engine's own summarising, so it is offered only for engines that have one, and only when the thread is idle and waiting on nothing from you.

## Planning mode

Turn on the plan toggle beside the subthread button and the engine drafts a plan in its own plan mode before it changes anything. The plan arrives as a card, and no level or earlier approval answers it for you. Turn a reviewed plan into board cards, with prerequisites between them.

## Asking your agent to use Kulula's tools

Each engine is told which Kulula tools it has when a session starts, so you can ask for them in plain language. Nothing needs installing or configuring.

| Tool | What it does |
|---|---|
| `spawn_subthread` | Asks you to start a new thread on a new branch in its own worktree, from a brief the agent writes. The agent can ask for a particular engine, model and effort, and the card shows what it asked for. You can edit the brief or decline. |
| `run_tests` | Runs the project's tests, or just the ones it names, through the shared test queue and returns the result to the thread. |
| `run_build` | Runs the project's build through the same queue. |
| `start_worktree` | On a thread with no branch yet, asks to move that same thread onto a new branch in its own worktree, without starting a child thread. You can decline. |
| `read_workflow` | Loads Kulula's guide for splitting work into separate branches and pull requests, only when the agent needs it. Changes nothing. |
| `board` | Reads the board and creates, edits and moves cards, adds notes and subtasks, and asks you to delete a card. Available once the board is on. |
| `schedule` | Reads the workspace's schedules and their runs. Creating, changing, enabling, running now and deleting a schedule are each a request you answer with a click; nothing changes until you do. |
| `propose_project_settings` | Proposes project settings it found, such as build and test commands or the working branch, with the evidence for each. Nothing changes until you approve the proposal on its card. |
| `report_to_parent` | Subthreads only, on any engine: sends a short message to the thread that started them. |
| `child_status` | Orchestrator threads only: reads each child's state, pull request, checks, open findings and last report, and the run itself. Changes nothing. |
| `message_child` | Orchestrator threads only: tells an idle direct child something, or asks it for information, queuing the message if the child is busy. The child answers with its own report. |
| `manage_queued_message` | Orchestrator threads only: inspects, edits, or cancels a queued message waiting for a child thread. |
| `merge_pull_request` | Orchestrator threads only: reads a pull request's merge facts and order, and puts a merge card in front of you. Only your click merges it, unless you approved auto merge for the run. |
| `review_pull_request` | Orchestrator threads only: asks to start a review or fix round on a child's pull request. Each round starts only when you click its card, and nothing is posted to GitHub. |
| `answer_approval` | Orchestrator threads only: allows, denies or escalates a child's approval request within the ceiling you set. A request it cannot settle comes to you. |
| `answer_question` | Orchestrator threads only: answers a child's question when it can quote your plan, the child's card or something you wrote; otherwise the question goes to you. |
| `thread_history` | Reads the agent's own thread's earlier turns on demand, with every call capped. Changes nothing. |

Example prompts:

- *"The logging cleanup is unrelated to this change. Split it into its own subthread and pull request."*
- *"Start a subthread for the migration script on a branch called `db-migration`, branching from `main`, and have it report the pull request URL back to me when it is open."*
- *"I'm on `main` and these edits should be a pull request. Commit them and hand them to a subthread."*
- *"Run only the tests for the files you changed, then run the whole suite if they pass."*
- *"Build it and tell me whether it compiles before you commit."*

An agent can only create new branches. To keep working on a branch that already has a worktree, do it from the app: choose **Existing Worktree** when you start a thread in a worktree, or use **New thread** on a worktree's row in the Branches tab. The new thread takes over that branch and leaves its files as they are.

Tool calls go through the same approval flow as everything else, and a subthread request is always yours to review.

## Threads that stay on their branch

A thread is bound to the branch it works on and, when the work came from a review, to its pull request. Before a fix, commit, push, reply or merge, Kulula checks that the branch, the pull request and the checkout agree. If they do not it blocks the action and offers a way back rather than acting on the wrong code. Reading and discussing another pull request stays safe.

Switching the checkout needs a clean tree and no running turn, and is previewed first. Work you have not committed is never stashed or discarded for you.

## Handoffs, and picking up where you left off

When a thread moves to another engine, the on-device model writes a short brief — the goal, the files touched, what was decided, what is still open — and hands it over, since neither engine can see the other's context. The brief appears in the transcript.

Conversation history and approval grants are stored locally. Reopen Kulula to pick up your threads, with provider session resume where supported. Requests sent to a cloud engine are still processed by that provider.

When an engine session has been idle long enough for its cache to expire, resuming it is expensive, so Kulula offers a choice before the next turn: hand over to a fresh session, or continue the old one. The usage line shows cache read and write tokens, and a thread that has gone cold shows an estimate of what resuming it will cost.

## Transcript output

Settings has a **Transcript Output** section for a quieter transcript. Hide tool calls, reads, writes, MCP calls, reasoning and generated prompts, and group consecutive tool calls into one expandable card. Anything still waiting on your approval, or refused, stays visible.

## Engine status

The Status tab lists each engine, whether it is available, the plan usage it reports, a warning when an installed tool has drifted from the version the build was tested against, and a message when an engine's tool is older than the minimum Kulula supports. Usage shows what you have remaining, with progress bars. Codex shows its weekly quota and refreshes on its own. Engines that report no plan quota show the tokens used by the last turn.

## Requirements

- macOS 26 or later with Apple Intelligence enabled.
- The `claude`, `codex`, `agy`, `grok` and `cursor-agent` command line tools installed and logged in for the engines you want to use. Grok Build can also use an xAI API key saved in Settings.
- Git and the GitHub CLI (`gh`) installed and available on your `PATH`.

Kulula runs on the plans you already have and adds no subscription of its own. Antigravity needs a one-time approval hook, which Settings installs for you.

## Terms

The binaries are provided as is, for personal use, all rights reserved. No warranty.

