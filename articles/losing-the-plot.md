![How I stop AI agents losing the plot](./assets/losing-the-plot-banner.svg)


## The problem

Give a coding agent a vague task and it will finish it. That's the problem.
It fills every gap you left with a decision of its own: where the code lives,
what happens on an error, which existing pattern to copy. Some of those calls
are fine. Some of them matter, and you only find out which when you're
reading a 21-file diff and trying to work out what you actually asked for.

So I split the work. Humans settle the what and the how. The agent does the
code part, which it's a lot faster at than any of us, and pretty decent at.
What I want out of the arrangement is trust: in what the agent produces, and
in what it's building.

None of this is new. Spec first, small tickets, review the design before the
code: teams did all of this before AI. I'm not reinventing it. I'm adapting
it to how I want to work with an agent, and I've packaged it as a small repo you can copy:
[groundwork-skills](https://github.com/arielwolffe/groundwork-skills).

## What kept going wrong

Every rule in the workflow exists because something kept happening. Here are
the problems that made the structure worth having.

**Vague tasks meant the agent made its own calls.** Once there was a spec and
a plan in place, the agent stopped making its own decisions on important
things, because I wasn't giving it a vague task any more. That became the
first rule in [`AGENTS.md`](https://github.com/arielwolffe/groundwork-skills/blob/main/AGENTS.md#1-spec-before-code): no feature code
until the spec is approved.

**What I got drifted from what I meant.** With the spec in place, I'm not
seeing much divergence between what we started with and what we end up with.
That's an observation, not a measurement. More on that later.

**There was no fixed target.** So every task now has a `Goal:` line: an end
state, a command that proves it, and a file whitelist. It holds the agent to
the point of the task. It keeps it stuck on "this is what we want to
achieve". The format is in
[`task-format.md`](https://github.com/arielwolffe/groundwork-skills/blob/main/skills/generate-tasks/references/task-format.md).

**Decisions surfaced halfway through.** The standing rule is: if you don't
know, stop and ask me first. Doing the product thinking before the spec
helps too. It doesn't catch everything, and some things still get built and
turn out not quite right. Then you go back, update the spec and plan, and fix
it from there.

**The diffs were too big to digest.** One task is one merge request. It's not
a 21-file change, it's seven files, and I can still reasonably digest what
went in.

Then there were smaller problems. Each one is now a rule in
[`AGENTS.md`](https://github.com/arielwolffe/groundwork-skills/blob/main/AGENTS.md):

- **Copying the nearest file.** Asked to add something, the agent found the
  closest-looking existing code and copied it, including patterns we'd since
  moved away from. Now the Project conventions section names the code to
  copy, and the legacy code not to.
- **Docs that weren't true.** The agent wrote "today" instead of a date, or
  guessed one, and named files that didn't exist. The next session trusted
  those docs and was misled. Now every date comes from `date +%F`, and every
  file a doc names must exist or be marked `_(planned)_`.
- **Checks that checked nothing.** A test run reported a pass because its
  filter matched no tests at all, and the agent took that as success. Now it
  has to confirm a check actually ran against something before it reports a
  pass.
- **Code that nothing used.** A task added a helper "for a later task", and
  the later task did something else. Now there are "no unconsumed units":
  anything a task creates gets its first caller in the same task, or in a
  named next one.
- **Two docs for one feature.** Asked to extend a feature, the agent started
  a new docs folder instead of updating the existing one, so the same
  behaviour was described in two places. Now it searches the existing docs
  first, and asks if it can't tell which feature something belongs to.
- **The same correction, every session.** Each new session started from
  scratch, so I corrected the same mistakes again and again. Now corrections
  worth keeping go in "Rules learned" in
  [`AGENTS.md`](https://github.com/arielwolffe/groundwork-skills/blob/main/AGENTS.md#project-conventions), so every session starts with them.

## Three small docs per feature

Each feature gets one folder under `docs/`, with three files:

| File | Answers |
|------|---------|
| `spec.md` | What are we building, and how will we know it's done? |
| `plan.md` | How are we building it, and why that way? |
| `tasks.md` | What's in progress, what's next, and what's done? |

The [templates](https://github.com/arielwolffe/groundwork-skills/tree/main/skills/feature-spec/assets) give every spec the same
headings, so the agent always knows where to look.

There's one living spec per feature. When requirements change, the spec and
plan are updated in place, and a new row in the plan's Key decisions table
records what changed and why. There's never a `spec-v2.md`, so the agent
never has to replay versions one to eight to work out what's true.

The `Goal:` line is what holds it together. Here's one from the example:

> Goal: `GET /loans?status=open` returns only the caller's open loans,
> overdue first, proven by `cd server && npm test -- loans` exiting 0.
> Constraints: change only `server/src/loans/router.ts` and its test; don't
> delete, rewrite, or refactor unrelated code; add no new dependencies;
> `git status` shows only those two files.

It has an end state the agent can check, and a command it can run to check
it. Then come the four constraints that stop it wandering: the whitelist, no
unrelated refactoring, no new dependencies, and a clean `git status` to
prove the first three.

## The flow

```
brief ─▶ spec + plan ─▶ review ─▶ tasks ─▶ implement one task ─▶ review ─▶ commit
             ▲                                      │
             └──── update in place when things change ────┘
```

**1. Spec the feature by interview.** I start with a one-liner. The agent
reads the existing docs and rules, then asks me about the spec one section
at a time, sometimes offering multiple-choice answers. Anything I can't
answer yet goes into Open questions, with an owner. That's the
[`feature-spec`](https://github.com/arielwolffe/groundwork-skills/blob/main/skills/feature-spec/SKILL.md) skill.

**2. Generate tasks.** The agent breaks the plan down like we would have
written tickets before AI. Each task fits one session and one merge request,
and carries its own goal. That's
[`generate-tasks`](https://github.com/arielwolffe/groundwork-skills/blob/main/skills/generate-tasks/SKILL.md).

**3. Review the docs first.** For a new feature, the first merge request
contains only the docs, and the team reviews them. Review effort goes on the
spec and the plan: are we along the right lines? Is there anything we've
missed? If those are right, the tasks and code usually follow.

**4. Implement one task at a time.** The agent picks the next Backlog item.
If an open question blocks it, it stops and asks. Otherwise, it proposes a
plan and waits for my approval. Then it implements, lints, tests, runs the
Goal's proof command, checks `git status`, and updates the docs. I review,
and commit. That's [`implement-task`](https://github.com/arielwolffe/groundwork-skills/blob/main/skills/implement-task/SKILL.md).

**5. When the output is wrong, fix the cause.** If the task is wrong, then
fundamentally something in the spec and the plan is wrong, so fix those.
If it's just an odd function, correct the code directly. It really depends
on what the divergence is.

**6. When requirements change**, I rework the spec and plan with the agent,
and let the change ripple into the tasks.

**7. For a bug**, the agent fixes the code first, then updates any docs that
describe the behaviour. It doesn't write a spec first.
If the code works but the behaviour is fundamentally different to what you
expected, that's not a bug. It's a spec change.

**8. For a small change**, the docs and code can go in the same merge
request. That one's a preference.

## Walking through an example

The repo includes a worked example: [`example/`](https://github.com/arielwolffe/groundwork-skills/tree/main/example), one feature of
Shelfie, a made-up app for tracking a book collection. The feature is book
loans: record who you've lent a book to, see what's out, and get a reminder
when it's overdue.

The docs are a snapshot taken partway through delivery:

- **Merge request 1** was docs only: the [spec](https://github.com/arielwolffe/groundwork-skills/blob/main/example/docs/book-loans/spec.md),
  [plan](https://github.com/arielwolffe/groundwork-skills/blob/main/example/docs/book-loans/plan.md), and
  [tasks](https://github.com/arielwolffe/groundwork-skills/blob/main/example/docs/book-loans/tasks.md), with every task in Backlog.
- **Merge request 2** was the first task: the loans table and the create and
  close endpoints. It's under Completed.
- **Merge request 3** is in progress: the "Lend this book" dialog.

A few things worth noticing:

- **The spec's Goal is wide, and the task Goals are narrow.** The spec's Goal
  covers the whole feature, across `web/` and `server/`. Each task's Goal
  covers only that task, with its own whitelist.
- **One task is blocked.** The reminder job can't be picked up, because
  nobody has decided whether reminders repeat. That's an open question owned
  by product, and the task says so with a `Blocked by:` line. The agent
  won't guess.
- **Decisions have reasons.** The plan's Key decisions table explains why
  there's a partial unique index on open loans: it's enforced in the
  database, so a double click can't create two loans.

The [implement-task excerpt](https://github.com/arielwolffe/groundwork-skills/blob/main/example/implement-task-run.md) shows the
session for the dialog task. The human approves twice: once for the plan,
and once at the end in review. When approving the plan, the user redirects
the agent to the existing `Dialog` component instead of building a new one. It's a small
correction, and catching it at the plan stage is what makes it cheap.

## Why my own, not a framework

There are spec-driven frameworks you could adopt. I built my own, and I'd
encourage you to build yours, for four reasons.

**It's light.** It's literally three commands: the repo is three skills, one
rules file, and three templates. There's no package to install.

**It doesn't lock you in.** If a framework changes its document structure,
your agent is suddenly reading documents of a different shape. With your own
templates, the headings stay where they are.

**Your team has its own conventions anyway.** A long-standing team member
knows them. You'd want to train your agent the same way, and the Project
conventions section of `AGENTS.md` is where that goes.

**You can keep improving it.** If something doesn't work for you, change
it. The README's [Adapting it](https://github.com/arielwolffe/groundwork-skills#adapting-it) section says what's
safe to change and what the workflow depends on.

The docs aren't the whole story. It works because the agent also has
architecture docs, so it knows what the setup is, and rules I've added over
time. That's a caveat too: I've given it constraints over time that I may
not remember as well as it does.

## What still doesn't work

This is the part I'm least sure about, and the most interested in hearing
about.

**Nothing is measured.** I judge changes to the workflow by the quality of
the task output, and by whether the agent is making too many unguided
choices. There's no metric. One idea I haven't tried yet: classify each bug
as "the spec was missing something" or "the agent built something
different", and watch the ratio.

**Life after delivery.** This works well while a feature is in development.
How the docs survive after launch is the next thing to work out. One idea is
to end each feature with a reference doc of what exists and where.

**Which docs matter long term.** To me, the spec and the plan are the
artefact. When I presented this, someone argued the plan is throwaway, and
only the spec, the code, and the tests matter. I haven't settled it, and I
don't know which docs will still be useful eight months down the line.

**Feature boundaries.** There's no firm rule for when an extension to a
feature becomes a new feature. For now, a new feature's spec links to the
features it builds on. One suggestion I liked: a feature is whatever you'd
have to regenerate together.

**Upfront decisions are never complete.** Some only surface during the build.
The flow handles that by sending you back to the spec, but it doesn't
prevent it.

**Design.** The workflow is technical. It doesn't tell the agent what the UI
should look like. I'm experimenting with giving it design tokens and
component rules, but design output still needs a human eye.

If you've solved any of these, or think I've got one wrong,
[open an issue](https://github.com/arielwolffe/groundwork-skills/issues).

## Try it

1. Copy the folders in [`skills/`](https://github.com/arielwolffe/groundwork-skills/tree/main/skills) into your tool's skills
   directory. For Claude Code, that's `.claude/skills/`.
2. Copy [`AGENTS.md`](https://github.com/arielwolffe/groundwork-skills/blob/main/AGENTS.md) to your repo root, and point your tool at
   it.
3. Fill in Project conventions at the bottom: your lint and test commands,
   and which existing code to copy and which not to.

Then ask your agent: "Spec a feature called `<name>`." The full setup is in
[Getting started](https://github.com/arielwolffe/groundwork-skills#getting-started).

Everything is licensed under CC BY 4.0, so take it, change it, and make it
yours.
