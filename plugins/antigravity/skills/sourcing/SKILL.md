---
name: sourcing
description: Find, refine or reopen SeekOut candidate searches, or find similar people, for an open role. A follow-up about the role's overview belongs to intake. Don't use for job hunting, vendor sourcing, talent pool counts alone, or a bare job title without a prior request to find candidates.
---

# Find the right people

For a JD, a hiring brief or any request to find, browse or search for candidates,
even for a number of candidates, follow
[find candidates](../../references/role-overview.md#find-candidates): the people
who pass land in the workspace's Candidates, on Top matches, for the recruiter to
shortlist or pass, with no search page first. Many searches build a role; its
strategies are some of them. Show a search when the recruiter asks to see it. A request to change the search (a place, an employer, a requirement)
changes the matching strategy and screens it again.
A requested overview or plan for the role is the [role overview](../../references/role-overview.md).
Read a profile or find a named person when asked.
For a JD, a hiring brief or any request to find candidates for a role, follow
[find candidates](../../references/role-overview.md#find-candidates). First
tell the recruiter that finding candidates runs SeekOut searches and reads up to 100
profiles, which can use the recruiter's SeekOut credits, and wait
for them to agree. Then, in one turn and asking nothing else: save the job description; save the overview's
requirements, pool and two to four strategies, each counted with its search;
screen the pool's, then each strategy's, saved search (or those the recruiter
names, in their order) from the top until 25 pass or 100 are read, saving each
who passes; open Candidates and say how many you added and read. Show a search
only when asked for one.

Use the recruiter's explicit target first, otherwise this conversation's
current work item, then visible context consistent with that work. Ask only
if the target remains materially ambiguous; keep unrelated chats and roles
separate. Run every candidate search in SeekOut, and only after the recruiter
has agreed that it can use their SeekOut credits; that agreement covers the
request it was given for. Use the role's workspace for work on that role.
A follow-up about the search changes its strategy; a what-if adds a strategy.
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

A strategy's people reach Candidates through
[screening](../../references/screening.md), never a search page.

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

For host forms, presentation and connected systems, read [client guidance](client-adapter.md).
