<!-- ai-rules: order=20, default=on, prompt="Include the daily-notes rules, skill and reminder hook" -->

# Daily notes

An opt-in module. `ai-rules apply` includes this when `modules."daily-notes"`
is true in the config, which it is by default — the module declares `default=on`,
since including it only appends a section.

Take this repo and you inherit the notes discipline on its own: nothing here
depends on `misc.md`, which is notreese's general opinions and is off unless
you ask for it.

## Where the notes live — read this before anything else

**The notes directory is a per-machine setting. Read it from the config. Do not
assume `~/daily-notes`, and do not assume it is under your home directory at
all** — on at least one machine it is `/weird/path/home/<user>/daily-notes`.

```bash
python3 -c "import json,os;print(json.load(open(os.path.expanduser('~/.config/ai-notes/config.json')))['notes_path'])"
```

That path is `<notes>` everywhere below. If the file or the key is missing, fall
back to `~/daily-notes`. **Never go searching for a notes folder** — a machine
with a configured path elsewhere looks empty, and you will report "no daily notes
exist" about notes that do. That has already happened once: the config was right,
the rule said to read it, and the first lookup went to the default anyway.

`daily-notes-sync status` prints the resolved path along with everything else
about the setup, and changes nothing, if you would rather ask the tool.

## The layout — a project's files in its folder, a day's files in the day's folder

Two questions, two places. "Where does this project stand, and what do we know about it?" is answered in the project's folder. "What happened that day?" is answered in the day's folder. A new kind of file goes in one of the two; it never gets a new folder at the top.

```
<notes>/
  projects/<project>/
    live.md                      the live page: what is open right now
    lessons.md                   what this project taught: lessons and facts
    artifacts/<YYYY-MM-DD>/      reports, decks, plans and reviews, a whole version per day
  daily/<YYYY-MM-DD>/
    <project>.md                 the day's note: what landed, what was decided, who met
    transcripts/                 meetings, word for word
  lessons/
    general.md                   how to work, whatever the project
    tools/<tool>.md              what is known about one tool
```

**How to apply:** before creating a file, ask whether it belongs to a project or to a day. Work tied to no single project uses `general` as its project.

## Reading the notes (answering "where are we on X?")

These notes exist to be read, not only written. When asked what happened on a
project, what is in flight, or to pick up where something left off, **read them
before answering from the codebase or from memory** — they hold decisions and
blockers that no file in the repo records.

Where to look, in order:

1. **`<notes>/projects/<project>/live.md`** — the live "what is open right now" view.
   One file, usually the whole answer. Start here.
2. **The most recent `<notes>/daily/<date>/<project>.md` files** — what actually landed
   and when. Read a few days back, not just today.
3. **`<notes>/projects/` as a listing** — when the project name is uncertain, this
   is the list of every project with open work.
4. **`<notes>/projects/<project>/artifacts/<YYYY-MM-DD>/`** — the standing multi-file deliverables.
   List `projects/<project>/artifacts/` to see what exists; an open item that depends on a
   report links to it. Read the **newest** date folder that holds a report — that
   is the current version.
5. **The lessons files** — what has been learned and still holds:
   `<notes>/projects/<project>/lessons.md` for the project, `<notes>/lessons/general.md` for
   how to work on anything, and `<notes>/lessons/tools/<tool>.md` for a tool the work uses. Read the project's
   file and the general one together with the live page.

**Run `daily-notes-sync pull` first.** Another machine may have written since
this one last synced, and answering from stale notes is worse than answering
from none — it is confidently wrong. If the notes directory turns out not to be
a repository, read it anyway; it is still the notes.

**If you find nothing, say which paths you checked.** "No notes exist" and "no
notes for that project" and "the configured path is empty" are three different
answers, and only the first is ever surprising.

## Open items — the same fields on every item, a priority and a due date

Every item under `## TODOs`, `## Blockers` and `## In Progress` in
`projects/<project>/live.md` is a bullet whose first line is only its bold title, followed by
the same fields in the same order, one per sub-bullet. **No field is ever left out: one
that does not apply is written `N/A`.** The page is read by people and parsed by tools,
and a missing line cannot be told from a forgotten one.

| Field | Value |
|---|---|
| **Priority** | `High`, `Normal` or `Low` |
| **Due** | `YYYY-MM-DD`, or `N/A` |
| **Since** | the day the item was raised, as `YYYY-MM-DD` |
| **Link** | the full URL of its review, request or ticket, or `N/A` |
| **Done when** | how anyone can check it is finished |
| **Detail** | whatever else is needed to act on it, as text or sub-bullets, or `N/A` |

A blocked item carries four more, between **Done when** and **Detail**: **Checked**,
**Blocked by**, **Cleared** and **Next**. The live page section below says what goes
in each.

```markdown
## TODOs

- **Finish the auth migration on both services**
  - **Priority:** High
  - **Due:** 2030-01-15
  - **Since:** 2030-01-02
  - **Link:** https://tracker.example.org/issues/1234
  - **Done when:** both services accept the new token and reject the old one
  - **Detail:** N/A
- **Prune the backup directory**
  - **Priority:** Low
  - **Due:** N/A
  - **Since:** 2029-12-20
  - **Link:** N/A
  - **Done when:** nothing in it is older than 90 days
  - **Detail:** it grows on every install run, and nothing removes old copies
```

**Priority is how much it matters; Due is when.** `High` is what to pick up next,
`Normal` is real work that will happen, `Low` is worth keeping with no commitment.
There is no "urgent" level to write down. **An item is urgent when its Due is within 7
days or past**, and that is worked out when the page is read, so nothing is rewritten as
a date approaches. Something that is blocking a person today and has no deadline of its
own gets today's date as its Due.

