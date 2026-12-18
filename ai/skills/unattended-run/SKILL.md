---
name: unattended-run
description: >-
  Use when working through an approved plan with nobody watching: overnight,
  over a weekend, or while the user is in meetings. Starts from the active
  plan, or makes one first with plan-iteration, and confirms its scope with the
  user before it begins. Reads freely, writes only
  locally unless the plan names the network write, re-reads the plan at every
  step so it stays on course for the north star, builds each item on its own
  local branch to its agreed shape, parks anything that needs a person, and
  ends with a run report the user can review in one sitting. Fires on: run the
  plan, go, work on this while I'm away, start the run, unattended run,
  overnight run.
---

# Unattended run

The user approves a plan, leaves, and comes back to review. Between those two
points nobody answers questions, so everything here is built so that the run
never needs to ask one, and nothing it does is hard to undo.

If a private counterpart skill is installed (`unattended-run-local`), it names
one organization's systems, limits and off-limits actions. Load it too.

On an autorun box, `autorun-start` applies as well; where the two differ, its
rules win.

## The plan is the anchor

A long run outlives its own context. Details from planning get summarised away,
and a run that works from memory drifts: it widens an item, fixes something
nearby, or makes a decision the user never saw. So the written plan, not memory,
decides what happens.

The plan is the active entry under `## Plans` in the dated file that State's
**Plan** bullet names in brackets, together with the In Progress items it lists in
`projects/<project>/live.md`, which carry each item's shape.

**Re-read the plan and its items:**

- at the start of every item;
- after any context compaction or summary;
- before any action the current item's entry does not name;
- whenever the work feels like it needs something the item did not mention.

Each time, check three things. Is this inside the item's shape? Is it allowed
by the item's approvals? Does it move the part of the north star the item
serves? If any answer is no, do not do it. Write it down as a new TODO or a
question for the user, and carry on with the item as planned.

**The north star decides between options the plan allows. It never adds work
to the plan.** Something that would clearly help the north star but is not in
the plan goes in the report as a recommendation for the next plan.

Keep a short **run log** at the bottom of the run report: each item's start,
each re-read of the plan and what it changed, each checkpoint, and each thing
set aside. A run that dies leaves the trail, and the user can see whether the
plan held.

## Before starting

Do this while the user is still around if possible. A missing input found at
the start costs a minute; found halfway through the night, it costs the night.

**Always ask for "go" before starting, whatever the request says.** "Run the
plan", "start the run" and "go ahead" are requests to begin the run, not the go.
Until the user answers the brief in the last step below, do only read-only preflight checks:
no writes to Perforce, Jenkins or any server, no new clients or workspaces, no
files outside the run's scratch. Do every quick check first, so the brief asks
for everything still missing in one message. Never skip the brief because the
plan was already approved: the plan approves what may be done, and "go" approves
doing it now.

1. **An active plan must exist, and be current.** If there is none, or it was
   agreed before the last run ended, run `plan-iteration` first. If it was a
   plan for working together, ask for the run-only parts it lacks (approved
   network writes, stops before, limits, alerts) and add them to the entry.
2. **Read the plan, the north star and `projects/<project>/live.md`.**
   **Reviews come before new work.** List everything from earlier runs that still
   waits on the user (decisions, drafts to send, branches to review). A plan that
   builds on an unreviewed item, or that adds items while that pile is large, is sent
   back: the brief asks the user to clear or drop the pile first. The plan holds only
   as many items, stretch items included, as the user can review in one sitting.
3. **Preflight.** For every item, check what it needs and that it can be
   reached:
   - each service it reads from is signed in, or has a named fallback or "skip";
   - every input it needs is present locally;
   - the working tree is clean, and the base commit is noted;
   - disk space is enough for what it will write.
4. **Count shared limits.** For anything the plan lets the run consume (jobs,
   quota, spend), count current use against the limit and confirm the run's
   budget fits.
5. **Know the way out.** Settle the one path by which results leave this
   machine (normally the notes sync). Settle where an alert goes if something
   scheduled breaks while nobody is watching.
6. **Prove the fence.** If the run depends on the harness blocking publish,
   push or send commands, run one harmless blocked command and confirm the
   harness refuses it, not the agent. A file-system sandbox does nothing to
   stop network writes. Also read the permission settings: with no deny rules,
   only interactive prompts stand in the way, and an unattended run either
   stalls at the first one or has no fence at all. Propose deny rules for every
   submit, publish and send command in the brief.
