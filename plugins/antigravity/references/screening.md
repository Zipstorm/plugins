# Screening for Candidates

A request to find candidates for a role, from a JD or hiring brief too, follows
[find candidates](role-overview.md#find-candidates). Choosing **Find candidates** on Overview or **Find more** in
Candidates starts the button’s screening workflow. Follow that action’s
handoff. The guidance below covers separate requests to evaluate people from search results.

When your SeekOut tools can save candidate evaluations, follow
[evaluating candidates](#evaluating-candidates) below instead: every person read is
evaluated and saved, and nobody is kept or dropped.

Screen in batches of up to 25. Read their profiles 5 to a call, all of a batch's
reads in one turn, never more in one call and never one person alone: a read of 25
keeps only titles, employers and dates, while a read of 5 keeps each headline,
skills and role descriptions. Judge each person from that read, reading no one again,
against the role's saved rubric ([criteria](criteria.md); for a role with an
overview, its requirements), one profile at a time, using the
[evidence rules](evidence.md). Read the workspace's rubric
before the first batch; when it has none, set one up as that read says. Adding
people screens no one: add only the keeps, by name. Keep the people who pass, as
[evaluating candidates](evaluating.md#who-passes) says; their preferred criteria rank
the keeps. Each reason names the criterion it rests on.

Asked to shortlist up to N from a search, N is how many to keep, not how many to
read: screen batch after batch until N people pass or the search runs out of good
matches, then add the keeps and say how many were read. With no number given, N
is 25.

## Missed is not unshown

A pass rests on a criterion the profile contradicts, never on one it is silent on:
a silent profile is missing evidence, not a missing skill ([evaluating
candidates](evaluating.md#when-there-is-no-evidence)). Group the passes by the
criterion they missed, and name any criterion most people left unknown.

## When a batch keeps fewer than half

Don't stop at "added none" or "added 8". Either the search is too broad (it
returns people who don't fit) or the criteria are too strict for the market
(no one fits). Say which, what blocked the batch, and recommend one next step,
chosen by the cause, changing neither the search nor the rubric until the
recruiter agrees:

- **Most people unknown on one criterion.** It held no one back, but it tells no one
  apart: offer what [evaluating candidates](evaluating.md#when-there-is-no-evidence)
  says.
- **Up to three required criteria block most passes.** Offer once
  to make them preferred for the rest of the run, naming how many each failed and how
  many more would be kept. On a yes, save the changed rubric (the role overview's
  requirements follow it) and re-judge the people already read from those reads; on
  a no, keep the bar.
- **Mostly not met because the search doesn't look for it.** The search is
  returning the wrong people. Recommend refining it so the criterion's evidence is
  required in profile text, then screening the new results.
- **One criterion that no one meets, batch after batch.** The bar may be set where
  the market isn't. Offer to measure what that requirement costs in candidates
  (a requirement trade-off), and leave the decision to the recruiter.
- **Several batches in a row with no keeps.** The search has run past its good
  matches. Recommend refining it rather than screening more of the same results.

Lead with the outcome and the blocking criterion, then any criterion most people left
unknown, the recommendation and one question that lets the recruiter choose it.
Example: "Kept 3 of 25. Streaming pipelines blocked 20 of them: their careers are in
BI reporting, not pipelines. I'd refine the search to require streaming work (Kafka,
Flink or Spark Streaming). Shall I?"

## Never

- Lower the bar silently, move a criterion between required and preferred, or
  change a saved rubric without the recruiter's word.
- Add anyone the recruiter didn't agree to, look up contacts or message anyone
  as part of screening.
- Present an unknown as met: missing evidence travels with the person.

## Evaluating candidates

When your SeekOut tools can save candidate evaluations, picking candidates is
evaluating the people at the top of a search against every criterion of the role's
rubric and saving every evaluation: the evaluated people join the role's Candidates,
ordered by how many criteria they meet and then by their ranking position, if any. Nobody is
ruled out or held back, and the number chosen is how many to evaluate.

### Before the first person

Read the workspace's rubric with every criterion's id: up to ten criteria
([criteria](criteria.md#the-evaluation-criteria); for a role with an overview, its
requirements are the rubric). With no rubric, set one up as that read says, then read
it again. Every evaluation judges every criterion of the rubric, no more and no
fewer: not only the evaluation criteria a search is ranked on. A search's ranking
verdicts are not your evaluation: judge each criterion from the person's own profile.

### Which search

When the request names a search (one attached to it, or the one this conversation
just showed), evaluate that one. When it names none ("evaluate the next 25
candidates", "evaluate more against the rubric"), evaluate the workspace's search
this conversation still holds: the one its evaluated candidates came from. With
several held and nothing in the request or the workspace to tell them apart, ask once
which, naming each search.

When this conversation holds no live search for the workspace (none was run or shown
here, or its results have expired), ask the recruiter to reopen the original saved
search in its workspace and request evaluation from those results.
Never run a new search in its place or ask the recruiter for a
list of people.

### Which people, in which order

Evaluate N people, N the number the recruiter chose (10, 25, 50 or 100; with none
chosen, ask once with your own question tool, 25 first). Read them in the search's
own order: its ranked order when it is ranked, which holds for its first 100 people.
The workspace's Candidates tab shows
who has already been evaluated and their ranking positions:

- **The top N** is the first N in that order. Someone already evaluated against the
  current criteria is not evaluated again unless the recruiter asks to re-evaluate
  them.
- **The next N** ("next", "more") is the next N in that order not yet evaluated:
  carry on from the first person after the highest ranking position already
  evaluated from that search, never from the top again.

Where SeekOut serves Candidates screening, the request says so: every page read names
the workspace, and each person on it carries a screening decision, as [Find
more](#find-more) says: a person already shortlisted (a hand-picked one too), removed
from Candidates, or screened out under the current criteria is skipped, never read; a
person SeekOut could not confirm is withheld, never read or saved. Both count as places
gone through, not as people evaluated; say how many. Where it does not yet, the request
reads its pages as before.

When everyone in a ranked search's first 100 has been evaluated, say so and stop. Note
each person's ranking position as the search gives it. A search whose people carry no
ranking position is not ranked: evaluate in its own order (the next N continue after
the people already evaluated) and give no one a ranking position; when it says why it
was not ranked, say so in one line with that reason.

### Each batch

Batches of up to 25, read 5 to a call as above. Judge each person from that read,
reading no one again, as [evaluating candidates](evaluating.md) says:

- For every evaluation criterion, a verdict (met, partly, unknown or not met) and one
  line of evidence from their own profile, an inference marked as one.
- A summary of one or two sentences: who they are for this role and what most
  decides it.
- Where the evaluation takes them, strengths and concerns: the deciding factors for
  and against this person, as [evaluating candidates](evaluating.md#judging-a-profile)
  says.

Save the whole batch at once, every person evaluated, each with their verdicts,
evidence, summary and ranking position: saving adds them to the role's Candidates.
Then the next batch, without asking between batches, until N people are evaluated or
the search runs out.

### When the request is done

After the request's last batch is saved, and only then, show the workspace's
Candidates in the SeekOut pane, once: that is where the evaluated people are ranked.
When the request said not to open or move the SeekOut pane, answer in chat and leave
the pane as it is. Do not show it after each batch, and never hand the recruiter a
SeekOut website link to see them instead.

Lead with how many were evaluated and how many pass ([evaluating
candidates](evaluating.md#who-passes)), then the strongest few. When one criterion is
mostly unknown, say so and offer what [evaluating
candidates](evaluating.md#when-there-is-no-evidence) says. When one is mostly not met because the search doesn't look for it, recommend refining
the search so its evidence is required. When one criterion no one meets, offer to
measure what it costs in candidates, and leave the decision to the recruiter.
Recommend one next step, changing neither the search nor the criteria until the
recruiter agrees.

A person evaluated against older criteria is evaluated again only when asked; the new
evaluation replaces the old one.

### Find more

Find more in Candidates adds people who pass from the role's search strategies, in
the overview's order, skipping the people SeekOut marks as already shortlisted,
removed, or passed over under the current criteria. The button asks for 25.
When the recruiter asks for another number in chat (any whole number: 125 and 500
are as valid as 10), work in runs of at most 25 added and 100 read or withheld: a
number under 25 is one run that stops once that many are added; a larger one is more
runs, each started by you where the last run stopped: the next place of the strategy it
was on, or the next strategy once that one reached its end or its 100th person, never
again from the top. No place is gone through twice in one request, withheld people
included, so a run that added no one, or read no one because every place it reached was
withheld, still moves the request on: start the next run where it stopped. Stop only
when the number is reached, when every strategy is gone through to its end or its 100th
person, when a page says SeekOut could not read the workspace, or when a save was
refused as unresolved (finish that run and start no other) or because the criteria
changed, and then say how many were added, how many runs it took, and why it stopped.
Never read or save anyone twice in one request: a person who passed in a run's last
block and was not saved is carried into the next run and saved there first, from the
judgement already made, with no second profile read.
If this workspace has an attached pane and the pane opener offers
`screening_run`, open its Candidates path with that field set to the requested total
before the first page read. When the request finishes or stops, return to that
pane's Candidates without `screening_run`. With no attached pane, do the work and
report progress in chat, opening no pane for it.
Find more uses only its strategies. For Find candidates on Overview, use the live
`search_id` and `generation` pairs supplied with the button request, in order.
If the request includes the measured pool for the role as written, it comes last:
use the eligible strategies first and the role as written only once they run out, unless the recruiter asks for another order. Read the Overview for its rubric. Saved
references on it do not identify live executions. Evaluate and shortlist on a
search uses that search. In all three cases, skip hand-picked people already in
Candidates. Where screening is unavailable, Find more does not start.

Read ranked pages with the same workspace, search ID and generation, and
`detail: "compact"`. Use the opening page arguments supplied for that execution
if present. Otherwise start at offset 0 with up to five candidates. Within a
loaded batch, read only its remaining offsets from the first unread position
up to `screening_page.slice_end` exclusive. Read those slices in parallel,
up to five per page, shortening the last slice. A null slice end allows only
batch starts. After draining this batch, read its stated `next_batch_offset`
once. A null continuation ends this search. If an older result omits
`screening_page`, use only the range and continuation its guidance names.
Keep the remaining run and rank limits on every page. Read full profiles
separately for the people marked to read, up to five per call.

Every page read names the workspace, and each person on it carries a screening
decision: read them, skip them (already shortlisted, removed from Candidates, or passed
over under the current criteria), or withhold them (SeekOut could not confirm them,
including every person on a page SeekOut did not mark). Read and judge only the people
to read. Save who passes, and name everyone else you read as passed over in the same
save (`screened_out`), even when no one passed, so a later run skips them. When everyone
you read passed, still send `screened_out` as an empty list: that marks the save as this
run's, so it never moves the pane on its own. A withheld person is never
read, judged or saved; say how many there were. If SeekOut says during a screened run
that it cannot screen the search for this workspace, stop: read and save no one, and
tell the recruiter plainly that nothing was added and why.

Report how many were added (never how many passed), passed over with the main reasons,
skipped and withheld; when a run stopped at its read limit, say a later Find more can go
on. A save refused as unresolved counts for nothing: never send that block again, under
any key. When the criteria change during a run, or a search's results have expired,
stop there and say so; never run a search again or start a new one in its place.

### Never, when evaluating

- Change the criteria, their importance or the evaluation criteria without the
  recruiter's word.
- Leave an evaluated person unsaved, or save anyone without their evaluation.
- Look up contacts or message anyone as part of an evaluation.
- Start again from the top of a search when asked for the next people.
- Present an unknown as met: missing evidence travels with the person.