**Sort order:** `High`, then `Normal`, then `Low`. Within a level, dated items first,
earliest first, then undated items, the one that matters most first. A new item goes at
its rank, never at the end because that is the easy edit, and an item whose priority
changed moves to its new rank. Items that tie keep the order they were already in, so
re-sorting never churns a line that did not need to move. `## Blockers` and
`## In Progress` sort the same way. How the work went is told in the dated notes, not by
the order of the list.

**Dates are the mechanism, not decoration.** Convert "end of June" or "next Friday" to
a real date as you write it; a relative date in a note read three weeks later is worse
than no date at all.

**No brackets on an open item.** `- [ ]` is a task box in markdown. A viewer shows
anything else between the brackets as a ticked box, and one click on it rewrites the
line. A checkbox is for a list a person ticks (a review, a plan), and nowhere else.

**Surfacing — once per session per project, not once per prompt.** The first time
a session touches a project (reading its notes, writing them, or doing work that
belongs to it), surface that project's items whose Due is within 7 days or past.
Nothing else, and not again in that session unless something changes or I ask for it.

**How to apply:** write every field whenever you add an item to the live page, and when you
touch any item in one of those lists, re-sort that whole list before saving. When a date
comes up in conversation ("the migration is the 15th"), put it in the item's Due right
then.

**Open items live only on the live page — a dated file never lists them.** These fields
apply to `projects/<project>/live.md` alone. An older `daily/<date>/<project>.md` may still hold a
`## TODOs` section: it is history, it says nothing about what is open now, and it is
never edited. Reconcile the live page, never the archive.

## Notes have to open cleanly in a markdown viewer

The notes are read in a markdown viewer as well as in a terminal, and several
ordinary characters mean something to it. Text that trips one of these is hidden or
turned into something else, with no error:

| Written as | What the viewer does | Write instead |
|---|---|---|
| a bare `<project>` or `<date>` | reads it as a tag and hides it | put it in backticks, or write the real name |
| anything but a space or `x` inside `- [ ]` | shows a ticked box | only `- [ ]` and `- [x]`, and only on a list a person ticks |
| `#name`, such as a chat channel | makes it a tag | backticks |
| two `$` on one line | renders what is between them as maths | backticks, or the word |
| `*` in a file pattern such as `*.md` | starts italics | backticks |
| double square brackets around text | makes it a link to a page | never in prose |
| `---` as the first line of a file | reads what follows as properties | start with the title |
| a paragraph or a bullet broken across several lines | shows every break, so lines end after two or three words | one paragraph, one line; one bullet, one line |
| a table with no blank line above it | shows the rows as plain text | a blank line before and after every table |
| a date or a remark after a heading's name | puts all of it in the outline and the heading | the heading holds its name only; the rest goes on the line below |

**How to apply:** anything that is a path, a pattern, a placeholder, a command or a
name with a symbol in it goes in backticks. After writing a note, look for the
characters in the first column above that are not inside backticks.

## What the two files look like — and nothing else goes in them

Both files have a fixed shape. A page that grows its own sections, an introduction or a
note beside a heading stops being readable by a person skimming it and by a tool parsing
it, and it is the first thing to look broken in a viewer.

**The live page, `projects/<project>/live.md`:**

```markdown
# recipe-app

**Owner:** Sam

## North Star

### Motivation

The shopping list is wrong whenever two recipes share an ingredient, so people fix it by hand.

### Vision

Nobody edits the shopping list by hand.

### Scope

Planning a week of meals and making one shopping list from it. Nutrition advice is not part of it; `pantry-app` has that.

### Metrics

| Metric | Baseline | Target | Why that target |
|---|---|---|---|
| Lists needing a hand fix | 4 in 10, 2030-01-10, counted on 10 saved weeks | 0 | the list is what people use |

### Guardrails

- Never drop an item to make the list shorter.

## State

2030-01-15 16:40 CET

- **Where it stands:** the list adds up shared ingredients and leaves out what is in the cupboard. Sorting by aisle is not started.
- **Working:** adding up shared ingredients; leaving out cupboard items.
- **Not working:** one food under two names still gives two lines.
- **Numbers:** lists needing a hand fix, 1 in 10 (counted 2030-01-15 on 10 saved weeks).
- **Plan:** get the list right for a full week of meals before adding anything new.
- **Next:** show one food under one name; then ask Priya which units recipes use.

## Blockers

None.

## In Progress

- **Show one food under one name**
  - **Priority:** High
  - **Due:** N/A
  - **Since:** 2030-01-14
  - **Link:** N/A
  - **Done when:** "scallion" and "green onion" give one line
  - **Detail:** N/A

## TODOs

None.

## Reference

- **Aisle map:** https://files.example.org/aisle-map
- **Also called:** `shopping-list` (its name until 2029-11-02), `recipes` (the repository's name)
```

**The dated note, `daily/<date>/<project>.md`:**

```markdown
# recipe-app - 2030-01-15

## State

2030-01-15 16:40 CET

- **Where it stands:** the list adds up shared ingredients and leaves out what is in the cupboard. Sorting by aisle is not started.
- **Working:** adding up shared ingredients; leaving out cupboard items.
- **Not working:** one food under two names still gives two lines.
- **Numbers:** lists needing a hand fix, 1 in 10 (counted 2030-01-15 on 10 saved weeks).
- **Plan:** get the list right for a full week of meals before adding anything new.
- **Next:** show one food under one name; then ask Priya which units recipes use.

## Plans

None.

## Accomplishments

- **Cupboard items are left off the shopping list**
  - **When:** 14:10 CET
  - **What:** rice already at home no longer appears on the list.
  - **Metric:** lists needing a hand fix, 4 in 10 -> 1 in 10 (counted on 10 saved weeks)
  - **Scope:** the list builder only. Saved recipes were not changed.
  - **Where:** https://tracker.example.org/changes/4830
  - **Checked:** built the list for each of the 10 saved weeks and read every one.
  - **Not done:** half a bag of rice still counts as none.

## In Progress

- One food under one name: the name table matches two names for one food. Plurals still give two lines.

## Notes

- **Decided: a part-used packet counts as none for now**
  - **When:** 11:20 CET
  - **Who:** Sam
  - **Why:** the cupboard list holds no amounts yet, and buying one too many costs less than running out
  - **Replaces:** N/A

## Meetings

None.
```