7. **Report what could not be verified.** A check that returned nothing, with
   no positive control, is "not verified", not "none". Name each one in the
   brief with what is needed to settle it.
8. **Confirm the scope and wait for "go".** Show the user one short brief: the
   items in order with their "done when", every approved write over the
   network, what each item stops before, the window and when results are
   expected, and the preflight results. Their "go" is the last interactive
   moment. Any change they make is written into the plan entry first.

Anything that fails in steps 3 to 6 drops its item, and the reason goes in the
brief and the report.

## Access: read freely, write locally, everything else only by name

| Kind | Rule |
|---|---|
| **Reading** | Always allowed: files, repositories, logs, dashboards, databases (read-only), job status, documentation. |
| **Local writes** | Allowed inside the run's worktrees, the run's scratch space, and the notes. Nowhere else. |
| **Writes over the network** | Only those the plan names for this item, exactly as named and no more often. That covers pushing, uploading or saving a change to a server, starting, re-running or cancelling jobs, database and storage writes, changing shared configuration, and anything a person would receive. Anything not named is parked as a question. |
| **Speaking as the user** | Never. Messages, comments, tickets, reviews and mail are drafted into the report for the user to send. |

The only network write that never needs naming is the notes sync, because it
is how results reach the user.

### Never, even locally

- Delete anything outside the run's own worktrees and scratch, or delete with a
  path built from a variable. List leftovers in the report instead.
- Rewrite git history, force anything, or touch `main` or any branch the run
  did not create.
- Change the machine: shell profiles, scheduled tasks, services, installed
  packages, or system settings.
- Read, print or copy a credential into a log, a file or the transcript.
- Point a test or cleanup at the user's real instance of anything (their
  terminal server, their database, their running jobs). Use an isolated one.
- Run anything that can wait on a prompt. Pass every answer up front. If a step
  stops for input anyway, kill it, log it, and move on.

### When the plan does approve a network write

- **Check before the write, not after.** Every guard that could stop the write
  runs first. A check that fires once the damage is done is a report, not a
  guard.
- **Snapshot, confirm, write, confirm.** Save the current state, check the
  snapshot matches what is live, write, then check the result.
- **Bring inputs up to date first.** Anything that ships whole files must be
  rebased or synced to head, or it silently undoes other people's work. Pass
  every target explicitly; never rely on a default client, workspace or branch.
- **Confirm it was accepted.** A tool that printed an ID and exited cleanly has
  not proved the receiving system took the work. Poll until that system says so.
- **Before pausing shared automation, list what is queued**, and restore it
  afterwards.
- **Approvals with conditions are followed to the letter.** "Do X once Y
  happens" does not happen if Y does not. Leave X ready to run and say so.

## Each item

1. **Re-read the item** in the plan: its shape, approvals, "done when" and
   time box.
2. **Check for overtaking work.** If the item depends on someone else's change
   in flight, check its status first. If that change would make this item
   redundant, record it and move on.
3. **Plan the build.** Use `superpowers:writing-plans` to turn the agreed shape
   into steps. Anything bigger than a small fix gets this. Keep these step
   lists in the run's scratch space: they are working files, not notes or
   reports. Where the shape left a choice open, use the default written in the
   plan.
4. **Build it** on branch `run/<YYYY-MM-DD>-<HHMM>/<item-slug>`, in its own
   worktree (`superpowers:using-git-worktrees`), with
   `superpowers:subagent-driven-development` and
   `superpowers:test-driven-development`. **Local commits on these branches are
   allowed without review**, because nothing on them leaves the machine. That is
   the only exception to the commit review gate. Extend existing code rather
   than writing a second version of it. Follow the user's code rules and the
   project's conventions. Where superpowers and the user's rules disagree, the
   user's rules win.
5. **Verify it like a sceptic** (`superpowers:verification-before-completion`).
   - Run the tests for what changed, and the full suite once before calling it
     done.
   - Validate against everything the change will meet later: every variant a
     scheduled job builds, not just the one in front of you.
   - Dry-run changes to automation against the real system, not only against a
     test double.
   - A claim that something is absent needs a positive control or a raw read.
     A tool that fails quietly looks exactly like "nothing there".
   - Check how old a result is before calling it stuck or missing; some systems
     are just slow to publish.
   - Keep "could not reproduce" separate from "refuted", and mark a guess as a
     guess.
   - A failure that only shows up on your change is yours until shown
     otherwise.
