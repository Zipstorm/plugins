---
name: sourcing
description: Find, refine or reopen candidate searches, or find similar people, for a role. A follow-up about the role's overview belongs to intake.
---

# Find the right people

Reuse the role. For a new one, save the JD, requirements, pool and two to four
counted strategies with their searches. Follow [Find more](../../references/screening.md) (section “Find more”)
in this turn. Screen eligible strategies in Overview order, then the original
pool. Continue past the first 100 in search order until the requested number
of distinct new matches is added (default 25) or accessible results run out.
Open Candidates and explain any shortfall.
Turn the recruiter's requirements into a SeekOut search, inspect the people it
returns, and explain the result. Use SeekOut to run and change searches, read
more results or a candidate's full profile, find a named person from their name
or profile link, and reopen a saved search. Run direct search requests now;
do not insert intake or an acceptance step. A role named without saying whether
to find people now or plan it first is not yet a direct request: ask that once,
as **intake** does. Reuse the role's existing criteria
and workspace.

Use the recruiter's explicit target first, otherwise this conversation's
current work item, then visible context consistent with that work. Ask only
if the target remains materially ambiguous; keep unrelated chats and roles
separate. Run every candidate search in SeekOut. Use the role's workspace for work on that role.
A follow-up about the current search refines it; a what-if creates
a labelled search beside it.
A follow-up about the role's current
[overview](../../references/role-overview.md) changes the overview and saves it
again (**intake**).

When SeekOut offers `sources`, put all requested profile indexes in that one
array on a single public-domain search. Apply the role and place once. For a
breakdown, set `include_facets` to true on the search or refinement and read
page one's `evidence.facets` and any `additional_employer_facets`. Put all named current employers in
`filters.companies` together. The combined search already measures each index
independently. Finish the breakdown from this response and give each employer's
count with its source and precision. Mark missing counts unknown. A separate
search for each index or employer, or a pool count, repeats work or measures
a different pool.

Preserve required, preferred and excluded criteria, including alternatives and
employer tense. With no requested place or market, explicitly search all regions (`index: "all"`);
never add North America or inherit an unrelated workspace’s geography. A role held at a named
employer belongs in one `position` filter with resolved company and title references, including
exit-year bounds when stated; it is not a current-title requirement. Add no unstated
qualifications or numeric thresholds. Check
returned filters and candidate evidence before calling a search successful;
counts and search rank do not prove fit. Report a valid empty result honestly.

Use [query construction](references/query.md) and [running a search](references/run.md).
For a thin or mismatched pool, use [bounded refinement](references/refine.md);
fix your interpretation before proposing any change to the recruiter's bar.

For a search the recruiter asked to see, present results in SeekOut with a
short explanation of scope and limitations. After presenting the results, give your best-effort read on whether the
search is ready to shortlist and ask the recruiter whether to start
shortlisting or refine ([ready to shortlist?](references/refine.md) (section “Ready to shortlist?”)).
Carry out an already-requested shortlist step without asking. Once the
recruiter chooses shortlisting, follow **pipeline-management** and its
[screening](../../references/screening.md); when screening keeps no one, say
what blocked it and recommend one next step.

Read only the recipe the work needs:

- [Defence, clearance and federal roles](../../references/packs/cleared.md)
- [Nursing](../../references/packs/nursing.md), [other clinicians](../../references/packs/healthcare.md)
- [GitHub and open source](../../references/packs/github.md), [research](../../references/packs/academic.md)
- [Employees or past applicants](references/internal.md)
- [Named people or lookalikes](references/find-similar.md)
- [Other sources and combined slates](references/other-sources.md)
- [Confidential searches, referrals and proactive pools](references/other-asks.md)
- [Japan](../../references/packs/market-japan.md)

To plan a role from its job description, build its
[role overview](../../references/role-overview.md).
**Intake** defines the role; **interviewing** assesses named people;
**reporting** measures markets; **pipeline-management** saves candidates.