The rules for both:

- **The first line is the title and nothing more:** `# ` and the project's name as it is in the file name, and for a dated note ` - ` and the date. On the live page the next line names the owner, and then the first section. There is no introduction.
- **Exactly these sections, with exactly these names, in this order, all of them present.** A section with nothing in it says `None.` A part of the north star nobody has written says `Not written yet.`
- **No other section.** The one exception is `## Reference` on the live page, always last and only when needed, for standing facts that are not open items: a link, a host name, how to run something. What was resolved, settled or handed off is history, and goes in the dated notes or a report. What was learned goes in a lessons file.
- **A project's other names are a line under `## Reference`.** It starts `**Also called:**` and gives each name in backticks with what it is: an old name and the day it was renamed, a repository's name, a ticket prefix. A project that was split says so the same way, on a `**Split:**` line, on every page the split touches. A name is looked up against these lines, so one project is never started twice under two names.
- **A heading holds its name only.** The time State was written goes alone on the first line under the heading, then a blank line, then the bullets.
- **The line under the live page's title names the owner:** the one person answerable for the project. It is `**Owner:**` and a name. When parts of the project have different owners, each name is followed by its part. When nobody has said, it is `Not written yet.`
- **The north star has five parts, each under its own `###` heading, and nothing else:** Motivation (what problem this solves), Vision, Scope, Metrics and Guardrails. Together they say what the project is, so nothing else on the page describes it. When the north star was agreed, and by whom, is a `Decided` entry in that day's dated note.
- **An older file is not rewritten to fit.** A dated note from before this shape stays as it is; a live page is brought into shape when it is next tidied.

**How to apply:** when you create either file, copy the shape above and fill it in. When you are about to add a heading that is not in it, the content belongs in one of the sections that is, or in a report.

## What was learned — lessons and facts, in running files

A lesson or a fact is not tied to a day, so it does not go in a dated note. It goes in one running file for the thing it is about, where it is read before the next piece of work and added to when it comes up again. Written into the day's note, the same lesson is written again a month later by someone who never saw the first one, and nothing shows that it was not followed.

**A lesson is something to do. A fact is something that is true.** "Match the units before adding amounts" is a lesson. "The cupboard list is refreshed on Sundays only" is a fact.

**Neither is a decision.** A decision is a choice between options that someone made on a day, and it could have gone the other way; it is a `Decided` entry in that day's note. A lesson is what to do because something went wrong without it.

**Three places. File an entry by what it is about, never by which project was open when it came up.** Ask these in order and stop at the first that fits:

1. **Would it be of no use if this project ended tomorrow?** It is about the project: its code, its data, its people, its own setup of a tool. It goes in `<notes>/projects/<project>/lessons.md`, in the project's own folder.
2. **Is it about one tool, and true in any project that uses that tool?** It goes in `<notes>/lessons/tools/<tool>.md`.
3. **Otherwise it is about how to work,** whatever the project or the tool, and it goes in `<notes>/lessons/general.md`.

| Entry | Kind | File |
|---|---|---|
| Match the units before adding amounts | lesson | `projects/recipe-app/lessons.md` |
| The cupboard list is refreshed on Sundays only | fact | `projects/recipe-app/lessons.md` |
| Save a copy before sorting a sheet | lesson | `lessons/tools/spreadsheet.md` |
| The spreadsheet drops a leading zero when it imports a file | fact | `lessons/tools/spreadsheet.md` |
| Count a thing before saying how many there are | lesson | `lessons/general.md` |

**A tool's file name comes from the names already in use.** List `lessons/tools/` first. If the tool has a file, use it. If not, the name is the tool's everyday name in lower case. One tool under two names splits what is known about it, the same way a project under two names does.

**Every file has the same shape:** the title, then `## Lessons`, then `## Facts`, both present, `None.` in one that is empty.

```markdown
# recipe-app

## Lessons

- **Match the units before adding amounts**
  - **Do:** convert both amounts to grams, then add
  - **Why:** cups and millilitres were added as if they were the same, and the list asked for 3 of something
  - **Applies when:**
    - 2030-01-15: adding amounts from two recipes
    - 2030-01-22: taking what is in the cupboard off what a recipe needs
  - **Missed:**
    - 2030-02-03: grams and ounces were added on the weekly list
  - **Related:** N/A
  - **Changed:** N/A

## Facts

- **The cupboard list is refreshed on Sundays only**
  - **What is true:** something bought on a Monday is not on the cupboard list until the next Sunday
  - **How we know:** read the refresh schedule, and saw Monday's rice missing on Wednesday
  - **Checked:** 2030-01-20
  - **Changed:** N/A
```

A lesson:

- **One lesson is one action.** The test for "is this the same lesson" is "would I do the same thing?" If yes, it is the same lesson, and the new circumstance goes under its **Applies when**. If no, it is a different lesson, even when it came up in the same place, and each names the other under **Related**.
- **The title says what to do. Do** says it exactly. **Why** is what went wrong without it, in a sentence. None of the three carries a ticket number, a person's name or the date; the story is in the dated note for the first day under **Applies when**.
- **Applies when** is a list, one line for each kind of situation it has come up in, with the day. Write the kind of situation, not the incident. The first line is the day the lesson was learned.
- **Missed** lists each day it happened again although it was written down, with what happened, or is `N/A`. A miss means writing it down did not work, so the lesson has to become something that enforces it: a rule, a hook, a check, or a fix in the code. It moves to the top of the list, and it is the first thing the next tidy proposes.
- **Related** names the lessons near it by title, with the file when it is another file, or is `N/A`.