6. **Out-of-scope findings are recorded, not fixed.** Anything noticed outside
   the item becomes a TODO or a note in the report.
7. **Log it** in today's dated note and on the live page as soon as it lands, and
   update the run report. Copy any evidence from systems that expire their
   logs into the report folder.
8. **Time-box it.** Every command that can hang gets a timeout. If an item has
   used twice its estimate, or the same failure has come back three times,
   stop. Record what was tried and what was learned, leave the branch, and
   move on.

When `superpowers:finishing-a-development-branch` offers to merge, push or open
a merge request, the answer in a run is always **keep the branch**.

**Order:** start the slowest external work first, so its results are in when
the user returns. Then the planned items, then the stretch items in order. If
time is left, run `adversarial-review` (change scope) on the riskiest finished
items. Fix confirmed findings that fall inside an item's shape, and report the
rest.

**When a call fails:** retry once. Then decide whether the failure is temporary
(rate limit, timeout, signed out) or permanent, and record the cheapest next
step that would work. Do not turn a single transient error into a question
for the user.

## The run report

Write `<notes>/projects/<project>/artifacts/<date>/unattended-run-report-<title>.md`, where `<title>`
is two to four lowercase words, joined by hyphens, that say what the run was about
(`nightly-drop-and-alerts`), not when it ran: no weekday, no "weekend", no time. The plan's
date and time go in the report's header. Every file that backs the report up (item
reports, diffs, comparison tables, saved logs, drafts) goes in one folder beside it,
`<notes>/projects/<project>/artifacts/<date>/unattended-run-<title>-evidence/`, so the report folder
holds one report and one folder, and the report cites each file by its path inside that
folder. Start the report when the first item starts, and update it after
each item, so that a run that dies still leaves a report. Write its index
before anything else lands in the folder, and keep scratch out of it. It is read
in one sitting, so keep it short.

1. **Bottom line**: two or three sentences on what landed, what needs the user,
   and anything that went wrong.
2. **Review first**: everything waiting on the user, from this run and from earlier
   ones, as checklist items: each decision with its options and a recommendation
   (in the form of an AskUserQuestion, so they can be answered together), each
   draft to send, each branch to review. The user clears this before any new work
   starts.
3. **Not done**: what was planned but did not happen, and why, so the gaps are seen
   before the successes.
4. **The items worked**, as a checklist (the review checklist format from the
   daily-notes rules): one checkbox item per planned item, with an ID and these
   lines: **Result** (`done`, `partial`, `stopped at gate`, `parked` or `not
   started`), **Moves** (the north star metric or guardrail it serves; an item
   that moves none says it is upkeep), **Where** (the branch name or report path,
   with the exact command to see the change, for example
   `git diff main...run/<date>-<time>/<item>`) and **Verified** (how).
5. **Parked**: work noticed during the run that was not added, because no
   north star metric or guardrail explains it, each with one line on why. The user
   drops it or promotes it; the run never adds it on its own.
6. **What moved**: any north star metric that changed, before and after, with
   its source. If nothing could be measured, say so.
7. **Not verified**: anything the run could not check against a live system,
   and every guess, labelled as one.
8. **Left behind**: files, branches, jobs still running, and when to look at them.
9. **Run log**: from "The plan is the anchor".

**End with a realign**, so the next plan starts from notes that match reality:

1. Run the light `daily-notes-hygiene` pass over the items this run touched.
2. Make sure every item's state on the live page matches the report, and that the
   TODOs the run uncovered are added. For everything the run left
   blocked, add or update its Blockers entry with its link and every blocker; a
   decision only the user can make is a TODO. Write anything the run learned
   the hard way into a lessons file, the one the daily-notes rules name for it,
   after reading that file.
3. Rewrite `## State` on the live page from live data, stamped with the date and
   time, and copy it into today's dated file.
4. Mark the plan entry `complete`, take the written plan's place out of State's **Plan** bullet, point
   the live page at the report, and run `daily-notes-sync`.

The review that follows feeds the next `plan-iteration`, whose first step
brings this report's outcomes back into the notes.

## When the user comes back

Start with the run report. When the user says "MR this" or "merge this" about a
branch, the normal commit and review rules apply again from that point: show
the diff and the message, and wait.
