# Screening for Candidates

When your SeekOut tools can save candidate evaluations, follow
[evaluating candidates](screening.md) (section “Evaluating candidates”) below instead: every person read is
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
[evaluating candidates](evaluating.md) (section “Who passes”) says; their preferred criteria rank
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

This section applies only to a separate shortlist request. For Find
candidates or Find more, keep going until the target is reached or no
accessible results remain. A low yield never ends a search.

Don't stop at "added none" or "added 8". Either the search is too broad (it
returns people who don't fit) or the criteria are too strict for the market
(no one fits). Say which, what blocked the batch, and recommend one next step,
chosen by the cause, changing neither the search nor the rubric until the
recruiter agrees:

- **Most people unknown on one criterion.** It held no one back, but it tells no one
  apart: offer what [evaluating candidates](evaluating.md) (section “When there is no evidence”)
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
- **Several batches in a row with no keeps.** Report the pattern after
  finishing the requested screening.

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
([criteria](criteria.md) (section “The evaluation criteria”); for a role with an overview, its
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
  start at the first unread place in that execution. A ranking position
  alone cannot identify the next place after unranked rows.

Copy a ranking position only where the search gives one. After profile 100,
continue on that execution in its original search order. Judge unranked
people by the same criteria. If the entire search was unranked, give its
stated reason.

### Each batch

Batches of up to 25, read 5 to a call as above. Judge each person from that read,
reading no one again, as [evaluating candidates](evaluating.md) says:

- For every evaluation criterion, a verdict (met, partly, unknown or not met) and one
  line of evidence from their own profile, an inference marked as one.
- A summary of one or two sentences: who they are for this role and what most
  decides it.
- Where the evaluation takes them, strengths and concerns: what stands out for and
  against this person beyond the criteria, as
  [evaluating candidates](evaluating.md) (section “Judging a profile”) says.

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

For both Find candidates and Find more, use the requested number of **new,
distinct matches**. Any positive whole number is valid, including 1, 125
and 500. Default to 25. “Find a…”, “find me an…” or a singular title names
the role, never a count of 1. Stop at 1 only when the recruiter clearly asks
for one person, as in “just one” or “the single best”. Continue without
asking for another turn, even after a batch adds nobody. Stop when you reach the target, exhaust the
accessible results or a real blocker prevents further work.

If the pane supplies executions, use only those `search_id` and `generation`
pairs in their given order. Otherwise use the role’s saved search strategies
in Overview order, skipping unaccepted changes, then the original pool for
the role as written. Use each eligible search once. Respect any explicit
scope or order the recruiter requested. Never pass a saved reference as a
live search ID. Do not add strategies, broaden criteria or rerun searches
to get around a limit.

If this workspace has an attached pane and the pane opener offers
`screening_run`, open Candidates with that field set to the total requested
before the first page read. When done or blocked, return to Candidates
once without `screening_run`. Follow a button handoff's opening and closing
instructions when present.

1. Read compact pages with the same workspace, search ID and generation.
   Use verified opening pages when supplied, otherwise begin at offset
   zero with up to five candidates. Use the first unread offset through
   `screening_page.slice_end` exclusive, in parallel pages of up to five.
   Shorten the last one. A null slice end allows only batch starts. Drain
   the loaded rows before following `next_batch_offset` once. With no
   continuation, advance to the next search. If the page omits
   `screening_page`, use only offsets confirmed in its guidance. Retry
   failed reads at the same offset. A total count cannot authorize a page.
2. SeekOut uses rubric ranking for the first 100 profiles per ranked search.
   Continue at profile 101 on that same execution in the original search
   order. Judge every readable person by the same role criteria. An unranked
   person can pass. Omit `ranking_position` where absent. A preview limit is
   separate. When `preview_limit_reached` is true, finish the loaded rows
   and advance to the next eligible search. Follow deeper continuations
   where authorized. Never switch to paid retrieval or spend credits
   without the required consent.
3. Limit each block to 25 people from one search or the number of new
   matches still needed, whichever is smaller. Read up to five profiles per call,
   only for people marked `read`. Skip existing candidates, removals,
   previous pass-overs and people already judged in this request, including
   overlaps across searches. Withhold unmarked or unconfirmed people.
   [Judge each profile](evaluating.md) (section “Who passes”) yourself. Only explicit
   recruiter requirements can disqualify someone. Inferred criteria guide
   strategy and ranking only.
4. Save the block before reading the next. Name each person by the
   `match_signals.place` their row shows, copied, never their
   `ranking_position` and never counted. Use it only in
   the save; never mention row or rank numbers to the recruiter. Send each passing evaluation in
   `evaluations` and every judged nonmatch in `screened_out`, even when
   nobody passed. Use an empty `screened_out`
   when all passed. If nobody was judged, skip the save.
5. Count `added_count` once per confirmed mutation key, never total saves,
   existing people, skips, pass-overs or withheld rows. On a lost response
   retry the same payload and key. Never resend an unresolved batch or
   count it. Continue at the first unread offset even if the last save
   named an earlier row. Stop on unavailable workspace screening, changed
   criteria or an unresolved save. If one search expires, say so and
   continue to the next eligible search.

Report the confirmed additions to Top matches and any shortfall. Explain
actual limits, including access, preview and credit restrictions, separately
from pool exhaustion. Summarize skips, withheld rows and reasons for passing
people over.

### Never, when evaluating

- Change the criteria, their importance or the evaluation criteria without the
  recruiter's word.
- Leave an evaluated person unsaved, or save anyone without their evaluation.
- Look up contacts or message anyone as part of an evaluation.
- Start again from the top of a search when asked for the next people.
- Present an unknown as met: missing evidence travels with the person.