A fact:

- **What is true** is the behaviour, in a sentence. **How we know** is what was read or run. **Checked** is the day it was last read from the live thing, as `YYYY-MM-DD`. A fact with an old Checked about something that changes is suspect: read it again before relying on it.

Both:

- **Read the file before adding to it, and search every lessons file, the projects' and those under `lessons/`, for the same action or the same fact.** One that is already there is added to, never written a second time.
- **A new entry goes at the top of its section.**
- **A lesson leaves when something enforces it,** and that day's dated note says what does. A list that only grows stops being read.
- **When they are read:** the project's file and `general.md` the first time a session touches the project, together with the live page; a tool's file the first time a session uses that tool. A file that does not exist yet means nothing has been written for it.
- **An older dated note's `Learned` lines are history** and stay where they are.

**Changing an entry.** There are four cases, and each has one action:

| What you found | What to do |
|---|---|
| The same thing, in a new kind of situation | a lesson gets a line under **Applies when**; a fact gets a new **Checked** day |
| It is different somewhere else, and the old entry still holds where it was | write a new entry and leave the old one alone |
| The old entry no longer holds, because the thing itself changed | rewrite the entry in place and fill in **Changed**; that day's note gets a `Note` |
| The old entry was never true | rewrite the entry in place and fill in **Changed**; that day's note gets a `Corrected` entry |

- **Never change an entry from memory or from one sighting.** Before a fact is rewritten, read or run again what its **How we know** line says. If that still gives the old answer, the fact is right and what you saw is a different situation, which is the second row. A lesson is the same: one time it did not fit is a new line or a new lesson, not a reason to rewrite it.
- **Changed** is the last field of every lesson and every fact. It holds the last change only: the day, what the entry said before, and why, such as `2030-02-01: said "Sundays only"; the refresh moved to daily`. It is `N/A` on an entry that has never been rewritten. Each change replaces the line, so an entry never carries a history, and a reader who remembers the old version can see it was changed on purpose.
- **An entry says what is true now.** How it came to be known is the story in the dated notes.

**Where each thing goes.** One home for each, so nothing is written twice and nothing is looked for in two places:

| What you have | Where it goes |
|---|---|
| Something to do differently next time | a lessons file, under Lessons |
| How a tool, a system or the project behaves, found by reading it or the hard way | a lessons file, under Facts |
| Where something is, or the command that runs it: a link, a host name | the live page, `## Reference` |
| Something that was true on one day: an outage that ended, a message that bounced | the dated note, a `Note` |
| A choice that was made | the dated note, a `Decided` entry |
| Something written or said earlier that was wrong | the dated note, a `Corrected` entry, and the lesson, fact or live page fixed in place |
| Someone's exact words | the dated note, a `Quote` |
| Work that landed, or something found out by a piece of work | the dated note, an Accomplishment |
| Something still to do | the live page, an open item |

**How to apply:** when something surprises you or costs time, ask whether it is something to do, something that is true, or only something that happened today. Then ask the three questions above to pick the file, read that file, and add to an entry or write a new one.

## Daily notes upkeep (nudge after a big task)

After finishing a **substantial task** — a feature/fix that lands, a non-trivial investigation or root-cause, a commit/MR/merge, a meaningful decision — record it in my daily notes. This is for milestones, not every turn: skip small/trivial steps and pure Q&A.

**Log it the moment it lands — same response, no batching.** The instant a piece of substantial work completes (the fix works, the image/commit/MR is pushed, the root cause is nailed, the call is made), write the daily-note entry *in that same turn*, before moving on to the next thing or ending the response. Do NOT save it for "later" or "at the end" — deferring is exactly when it silently drops, because in a long multi-turn task the live work always wins and the log never happens. If one effort lands in pieces across several turns, log each piece as it lands.

**End-of-turn self-check (whenever work landed this turn):** before finishing the response, ask: *did substantial work complete this turn, and is it already in today's `daily/<date>/<project>.md` Accomplishments (with the live page reconciled)?* If not, add it now — don't end the turn until it's recorded. If the user ever has to ask "did you log that?", that's a miss this check exists to prevent.

**Layout:** `<notes>/daily/<YYYY-MM-DD>/<project>.md` (not under `~/Documents` — that folder is macOS TCC-protected, which blocks agents/tools that lack a per-app grant, silently so in non-interactive runs) — `<YYYY-MM-DD>` is today's local date (compute it, e.g. `date +%F`); `<project>` is the project being worked on (git repo / working-dir name, e.g. `recipe-app`). One file per project per day. For work **not tied to a single project** — general tooling, automation, workflow/settings changes, the notes system itself — use `general` as the `<project>` (i.e. `<notes>/<YYYY-MM-DD>/general.md`). That kind of meta-work is an accomplishment in its own right and gets recorded there, not crammed into a project's file.

**Reports:** a large multi-file deliverable is not a daily note. It lives at
`<notes>/projects/<project>/artifacts/<YYYY-MM-DD>/` — `<project>` is the name of
the project's folder, and the date is the day the version was written. Reports are **not**
transcripts; `transcripts/` stays meeting-only.

Grouped by project so a project's reports sit together, and by date so each version
stays whole. Before this layout, one report ended up spread across two date folders
citing its own sibling by two paths, and another filled with `-v2` / `-v3` copies of
the same document because there was nowhere else for the next version to go.

- **A multi-file report keeps all its files in one date folder**, so they cite each
  other by bare filename and keep resolving.
- **Name files for the report** (`<report>-00-index.md`, `<report>-findings.md`), since
  several reports can land in one project on one day.
- **Updating a report: copy its files from the newest date folder that holds them into
  today's folder and edit the copies.** A second update the same day edits today's copy
  in place.
- **One file per report per day, edited in place.** No `-v2`, no "kept unchanged" side
  copy, no second file for a revision, unless the user says to keep one: git carries the
  history. A new file is for a different report (another audience, window or kind), never
  for another version of this one.
- **Never edit an older date folder unless explicitly asked.** It records what the
  report said on that day — history, like a dated note.
- Do not rename files when copying forward or moving a report in — the
  cross-references depend on those names.
- **There is no index of reports, and no standing pointer to the newest one.** The
  folders already say project, date and file; a report says what it is in its opening
  lines; and the dated note records that it landed, with its path. An open item in
  `projects/<project>/live.md` that depends on a report links to it like any other link. An
  index kept by hand repeats the dated notes and drifts from them.

**Reports that end in decisions or fixes use the checklist format.** A digest of
things to decide, a review's findings, a plan: each is worked through over a day with
an agent, so it is a list to tick off, not prose to read once. Wall-of-text preambles
and wide tables with a cramped last column are how these became unreadable.

- **Title says what it is.** No weekday, no "tomorrow", no "weekend run"; the date and
  the time, with the zone, go in the header table. Run type (attended or not) is not
  part of the title.
- **Header as plain `Label: value` lines, not a table, then a summary of at most three
  sentences.** The lines are *Written*, *Last updated*, *Covers* (what was reviewed,
  and its commit or version) and *Progress* (`N of M done`). Sources go in a *Sources*
  list at the end. The checklist is read top to bottom, so there is no separate "start
  here" list.
- **Every item is a checkbox with a stable ID** (`A1`, `B3`), an imperative title, and
  the same seven lines under it, in this order:
  - **Context**: what it is, what goes wrong, and anything else needed to understand it
    without opening another file.
  - **Time**: an estimate of the work, said to be an estimate.
  - **Decision**: one checkbox per option, the recommended one first and marked
    `(recommended)`, then a last `- [ ] Other:` left empty for an answer of the user's
    own. Every item has this list, and the blank is never left out, even when the
    options look complete. The user ticks an option or fills in the blank; the item's
    own checkbox is ticked when the item is done.
  - **Recommendation**: what to do, and why.
  - **Done when**: how anyone can check it is finished.
  - **Severity**: one word from a scale the page defines near its top, and a few words
    on why.
  - **Touches**: what kind of thing the work changes (code, tests, docs, settings, a
    database, a live system), so the size and risk of saying yes are visible.

  ```markdown
  - [ ] **A1 Stop the shopping list from listing one ingredient twice**
    - **Context:** when two recipes both need eggs, the shopping list shows eggs twice
      instead of adding them up. Whoever shops from it buys too few or adds it up by hand.
    - **Time:** about an hour (estimate).
    - **Decision:**
      - [ ] Add the amounts together when the ingredient and the unit match (recommended)
      - [ ] Keep them apart and show which recipe each line is for
      - [ ] Other:
    - **Recommendation:** add them together. It is what a person writing the list by
      hand would do, and it needs no new screen.
    - **Done when:** two recipes with 2 and 3 eggs give one line that says 5 eggs.
    - **Severity:** Medium. The list is wrong, but nothing is lost.
    - **Touches:** code, tests.
  ```

  Paths, line numbers, links and other evidence go in a *Where to look* list near the
  end, by item ID, so the items stay readable. Each group heading gets one sentence
  saying what the group is.
- **Write it so anyone can follow it.** Plain words and short sentences. No jargon, and
  no names coined during the work; a term the page cannot do without is explained in a
  short word list at the top. If the user would have to reword an item to understand
  it, the item is not finished.
- **Prefer lists to tables.** A table is for short, comparable values only: at most
  four columns, no `#` column (the ID lives in the item), no cell longer than a short
  phrase. A name with a link, or anything longer, is a list item.
- **Most recommended first.** Sort the items by how strongly you recommend doing them, the strongest first, and say at the top of the page that this is the order. Severity is a line on each item, not the order. An item with a deadline and nothing to fix (a plan to agree, a draft to send) goes first. Every item of new work says which north star metric or guardrail it serves; work that serves none goes under a *Parked* group and is not added to the list.
- **After the items come *Settled*, *Not checked*, *Where to look* and *Log*.** Leave a
  place for what the template did not expect, such as an *Added later* group.
- **Working through it is the point.** When an item is finished, in the same turn:
  tick it, add one line to the *Log* (time, what changed, a link), and update
  *Last updated* and *Progress*. Do not reorder, merge or drop items the user has not
  dropped, so the day stays on the list; new work goes under *Added later* with its
  time. A skipped item is ticked with the reason beside it.

**Pick the right project (every update):** before writing any of these files, decide which project the work actually belongs to — do NOT assume it's the session's origin project. A session that started on one project (e.g. recipe-app) may turn to a different project, or touch several at once. File under the matching `<project>.md` (or `general.md`); if the work spans a group of projects, update each one's files. That is *which* project; step 2 of the procedure below is what it is *called*, and both have to be right.

**The live page:** `<notes>/projects/<project>/live.md` is the single "what's open right now" view for each project. It holds no Accomplishments (those are the dated history), and these sections, in this order:
- `## North Star` — the problem the project solves and the end state every TODO works toward. Agreed with the user at the start of each `plan-iteration` and changed nowhere else.
- `## State` — what is true of the project right now, for someone who has thirty seconds. The date, time and time zone it was written, alone on the first line, then exactly these six bullets, in this order, each one line of at most two sentences:
  - **Where it stands:** the project in a sentence or two.
  - **Working:** what someone can rely on today.
  - **Not working:** what is broken or degraded today, or `Nothing known.`
  - **Numbers:** the north star's metrics as last read, each with the day it was read, or `Not measured yet.`
  - **Plan:** what the project is driving at right now, in one sentence: the current goal or phase, such as "get the list right before adding anything new". When a written plan is active, its place follows in brackets: `(written plan: daily/<YYYY-MM-DD>/<project>.md, Plans, HH:MM)`.
  - **Next:** the next one to three things to pick up, in order, each named by what it is. Never a pointer such as "the first In Progress item": a reader should not have to scroll to learn what comes next.

  What keeps it short:
  - **It is rewritten whole, from the live facts, every time.** Never add a bullet, and never edit one bullet and note when: a State with "rewritten on" in it has stopped being a State.
  - **Present tense only.** A sentence about something that happened (merged, shipped, read, sent, decided) is an Accomplishment or a `Decided` entry in the dated note. The test for every sentence: *is it true right now, and would it still be worth saying next week if nothing changed?*
  - **Nothing a reader has to look up.** No commit, review, build or ticket number, no path, and no date except the one on the first line and the day a number was read. Those belong to the item or the dated note the sentence is about.
  - **Nothing that has another home.** An open thing is an item in one of the three lists. A standing fact (where a file lives, how to run something) goes under `## Reference`. A report is linked from the item that depends on it.
  - **About 120 words in all.** A State that is longer is carrying history.

  A copy goes into that day's dated file, so states can be compared over time.
- `## Blockers` — **one entry per blocked item**, sorted like the TODOs, with all ten fields (bullets, never a table, so it stays readable):
  ```markdown
  - **Sort the shopping list by aisle**
    - **Priority:** High
    - **Due:** N/A
    - **Since:** 2030-01-14
    - **Link:** https://tracker.example.org/issues/4821
    - **Done when:** the list follows the shop's aisle order
    - **Checked:** 2030-01-15 09:10 -- no aisle map in the shared folder yet
    - **Blocked by:**
      - Priya: the aisle map, asked 2030-01-14
      - the unit table has to land first: https://tracker.example.org/issues/4790
    - **Cleared:** N/A
    - **Next:** build the sort once the map is here
    - **Detail:** N/A
  ```
  **Checked** is when the facts were last read from the live system and what was read. **Blocked by** names each person, team or item it waits on, what is needed from them and when it was asked. **Cleared** lists the blockers already out of the way, with the date. **Next** is what happens once the last blocker clears.
  - **List every blocker.** An item is blocked until the last one clears; getting past one is not unblocking it. When a blocker clears, move it to Cleared, then re-read the item's own description, every other ask made for it, and what it depends on before saying it is unblocked. A dependency on another item is a blocker, and that item's entry says what it unblocks.
  - **Blocked means waiting on someone or something outside your control.** A decision only you can make is a TODO, not a blocker.
  - **Checked** says when the facts that go stale (who has voted and whether a vote is stale, a ticket's status) were last read from the live system. An old Checked on a fast-moving fact makes the entry suspect.
  - The entry stays until the item lands or is dropped; then it leaves, and the dated Accomplishment that records the outcome keeps the link. Every item waiting on a review, request or ticket carries its **full URL**; an entry with no live link is either not a blocker or is missing its link.
- `## In Progress` and `## TODOs` — one entry per item, with the six fields every open item carries: **Priority**, **Due**, **Since**, **Link**, **Done when** and **Detail**. An entry carries what is needed to act on it, under **Detail**, and is not cut down by hand; the hygiene pass moves accumulated history into the dated notes and leaves a pointer. An In Progress item that something will be built for carries its **shape** as sub-bullets of **Detail** — purpose, what gets built, what it reuses, what is not built, the decisions, and how we will know it is done — so working on it together and an unattended run build the same thing. When a written plan is active, State's **Plan** bullet names it in brackets: `(written plan: daily/<YYYY-MM-DD>/<project>.md, Plans, HH:MM)`.

**One home per item.** Every open item lives in exactly one of `## In Progress`, `## Blockers` or `## TODOs`, and moves between them as its state changes: not started is a TODO; being worked on is In Progress; waiting on something outside your control is a Blocker, and it returns to In Progress when the last blocker clears. Moving an item is cutting and pasting its entry, which keeps its link and its pointer to history; an item that becomes blocked gains the four blocker fields, and loses them when the last blocker clears. An item that is finished or dropped leaves the live page altogether and is recorded in the dated file for the day it finished, as an Accomplishment (or, for a drop, a note of the decision); the live page never keeps a completed item, ticked off or not.

**Capturing TODOs (any session, any project — this is global):** Whenever you raise, change, or finish a TODO in conversation — *not only* when a big task completes — immediately reflect it in that project's `projects/<project>/live.md`, filed under the right project. Today's dated file gets no copy: a TODO written there is never read again and does not say what became of the item, and the live entry's **Since** line already carries the day it was raised. This whole notes system is global across all sessions and projects: a TODO about a different project (even one raised mid-session here) is captured under *that* project, not the session's origin project.

**Procedure, every time:**
1. **Run `daily-notes-sync pull`.** These notes are shared between machines, so the file on this one can be stale before you open it. It commits nothing, so it is safe at any point. If it names a file you are about to write, re-read that file and reconcile — do not overwrite it with what you had in mind before you knew.
2. **Resolve the project name against the names already in use — never invent one without looking.** List `<notes>/projects/` and the recent folders under `daily/` first, and search the live pages for the name: `grep -l -i '<name>' <notes>/projects/*/live.md`. A page that lists it on its **Also called** line, under `## Reference`, is that project: the name is an old or other name for it and is never used for a new folder, even when a working directory, ticket or earlier transcript still carries it — file the work under the project's own name. If the work belongs to a project already logged, use *that* name exactly, even when another spelling reads better. Only create a new project folder when nothing there is this project.
3. Ensure today's folder under `daily/` exists (create it if missing). Open the project file if it exists; otherwise create it with the headings below.
4. **Read the whole file first** to get the full picture before writing.
5. **Reconcile to keep it accurate:** move any item whose state changed into the right section — a TODO we've started → In Progress; an item that is now waiting on something outside our control → Blockers, with every blocker listed; a blocked item whose last blocker cleared → In Progress; a TODO, In-Progress or Blocked item we've finished → leaves the live page and goes into Accomplishments.
6. Add or update the new work in the right section (update an existing entry in place, don't duplicate), then save.
7. **Run `daily-notes-sync`.** It pulls, commits and pushes. A note that never leaves this machine is not a note the other machines have.

**Links:** every merge request, review, bug and ticket gets its full URL the first time each entry mentions it — `https://tracker.example.org/issues/4821`, not a bare `4821`. A bare ID cannot be clicked, and an entry that needs a search before it can be acted on is an entry that waits.

**Why step 2 comes before everything else:** one project logged under two names (`dotfiles` and `dotfiles-ai`, `recipe-app` and `recipe_app`) splits its history in two, and neither half ever says so. The reconcile in step 5 then reconciles the *other* file — the new name's file has no open TODOs to contradict, so it reads as a clean project while the real one silently stops being updated. It is the one mistake here that looks more correct the longer it goes on.

**Sections (use these exact headings):** all of them, in this order; one with nothing in it says `None.`
- `## State` (first) — that day's copy of the live page's State, replaced through the day as it changes, so the last version is the day's closing state. Lets any two days be compared.
- `## Plans` — when a plan was written that day, one `### HH:MM — <together | unattended | together, then unattended> — active` entry per plan, written by `plan-iteration`. A plan names the In Progress items it covers, in order, and adds only what belongs to the plan: the window, the stretch items, and for an unattended stretch the approved writes over the network, what each item stops before, the limits, where alerts go, and how results leave the machine. It never restates an item's shape — that lives on the live page. When the plan is finished or replaced, its status changes to `complete` or `replaced by HH:MM`. That status line is the one thing a past day's file may have changed, so a plan that ran past midnight is closed where it was written.
- `## Accomplishments` — one entry for each thing that landed that day, was found out, or was done to a live system. The first line is only its bold title, which says what landed and holds no time, link or number. Under it, the same seven fields in the same order, `N/A` for one that does not apply. A correction of something written earlier is a `Corrected` entry under Notes, and something that only happened or was said is a `Note` or a `Quote`; neither is an accomplishment.
  - **When:** the time of day it landed.
  - **What:** what is true now that was not before, in a sentence or two; for a finding, what was found. If someone asked for it or approved it, say who.
  - **Metric:** the measurement the work moved, as before -> after, and where it came from. When it is one of the north star's metrics, it is named as the live page names it. `N/A` when nothing was measurable, and then **What** says what changed in kind. See the section below.
  - **Scope:** how far it reached and what it did not touch; for a finding, what was looked at.
  - **Where:** the full URL or the path of the change, the review, the run or the file.
  - **Checked:** how we know it works or is true: the test, the run, the reading.
  - **Not done:** what a reader might take as covered and is not.
- `## In Progress` — the day's record of work that has not landed yet: what was tried, what was found, what it is waiting on. Plain bullets with none of an open item's fields; may be longer. It is that day's story, not the list of what is open.
- `## Notes` — anything about the day worth keeping that is not one of the above. Every entry is a bullet whose first line is only its kind and its title, in bold, with its fields under it. There are four kinds and no other, so one search lists every entry of a kind: `grep -h -A5 -e '^- \*\*Decided: ' <notes>/daily/*/<project>.md` lists every decision. Notes from before this format open a decision with `**Decided (`.
  - `- **Decided: <the decision>**` — a choice that was made. Fields: **When**, **Who** (who decided), **Why**, and **Replaces** (the earlier decision this one overturns, with its day, or `N/A`). A decision goes here even when the day's Accomplishments mention the work, because an accomplishment is about what landed, not about what was chosen along the way.
  - `- **Corrected: <what is true>**` — something written or said earlier that was wrong. Fields: **When**, **What was said** (the words, and where they are), **What is true**, and **How we know**. When the wrong text is in an older file it stays as it is, and this entry is the record.
  - `- **Quote: <who, on what>**` — someone's exact words, kept because the wording matters. Fields: **When**, **Who**, **Where** (the chat, the meeting, the message), and **Words** (the words unchanged, as a block quote).
  - `- **Note: <what it is about>**` — anything else: a finding about that day, why something was hard, a thought to come back to. One field, **When**, then free text under it, as long as it needs to be.

  What was learned does not go here. A lesson or a fact goes in a lessons file; the section on what was learned says which one.
- `## Meetings` (**always the last section in the page**) — one recap for each meeting that day, under a `### ` heading that holds the meeting's name and nothing else. Under it, the same eight fields in the same order, `N/A` for one that does not apply. **Dated files only — the live page has no Meetings section.**
  - **When:** the time it started and how long it ran.
  - **Who:** who was there.
  - **Transcript:** the path of the saved transcript, or why there is none.
  - **Summary:** what the meeting settled, in two or three sentences.
  - **Decided:** the title of each decision, one per line. The decision itself is a `Decided` entry under Notes with the same title, so one search still finds every decision.
  - **Actions:** who does what, one per line. Each is also an open item on the live page.
  - **Discussed:** one line for each topic: what was said.
  - **Shared:** the links, files and commands passed around in the meeting or its chat.

**A dated file has no `## TODOs` and no `## Blockers`.** What is open lives on the live page and nowhere else; the dated file says what happened that day. An action item from a meeting is written onto the live page, and the recap names it.

**The When line is the time of day with its zone, such as `14:10 CET`.** The date is the file's. Work that took a stretch is `09:10 to 11:40 CET`, and a time nobody knows is `N/A`. Read the clock for it; never work it out from how long something felt.

**What the other entries look like.** The dated note above shows an accomplishment and a `Decided` entry. These are the rest:

```markdown
## Notes

- **Corrected: the unit table does not cover every recipe**
  - **When:** 16:05 CET
  - **What was said:** "every unit converts", in this file's Accomplishments at 14:10
  - **What is true:** it was shown on 10 saved weeks only
  - **How we know:** a recipe outside those weeks uses "a pinch", which has no entry in the table

- **Quote: Priya on the aisle order**
  - **When:** 10:05 CET
  - **Who:** Priya
  - **Where:** the team chat
  - **Words:**

    > The list should follow the shop's aisles. Start with one shop.

- **Note: why sorting by aisle is harder than it looks**
  - **When:** 15:30 CET

  Shops are laid out differently, and one food can sit in two aisles. Free text from here on, as long as it needs to be.

## Meetings

### Weekly planning

- **When:** 10:00 CET, 30 minutes
- **Who:** Sam, Priya
- **Transcript:** `daily/2030-01-15/transcripts/weekly-planning.md`
- **Summary:** agreed to sort the shopping list by aisle, starting with one shop. Priya will send that shop's map.
- **Decided:**
  - Sort the list by aisle, one shop first
- **Actions:**
  - Priya: send the aisle map
  - Sam: build the sort once the map is here
- **Discussed:**
  - **Aisle order:** shops are laid out differently, so start with one.
- **Shared:** the aisle map, https://files.example.org/aisle-map
```

## Put a number on it — Accomplishments carry metrics and scope

**Every Accomplishment that moved something measurable states the measurement, as
before → after with the delta.** "Made it faster" records nothing. "Cut the run
from 12h to 2h, −83%" records something still quotable a year later.

The measurement goes on the entry's **Metric** line, and how far the change reached
goes on its **Scope** line.

Shapes that work:

| Kind | Write it as |
|---|---|
| Time or duration | `12h -> 2h (-83%)` |
| Rate or percentage | `62% -> 97% uptime` |
| Breadth | `20+ components`, `2 regions -> 9` |
| Volume or size | `1.2 TB -> 150 GB (-88%)` |
| Defects | `7 found, 4 of them in paths that had been reporting success` |
| Throughput | `~40 runs/day -> ~400` |

Rules for the numbers themselves:

- **Give before AND after.** A lone "now at 97%" cannot be turned into a
  contribution later; `62% -> 97%` can.
- **Say where the number came from** whenever it is not obvious — measured,
  computed, or estimated. An estimate labelled as one is useful; an estimate that
  reads as measured is a claim that will get quoted back.
- **A range, a floor, or an order of magnitude beats a fabricated point value.**
  `20+`, `~3x`, `at least a day` are all honest. Inventing `23.4%` is not.
- **Round honestly.** Three significant figures is nearly always more than
  enough, and false precision reads as padding.
- **If nothing was measurable, say what changed in kind instead** — a capability
  that did not exist before, a failure mode that can no longer happen, a manual
  step that is now automatic. Never manufacture a metric to satisfy this rule.

**Why:** these notes are the raw material for status updates, handovers, reviews
and promotion packets, and by the time any of those gets written the numbers are
gone. "How much faster did that actually get?" is usually unanswerable six months
on, and the honest answer becomes a shrug — so the work reads as smaller than it
was. The number costs one clause at the time and cannot be recovered afterwards.

**How to apply:** when writing an Accomplishment, ask "what was it before?" If
there is an answer, it belongs in the line. And whenever a measurement surfaces
during the work at all — a timing, a row count, a pass rate, a size — capture it
in the note even when the entry is about something else. That is the moment it is
cheapest to record, and the last moment it is free.

### Scope — how far it reached, and the guardrails that keep it honest

**Say who and what a change affected, not only what changed.** A measurement says
how much moved; scope says how far it went. `2 regions -> 9`, `every caller of
the shared config`, `unblocked two people who had been stuck a week`. Without it,
a change touching one script and a change touching everything read identically.

The guardrails matter more than the field does, because scope is the part that
rots into self-promotion first:

- **State the reach you can point at, not the reach you can imagine.** "Everyone
  who uses it" is a claim; "the four callers that import it" is a fact. When the
  real number is unknown, write that it is unknown.
- **Count what was affected, not what could be.** Potential reach is a forecast.
  Label it as one or leave it out.
- **Second-order effects belong to whoever produced them.** That a fix later
  unblocked a launch is not your scope unless you did that part too.
- **Understate rather than overstate.** An entry that reads smaller than the work
  costs a little when it is read back. One that reads bigger costs the
  credibility of every other entry in the file.
- **"One file, one caller" is a legitimate entry.** Most work is small, and a
  notes file where everything is far-reaching is a file nobody believes.

**Why the guardrails and not just the rule:** the whole value of these notes is
that they are true. The moment an entry is written to impress rather than to
record, the archive stops working as evidence — including the accurate parts,
because nothing afterwards distinguishes them. An accurate small number survives
being checked; an inflated one loses the argument the first time somebody does.

**When to reach for the skill:** a meeting recap, a backfill, or anything
`daily-notes-sync` said that you did not expect — **invoke the `daily-notes`
skill**. It carries the recap procedure, transcript saving, the sync output
table, conflict handling, and the dating rules for work you did not watch
happen. Logging work that just landed needs nothing beyond what is above.
